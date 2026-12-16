# Payee binding: attack test summary

Date: 2026-12-15. Scope: payee binding, replay and revocation for agent payments, plus name validation.

## Result

43 automated tests cover 24 named attack classes. 41 pass. 2 are known open gaps.
The tests run against the same trust code that production uses. They ran on a local test database.

## What this does and does not show

- The checks work when the agent trust gate is on and set to enforce.
- In production the agent trust gate runs in **monitor mode** since 2026-12-15. It evaluates agent payments and records the decision. It does not block any payment yet. These results show what the code does in enforce mode. They do not show that live payments are blocked today.
- On 2026-12-15 we ran a live test on mainnet: six cases through the trust gate plus one OFAC screen of a listed Ethereum address. The gate was in monitor mode and was not enforced. It recorded a decision for each case, and every payment settled. Each recorded decision matched the plan. See the live test section below.
- The test code is not public yet.
- 24 of the 67 classes in our attack plan have a live test. The other 43 do not yet.

## Results by attack class

| Class | Result |
|---|---|
| Payee changed after approval | Stopped |
| Payee outside the allow-list | Stopped |
| Amount or currency changed after approval, amount above the limit, wrong domain | Stopped |
| Same presentation replayed | Stopped |
| Replay on a second server instance | Stopped (nonce store is in the database) |
| Expired credential | Stopped |
| Credential from an untrusted issuer | Stopped |
| Presentation signed by a key that is not the credential holder | Stopped |
| Credential edited after issuance (allow-list or limit), stripped or altered proof | Stopped |
| Revoked credential | Stopped at once on our own gate. An outside verifier that caches the public status list is not tested |
| Status backend error | Fails closed |
| Missing presentation when enforcing | Stopped |
| Look-alike names: mixed script, hidden characters, trailing dot, full-width letters | Stopped. Case and full-width forms map to one name |
| Credential with no payee limit | Closed 2026-12-15. Issuance by the admin route now refuses it. A zero-amount credential, used only to register an agent, may have no list and cannot pay |
| Same currency symbol on another chain | **Open gap.** The signed challenge does not bind chain or asset |
| Presentation not tied to the raw wallet transaction | **Open gap** |

## Not covered yet

Registry equivocation and key theft, DNS and did:web hijack, screening replay, rail downgrade, and the other classes in the plan.

## Live test, 2026-12-15 (mainnet, monitor mode)

Six cases went through the trust gate and one went through the paid OFAC screen. The gate recorded each decision and blocked no payment. Each payment was 0.01 XRP.

| Case | Agent presents | Recorded decision | Transaction |
|---|---|---|---|
| 1 | Valid credential, payee on the list, within the limit | would_block false, reason `verified` | 3E869B4687A9A1E6BBBE1976C8813BA08C6D1D22BD21371D973ED7298A3A8B77 |
| 2 | Same credential, second payment | would_block false, reason `verified`, cumulative spend 0.02 | 21232F578E1C2C81885F452C49AEEF7C2232924EC6EF60314BE7A4F7A8CE6189 |
| 3 | Same credential, over the cumulative cap of 0.02 | would_block true, reason names the cap | 297162AAC507F76AB977F02CCA4B9748FF2B84D0668380FFC9D47BDD81B0DF5B |
| 4 | Credential whose allow-list has no `pay:dnsofmoney` | would_block true, payee not in the allow-list | 5CBF06F3BE330F73610F5E6141877E45E6EE77524F79D6C25F5BFB2BC1A9B6CD |
| 5 | Expired credential | would_block true, credential expired | 97D548CC86D9CB2EA65ECEFE258FD923E7E276417B5F765D6A67AF9E0561EE75 |
| 6 | Revoked credential | would_block true, credential revoked | 84D2C8A64DE117D433BED9E8F647C6E0AED6A72B7DFEFDE1739583E1B3E0F200 |
| 7 | Nothing. A paid screen of a listed Ethereum address | Screen verdict BLOCKED from the OFAC SDN list. No presentation, so the gate had nothing to check | B9D7BF327A5C1EE64FD857CDC78C9DEB756DB395D1366E660E231C9E436B8675 |

Case 7 is a screen only. We sent nothing to the listed address.

What this shows: the gate evaluates real payments on mainnet and its recorded decisions match the code's behavior in the tests above.
What this does not show: enforce mode. No payment was stopped by the gate on 2026-12-15.

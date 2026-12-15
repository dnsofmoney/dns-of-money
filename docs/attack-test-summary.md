# Payee binding: attack test summary

Date: 2026-12-15. Scope: payee binding, replay and revocation for agent payments, plus name validation.

## Result

43 automated tests cover 24 named attack classes. 41 pass. 2 are known open gaps.
The tests run against the same trust code that production uses. They ran on a local test database.

## What this does and does not show

- The checks work when the agent trust gate is on and set to enforce.
- In production the agent trust gate runs in **monitor mode** since 2026-12-15. It evaluates agent payments and records the decision. It does not block any payment yet. These results show what the code does in enforce mode. They do not show that live payments are blocked today.
- On 2026-12-15 the gate evaluated one real payment (0.01 XRP, mainnet) and recorded the decision. That payment carried no authority presentation, so the gate had no payee binding to check, and it blocked nothing. No recorded decision on a payment with a presentation has been reviewed yet.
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

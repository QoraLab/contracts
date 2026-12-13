# Security policy

Qora's contracts are draft software and have not been independently audited. Do not treat the absence of a known issue as a guarantee.

## Reporting a vulnerability

Use GitHub's private vulnerability reporting on this repository: **Security** tab, then **Report a vulnerability**. Please do not open a public issue for a suspected vulnerability.

Include the affected contract and function, a description, and a proof of concept if you have one. We will acknowledge the report and keep you updated on the fix.

## Scope

- `src/QoraFactory.sol`
- `src/QoraVault.sol`
- `src/QoraReceipt.sol`
- `src/WotsVerifier.sol`

Out of scope: the owner wallet and recovery address (ECDSA), BEP-20 token contracts, the web and desktop clients (see the main repository), and economic or market risks.

## Known limits

- The owner wallet and recovery address remain ECDSA.
- Tokens outside a vault and native BNB are not protected by the hash-based key.
- A per-vault deposit cap is not implemented.
- The contracts have not been audited.

<div align="center">

# Qora Contracts

**Two-key BEP-20 vault contracts for BNB Smart Chain.**

<p>
  <img alt="Solidity" src="https://img.shields.io/badge/Solidity-0.8.28-363636?style=flat-square&logo=solidity&logoColor=white" />
  <img alt="Foundry" src="https://img.shields.io/badge/Foundry-tested-2EA44F?style=flat-square" />
  <img alt="BNB Chain" src="https://img.shields.io/badge/BNB%20Smart%20Chain-56-F0B90B?style=flat-square&logo=binance&logoColor=000" />
  <img alt="License" src="https://img.shields.io/badge/License-MIT-3DA639?style=flat-square" />
</p>

<p>
  <a href="https://github.com/QoraLab/contracts/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/QoraLab/contracts/actions/workflows/ci.yml/badge.svg" /></a>
  <img alt="Tests" src="https://img.shields.io/badge/tests-25%20passing-2EA44F?style=flat-square" />
  <img alt="Verified" src="https://img.shields.io/badge/source-verified%20on%20BscScan-2EA44F?style=flat-square" />
  <img alt="Audit" src="https://img.shields.io/badge/audit-not%20yet-CA6A00?style=flat-square" />
</p>

</div>

Every outbound action from a Qora vault needs the owner wallet and a one-time **WOTS+** signature verified on chain with keccak256 against a Merkle root. A stolen wallet key or a quantum attack on ECDSA is not enough to move funds. This repository is the standalone contract source, tests, ABIs and deployment records. The full protocol is described in the [whitepaper](https://github.com/QoraLab/whitepaper).

## Live on BNB Smart Chain

| Contract | Address | Verification |
| --- | --- | --- |
| `QoraFactory` | [`0x7095cd9a5472596399194EE01e9F46c99E4C9e21`](https://bscscan.com/address/0x7095cd9a5472596399194EE01e9F46c99E4C9e21#code) | Verified on BscScan, Sourcify match |
| `QoraVault` implementation | [`0x7169D0E1a98b5406755ac409e45d6460E14eddA9`](https://bscscan.com/address/0x7169D0E1a98b5406755ac409e45d6460E14eddA9#code) | Verified on BscScan, Sourcify match |

Deployment transaction: [`0xeebffcb2…54c0a700`](https://bscscan.com/tx/0xeebffcb28f02540682d295b7d546deb8e878a3b989b0d4c80fb1b3e354c0a700). 4,031,485 gas at 0.05 gwei.

The full machine-readable network configuration (chain 56 and 97: RPCs, explorers, BEP-20 tokens, addresses) is in [`bnbconfig.json`](./bnbconfig.json). Deployment records: [`deployments/mainnet.json`](./deployments/mainnet.json) and [`deployments/testnet.json`](./deployments/testnet.json).

## Architecture

```mermaid
flowchart LR
  O[Owner wallet] --> V[QoraVault clone]
  K[One-time WOTS+ key] --> V
  F[QoraFactory] --> V
  V --> W[WotsVerifier]
  V --> T[BEP-20 token]
  V --> R[QoraReceipt]
  C[ColdNote voucher] --> V
```

- **QoraFactory** deploys one EIP-1167 clone per owner with CREATE2 (salt = owner). It has no power over existing vaults.
- **QoraVault** holds tokens, mints non-transferable receipts, verifies one-time signatures, manages ColdNote budgets and claims, and exposes recovery and re-key.
- **QoraReceipt** is a non-transferable receipt per token, minted on deposit and burned on withdraw, send or ColdNote funding.
- **WotsVerifier** recomputes a WOTS+ public key from a signature, folds it through the Merkle authentication path and compares the root.

The signed digest binds chain, vault, generation, leaf, action, token, recipient, amount and extra data. A signature cannot be replayed on another vault, chain, token or amount.

## Function surface

| Function | Who | Purpose |
| --- | --- | --- |
| `createVault` | anyone | Deploy the caller's vault |
| `deposit` | vault owner | Pull tokens and mint a receipt |
| `withdraw` | vault owner | Burn a receipt and pay the owner |
| `send` | vault owner | Burn a receipt and pay a recipient |
| `fundVouchers` | vault owner | Set aside a ColdNote budget |
| `claimVoucher` | anyone | Pay the named recipient |
| `setRecovery` | vault owner | Change the recovery address |
| `rekey` | vault owner | Install a new key tree |
| `recover` | anyone after inactivity | Send tokens to the recovery address |

Each signed action uses `leaf == nextLeaf` and increments the cursor. `NoKeysLeft` when the tree is exhausted.

## Build and test

Foundry is required.

```bash
git clone --recurse-submodules https://github.com/QoraLab/contracts.git
cd contracts
forge build
forge test
```

The tests read the same cross-language vectors as the SDK (`test/vectors/vectors.json`). 25 tests cover the verifier, vault, factory, receipt, fuzz cases and a vault invariant.

Coverage and Slither were part of the release check: vault 99.31%, verifier 100%, factory and receipt 100%, no high or medium findings.

## Deploy

```bash
export DEPLOYER_PRIVATE_KEY=...
export BSC_MAINNET_RPC_URL=...
forge script script/DeployMainnet.s.sol --rpc-url "$BSC_MAINNET_RPC_URL" --broadcast
```

The mainnet script deploys only the factory; the vault implementation is created in the factory constructor. The testnet script also deploys the mock tokens. Never commit a private key.

## Integrate

- ABIs: [`abi/QoraFactory.json`](./abi/QoraFactory.json), [`abi/QoraVault.json`](./abi/QoraVault.json), [`abi/QoraReceipt.json`](./abi/QoraReceipt.json).
- Addresses and tokens: [`deployments/mainnet.json`](./deployments/mainnet.json).
- SDK and clients: [QoraLab/qora](https://github.com/QoraLab/qora).
- Protocol details: [QoraLab/whitepaper](https://github.com/QoraLab/whitepaper).

## Security

- **Two keys.** Owner ECDSA and a one-time hash-based signature. The vault key is never derived from the wallet.
- **One-time leaves.** Reuse is rejected on chain.
- **No arbitrary calls.** The vault only moves BEP-20 tokens, mints and burns receipts, and fills or claims ColdNotes.
- **No admin over funds.** No upgrade proxy and no factory function can move tokens out of an existing vault.
- **Recovery.** After the inactivity period, anyone can send listed tokens to the recovery address fixed at creation.

### Limits

- The owner wallet and recovery address remain ECDSA. BNB for gas and tokens outside a vault are not protected.
- BEP-20 token contracts are not quantum-safe.
- The contracts are **not audited**. Treat them as draft software.
- A per-vault deposit cap is not implemented yet.

## License

MIT. See [LICENSE](./LICENSE).

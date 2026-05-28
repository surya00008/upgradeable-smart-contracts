# Upgradeable Smart Contracts

Foundry-powered implementation of upgradeable smart contracts using the UUPS (Universal Upgradeable Proxy Standard) pattern with OpenZeppelin v5.

Core goals:

- Deploy an initial contract (`BoxV1`) behind an `ERC1967Proxy`.
- Upgrade the proxy to a new implementation (`BoxV2`) using the UUPS pattern.
- Demonstrate safe initialization and state preservation during upgrades.
- Provide a clean local workflow with Foundry scripts for testing proxy deployments and upgrades.

---

## Project Layout

| Path | Description |
| ---- | ----------- |
| `src/BoxV1.sol` | Initial implementation contract (version 1). |
| `src/BoxV2.sol` | Upgraded implementation contract (version 2) with added capabilities. |
| `script/DeployBox.s.sol` | Deploys the initial implementation and the `ERC1967Proxy`. |
| `script/UpgradeBox.s.sol` | Upgrades the proxy to the new `BoxV2` implementation. |
| `test/DeployAndUpgradeTest.t.sol` | Unit tests for proxy deployment, initialization, and upgrading. |

---

## Prerequisites

- Foundry (forge, cast, anvil)
- Git submodules initialized (lib dependencies)

Setup:

```bash
forge install
forge build
```

---

## Build and Test

```bash
forge build
forge test -vvv
```

---

## Notes

- This repository uses OpenZeppelin Contracts v5, which modifies the standard proxy upgrade flow (e.g., using `upgradeToAndCall` instead of `upgradeTo` and requiring manual initialization data).

 # Vaults

This repository contains the Smart Contracts for an ERC4626-compliant vault system with multi-strategy support, profit locking mechanisms, and comprehensive debt management.

## Contracts

### `Registry.sol`
The Registry contract serves as the central registry for tracking all deployed vaults and strategies. It:
- Maintains mappings of assets to their deployed vaults and strategies
- Provides view functions to query deployed vaults and strategies by asset
- Allows the owner to deploy new vaults and register external strategies
- Tracks deployment timestamps and asset information for off-chain indexing
- Automatically creates a `VaultFactory` instance on deployment

### `VaultFactory.sol`
The factory contract responsible for deploying vault instances using CREATE2 deterministic minimal proxy clones. It:
- Uses OpenZeppelin's `Clones` library for gas-efficient vault deployment
- Implements access control with `DEFAULT_ADMIN_ROLE` and `EOA_ADMIN` roles
- Provides deterministic address computation via `getVaultFromUnderlying()`
- Can be shut down to prevent new vault deployments
- Deploys vaults based on asset, name, and symbol parameters

### `Vault.sol`
The core ERC4626-compliant vault contract that manages deposits, withdrawals, and strategy interactions. Key features include:

**Core Functionality:**
- ERC4626-compliant deposit and withdrawal mechanisms
- Multi-strategy support with configurable withdrawal queues
- Profit locking mechanism that unlocks profits over a configurable time period
- Unrealized loss handling to protect users from withdrawing from lossy strategies

**Strategy Management:**
- Add and revoke strategies (with force revoke option)
- Debt allocation and rebalancing across strategies
- Strategy reporting with gain/loss accounting
- Maximum debt limits per strategy

**Access Control:**
- Role-based access control with multiple specialized roles:
  - `DEBT_MANAGER`: Manages debt allocation and updates
  - `STRATEGY_MANAGER`: Adds/removes strategies and processes reports
  - `DEPOSIT_LIMIT_MANAGER`: Sets deposit limits
  - `MINIMUM_IDLE_MANAGER`: Sets minimum idle reserves
  - `YIELD_MANAGER`: Manages yield distribution
- Role manager transfer mechanism with two-step process

**Risk Management:**
- Deposit limits to cap total assets
- Minimum idle reserves for fast withdrawals
- Emergency shutdown functionality
- Debt purchase mechanism for handling bad debt
- Loss tolerance parameters for withdrawals

### `IStrategy.sol`
Interface that strategies must implement. Strategies must be ERC4626-compliant and provide:
- Asset management functions (`deposit`, `withdraw`, `redeem`)
- View functions for balance and conversion (`balanceOf`, `convertToAssets`, `convertToShares`)
- Maximum deposit/withdraw limits (`maxDeposit`, `maxWithdraw`)

## Development

This project uses [Foundry](https://getfoundry.sh/) for development and testing.

- Run `forge build` to build the project
- Run `forge compile` to compile the contracts
- Run `forge test` to run all the tests

## Architecture

The system follows a factory pattern where:
1. `Registry` creates and owns a `VaultFactory`
2. `VaultFactory` deploys vault instances as minimal proxy clones
3. Vaults manage multiple strategies that must implement `IStrategy`
4. Strategies are registered with the Registry for tracking and discovery


# Staking Functions API Reference: saros-dlmm-sdk-rs

Detailed documentation for all staking-related functions in the Saros DLMM Rust SDK.

## Table of Contents

1. [StakingManager](#stakingmanager)
2. [stake_position](#stake_position)
3. [unstake_position](#unstake_position)
4. [claim_rewards](#claim_rewards)
5. [get_user_staked_positions](#get_user_staked_positions)
6. [get_user_rewards_balance](#get_user_rewards_balance)
7. [Staking Data Structures](#staking-data-structures)

## StakingManager

The main struct for managing staking operations in DLMM pools.

### Fields

| Field | Type | Description |
|-------|------|-------------|
| `lb_pair` | `LbPair` | The DLMM pool instance |
| `owner` | `Pubkey` | The owner's public key |

### Constructor

```rust
impl StakingManager {
    pub fn new(lb_pair: LbPair, owner: Pubkey) -> Self
}
```

## stake_position

Stakes an LP position to earn additional rewards.

### Signature

```rust
impl StakingManager {
    pub fn stake_position(
        &self,
        rpc_client: &RpcClient,
        position_address: &Pubkey
    ) -> Result<Instruction, Box<dyn std::error::Error>>
}
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `rpc_client` | `&RpcClient` | Solana RPC client |
| `position_address` | `&Pubkey` | Address of the LP position to stake |

### Returns

`Result<Instruction, Box<dyn std::error::Error>>` - Prepared instruction for staking position

### Example

```rust
// Get user positions
let positions = staking_manager.get_user_positions(&rpc_client)?;

if !positions.is_empty() {
    let position = &positions[0];
    
    // Stake the position
    let stake_ix = staking_manager.stake_position(
        &rpc_client,
        &position.pubkey,
    )?;
    
    // Create and send transaction
    let recent_blockhash = rpc_client.get_latest_blockhash()?;
    let mut transaction = Transaction::new_with_payer(
        &[stake_ix],
        Some(&wallet.pubkey()),
    );
    
    transaction.sign(&[&wallet], recent_blockhash);
    let signature = rpc_client.send_and_confirm_transaction(&transaction)?;
    
    println!("Position staked successfully: {}", signature);
}
```

## unstake_position

Unstakes a previously staked LP position.

### Signature

```rust
impl StakingManager {
    pub fn unstake_position(
        &self,
        rpc_client: &RpcClient,
        staked_position_address: &Pubkey
    ) -> Result<Instruction, Box<dyn std::error::Error>>
}
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `rpc_client` | `&RpcClient` | Solana RPC client |
| `staked_position_address` | `&Pubkey` | Address of the staked position |

### Returns

`Result<Instruction, Box<dyn std::error::Error>>` - Prepared instruction for unstaking position

### Example

```rust
// Get staked positions
let staked_positions = staking_manager.get_user_staked_positions(&rpc_client)?;

if !staked_positions.is_empty() {
    let staked_position = &staked_positions[0];
    
    // Unstake the position
    let unstake_ix = staking_manager.unstake_position(
        &rpc_client,
        &staked_position.position_address,
    )?;
    
    // Create and send transaction
    let recent_blockhash = rpc_client.get_latest_blockhash()?;
    let mut transaction = Transaction::new_with_payer(
        &[unstake_ix],
        Some(&wallet.pubkey()),
    );
    
    transaction.sign(&[&wallet], recent_blockhash);
    let signature = rpc_client.send_and_confirm_transaction(&transaction)?;
    
    println!("Position unstaked successfully: {}", signature);
}
```

## claim_rewards

Claims accumulated staking rewards.

### Signature

```rust
impl StakingManager {
    pub fn claim_rewards(
        &self,
        rpc_client: &RpcClient
    ) -> Result<Instruction, Box<dyn std::error::Error>>
}
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `rpc_client` | `&RpcClient` | Solana RPC client |

### Returns

`Result<Instruction, Box<dyn std::error::Error>>` - Prepared instruction for claiming rewards

### Example

```rust
// Claim rewards
let claim_rewards_ix = staking_manager.claim_rewards(&rpc_client)?;

// Create and send transaction
let recent_blockhash = rpc_client.get_latest_blockhash()?;
let mut transaction = Transaction::new_with_payer(
    &[claim_rewards_ix],
    Some(&wallet.pubkey()),
);

transaction.sign(&[&wallet], recent_blockhash);
let signature = rpc_client.send_and_confirm_transaction(&transaction)?;

println!("Rewards claimed successfully: {}", signature);

// Check rewards balance
let rewards_balance = staking_manager.get_user_rewards_balance(&rpc_client)?;
println!("Current rewards balance: {}", rewards_balance);
```

## get_user_staked_positions

Gets all staked positions for a user.

### Signature

```rust
impl StakingManager {
    pub fn get_user_staked_positions(
        &self,
        rpc_client: &RpcClient
    ) -> Result<Vec<StakedPositionInfo>, Box<dyn std::error::Error>>
}
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `rpc_client` | `&RpcClient` | Solana RPC client |

### Returns

`Result<Vec<StakedPositionInfo>, Box<dyn std::error::Error>>` - Vector of staked position information

### Example

```rust
let staked_positions = staking_manager.get_user_staked_positions(&rpc_client)?;

println!("Staked positions: {}", staked_positions.len());

for (index, position) in staked_positions.iter().enumerate() {
    println!("Staked Position {}:", index + 1);
    println!("  Position Address: {}", position.position_address);
    println!("  Staked Amount: {}", position.staked_amount);
    println!("  Rewards Earned: {}", position.rewards_earned);
    println!("  Staked Time: {}", position.staked_time);
}
```

## get_user_rewards_balance

Gets the current rewards balance for a user.

### Signature

```rust
impl StakingManager {
    pub fn get_user_rewards_balance(
        &self,
        rpc_client: &RpcClient
    ) -> Result<u64, Box<dyn std::error::Error>>
}
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `rpc_client` | `&RpcClient` | Solana RPC client |

### Returns

`Result<u64, Box<dyn std::error::Error>>` - Current rewards balance

### Example

```rust
let rewards_balance = staking_manager.get_user_rewards_balance(&rpc_client)?;
println!("Current rewards balance: {}", rewards_balance);
```

## Staking Data Structures

### StakedPositionInfo

```rust
pub struct StakedPositionInfo {
    pub position_address: Pubkey,
    pub staked_amount: u64,
    pub rewards_earned: u64,
    pub staked_time: i64,
}
```

### StakingConfig

```rust
pub struct StakingConfig {
    pub staking_pool_address: Pubkey,
    pub reward_token_mint: Pubkey,
    pub reward_rate: f64,
    pub start_time: i64,
    pub end_time: i64,
}
```

## Related Resources

- [Staking Tutorial](../tutorials/staking.md)
- [Staking Example](../examples/staking-example.md)

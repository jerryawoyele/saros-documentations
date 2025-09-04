# Liquidity Functions API Reference: saros-dlmm-sdk-rs

Detailed documentation for all liquidity-related functions in the Saros DLMM Rust SDK.

## Table of Contents

1. [add_liquidity_by_strategy](#add_liquidity_by_strategy)
2. [remove_liquidity](#remove_liquidity)
3. [add_liquidity_by_weight](#add_liquidity_by_weight)
4. [claim_swap_fee](#claim_swap_fee)
5. [Liquidity Data Structures](#liquidity-data-structures)

## add_liquidity_by_strategy

Adds liquidity to the pool using a predefined strategy.

### Signature

```rust
impl LiquidityManager {
    pub fn add_liquidity_by_strategy(
        &self,
        rpc_client: &RpcClient,
        amount_x: u64,
        amount_y: u64,
        strategy: StrategyType
    ) -> Result<Instruction, Box<dyn std::error::Error>>
}
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `rpc_client` | `&RpcClient` | Solana RPC client |
| `amount_x` | `u64` | Amount of token X |
| `amount_y` | `u64` | Amount of token Y |
| `strategy` | `StrategyType` | Liquidity provision strategy |

### Returns

`Result<Instruction, Box<dyn std::error::Error>>` - Prepared instruction for adding liquidity

### Example

```rust
use saros_dlmm_sdk_rs::strategy::StrategyType;

let liquidity_ix = liquidity_manager.add_liquidity_by_strategy(
    &rpc_client,
    1000000u64, // 1 token X
    2000000u64, // 2 tokens Y
    StrategyType::SpotImbalanced,
)?;

// Create and send transaction
let recent_blockhash = rpc_client.get_latest_blockhash()?;
let mut transaction = Transaction::new_with_payer(
    &[liquidity_ix],
    Some(&wallet.pubkey()),
);

transaction.sign(&[&wallet], recent_blockhash);
let signature = rpc_client.send_and_confirm_transaction(&transaction)?;
```

## remove_liquidity

Removes liquidity from specific bins in the pool.

### Signature

```rust
impl LiquidityManager {
    pub fn remove_liquidity(
        &self,
        rpc_client: &RpcClient,
        remove_liquidity_params: &Vec<PositionBinData>
    ) -> Result<Instruction, Box<dyn std::error::Error>>
}
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `rpc_client` | `&RpcClient` | Solana RPC client |
| `remove_liquidity_params` | `&Vec<PositionBinData>` | Parameters for removing liquidity |

### Returns

`Result<Instruction, Box<dyn std::error::Error>>` - Prepared instruction for removing liquidity

### Example

```rust
let positions = liquidity_manager.get_user_positions(&rpc_client)?;

if !positions.is_empty() {
    let position = &positions[0];
    
    let remove_liquidity_ix = liquidity_manager.remove_liquidity(
        &rpc_client,
        &position.position_data.position_bin_data,
    )?;
    
    // Create and send transaction
    let recent_blockhash = rpc_client.get_latest_blockhash()?;
    let mut transaction = Transaction::new_with_payer(
        &[remove_liquidity_ix],
        Some(&wallet.pubkey()),
    );
    
    transaction.sign(&[&wallet], recent_blockhash);
    let signature = rpc_client.send_and_confirm_transaction(&transaction)?;
}
```

## add_liquidity_by_weight

Adds liquidity to the pool based on custom weight distribution.

### Signature

```rust
impl LiquidityManager {
    pub fn add_liquidity_by_weight(
        &self,
        rpc_client: &RpcClient,
        amount_x: u64,
        amount_y: u64,
        bin_ids: Vec<i32>,
        weights: Vec<u16>
    ) -> Result<Instruction, Box<dyn std::error::Error>>
}
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `rpc_client` | `&RpcClient` | Solana RPC client |
| `amount_x` | `u64` | Amount of token X |
| `amount_y` | `u64` | Amount of token Y |
| `bin_ids` | `Vec<i32>` | Vector of bin IDs |
| `weights` | `Vec<u16>` | Vector of weights (percentage values) |

### Returns

`Result<Instruction, Box<dyn std::error::Error>>` - Prepared instruction for adding liquidity

### Example

```rust
let bin_ids = vec![123454, 123455, 123456, 123457, 123458];
let weights = vec![10, 20, 40, 20, 10]; // Percentage weights

let liquidity_ix = liquidity_manager.add_liquidity_by_weight(
    &rpc_client,
    1000000u64, // 1 token X
    2000000u64, // 2 tokens Y
    bin_ids,
    weights,
)?;

// Create and send transaction
let recent_blockhash = rpc_client.get_latest_blockhash()?;
let mut transaction = Transaction::new_with_payer(
    &[liquidity_ix],
    Some(&wallet.pubkey()),
);

transaction.sign(&[&wallet], recent_blockhash);
let signature = rpc_client.send_and_confirm_transaction(&transaction)?;
```

## claim_swap_fee

Claims accumulated swap fees from a position.

### Signature

```rust
impl LiquidityManager {
    pub fn claim_swap_fee(
        &self,
        rpc_client: &RpcClient,
        position_pubkey: &Pubkey
    ) -> Result<Instruction, Box<dyn std::error::Error>>
}
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `rpc_client` | `&RpcClient` | Solana RPC client |
| `position_pubkey` | `&Pubkey` | Public key of the position |

### Returns

`Result<Instruction, Box<dyn std::error::Error>>` - Prepared instruction for claiming fees

### Example

```rust
let positions = liquidity_manager.get_user_positions(&rpc_client)?;

if !positions.is_empty() {
    let position = &positions[0];
    
    let claim_fee_ix = liquidity_manager.claim_swap_fee(
        &rpc_client,
        &position.pubkey,
    )?;
    
    // Create and send transaction
    let recent_blockhash = rpc_client.get_latest_blockhash()?;
    let mut transaction = Transaction::new_with_payer(
        &[claim_fee_ix],
        Some(&wallet.pubkey()),
    );
    
    transaction.sign(&[&wallet], recent_blockhash);
    let signature = rpc_client.send_and_confirm_transaction(&transaction)?;
}
```

## Liquidity Data Structures

### AddLiquidityParams

```rust
pub struct AddLiquidityParams {
    pub amount_x: u64,
    pub amount_y: u64,
    pub strategy: StrategyType,
}
```

### RemoveLiquidityParam

```rust
pub struct RemoveLiquidityParam {
    pub bin_id: i32,
    pub liquidity: u64,
    pub x_amount: u64,
    pub y_amount: u64,
}
```

### AddLiquidityByWeightParams

```rust
pub struct AddLiquidityByWeightParams {
    pub amount_x: u64,
    pub amount_y: u64,
    pub bin_ids: Vec<i32>,
    pub weights: Vec<u16>,
}
```

### StrategyType

```rust
pub enum StrategyType {
    SpotBalanced,
    SpotImbalanced,
    CurveBalanced,
    CurveImbalanced,
    BidAskBalanced,
    BidAskImbalanced,
}
```

## Related Resources

- [Liquidity Tutorial](../tutorials/liquidity.md)
- [Liquidity Management Example](../examples/liquidity-example.md)

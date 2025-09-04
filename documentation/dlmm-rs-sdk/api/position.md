# Position Functions API Reference: saros-dlmm-sdk-rs

Detailed documentation for all position-related functions in the Saros DLMM Rust SDK.

## Table of Contents

1. [LiquidityManager](#liquiditymanager)
2. [get_user_positions](#get_user_positions)
3. [add_liquidity_by_strategy](#add_liquidity_by_strategy)
4. [remove_liquidity](#remove_liquidity)
5. [close_position](#close_position)
6. [Position Data Structures](#position-data-structures)

## LiquidityManager

The main struct for managing liquidity positions in DLMM pools.

### Fields

| Field | Type | Description |
|-------|------|-------------|
| `lb_pair` | `LbPair` | The DLMM pool instance |
| `owner` | `Pubkey` | The owner's public key |

### Constructor

```rust
impl LiquidityManager {
    pub fn new(lb_pair: LbPair, owner: Pubkey) -> Self
}
```

## get_user_positions

Gets all positions owned by a specific user.

### Signature

```rust
impl LiquidityManager {
    pub fn get_user_positions(&self, rpc_client: &RpcClient) -> Result<Vec<PositionInfo>, Box<dyn std::error::Error>>
}
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `rpc_client` | `&RpcClient` | Solana RPC client |

### Returns

`Result<Vec<PositionInfo>, Box<dyn std::error::Error>>` - Vector of position information

### Example

```rust
let positions = liquidity_manager.get_user_positions(&rpc_client)?;
println!("User positions: {}", positions.len());

for (index, position) in positions.iter().enumerate() {
    println!("Position {}:", index + 1);
    println!("  Total X Amount: {}", position.total_x_amount);
    println!("  Total Y Amount: {}", position.total_y_amount);
    println!("  Bin Count: {}", position.position_data.position_bin_data.len());
}
```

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

let add_liquidity_ix = liquidity_manager.add_liquidity_by_strategy(
    &rpc_client,
    1000000u64,
    2000000u64,
    StrategyType::SpotImbalanced,
)?;

// Create and send transaction
let recent_blockhash = rpc_client.get_latest_blockhash()?;
let mut transaction = Transaction::new_with_payer(
    &[add_liquidity_ix],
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

## close_position

Closes a position by removing all liquidity (convenience function).

### Signature

```rust
impl LiquidityManager {
    pub fn close_position(
        &self,
        rpc_client: &RpcClient,
        position: &PositionInfo
    ) -> Result<Instruction, Box<dyn std::error::Error>>
}
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `rpc_client` | `&RpcClient` | Solana RPC client |
| `position` | `&PositionInfo` | Position to close |

### Returns

`Result<Instruction, Box<dyn std::error::Error>>` - Prepared instruction for closing position

### Example

```rust
let positions = liquidity_manager.get_user_positions(&rpc_client)?;

if !positions.is_empty() {
    let position = &positions[0];
    
    let close_position_ix = liquidity_manager.close_position(&rpc_client, position)?;
    
    // Create and send transaction
    let recent_blockhash = rpc_client.get_latest_blockhash()?;
    let mut transaction = Transaction::new_with_payer(
        &[close_position_ix],
        Some(&wallet.pubkey()),
    );
    
    transaction.sign(&[&wallet], recent_blockhash);
    let signature = rpc_client.send_and_confirm_transaction(&transaction)?;
}
```

## Position Data Structures

### PositionInfo

```rust
pub struct PositionInfo {
    pub pubkey: Pubkey,
    pub owner: Pubkey,
    pub lb_pair: Pubkey,
    pub total_x_amount: u64,
    pub total_y_amount: u64,
    pub position_data: PositionData,
}
```

### PositionData

```rust
pub struct PositionData {
    pub upper_bin_id: i32,
    pub lower_bin_id: i32,
    pub position_bin_data: Vec<PositionBinData>,
}
```

### PositionBinData

```rust
pub struct PositionBinData {
    pub bin_id: i32,
    pub liquidity: u64,
    pub x_amount: u64,
    pub y_amount: u64,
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
- [Position Management Example](../examples/position-example.md)

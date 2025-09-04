# Core Functions API Reference: saros-dlmm-sdk-rs

Detailed documentation for all core functions in the Saros DLMM Rust SDK.

## Table of Contents

1. [LbPair](#lbpair)
2. [load](#load)
3. [get_swap_quote](#get_swap_quote)
4. [get_price_of_bin_by_bin_id](#get_price_of_bin_by_bin_id)
5. [get_active_bins](#get_active_bins)

## LbPair

The main struct for representing a Saros DLMM pool.

### Fields

| Field | Type | Description |
|-------|------|-------------|
| `pubkey` | `Pubkey` | The pool's public key |
| `token_x_mint` | `Pubkey` | The mint address of token X |
| `token_y_mint` | `Pubkey` | The mint address of token Y |
| `active_bin_id` | `i32` | The ID of the currently active bin |
| `bins` | `Vec<Bin>` | Vector of all bins in the pool |

## load

Loads a DLMM pool from the blockchain.

### Signature

```rust
impl LbPair {
    pub fn load(rpc_client: &RpcClient, pool_address: &Pubkey) -> Result<Self, Box<dyn std::error::Error>>
}
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `rpc_client` | `&RpcClient` | Solana RPC client |
| `pool_address` | `&Pubkey` | Address of the DLMM pool |

### Returns

`Result<LbPair, Box<dyn std::error::Error>>` - DLMM pool instance or error

### Example

```rust
use solana_client::rpc_client::RpcClient;
use solana_sdk::pubkey::Pubkey;
use saros_dlmm_sdk_rs::state::LbPair;
use std::str::FromStr;

let rpc_client = RpcClient::new("https://api.devnet.solana.com".to_string());
let pool_address = Pubkey::from_str("POOL_ADDRESS").unwrap();

let lb_pair = LbPair::load(&rpc_client, &pool_address)?;
println!("Pool loaded: {}", lb_pair.pubkey);
```

## get_swap_quote

Calculates the expected output amount for a swap operation.

### Signature

```rust
pub fn get_swap_quote(
    lb_pair: &LbPair,
    amount_in: u64,
    swap_for_y: bool,
    slippage: f64
) -> Result<SwapQuote, Box<dyn std::error::Error>>
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `lb_pair` | `&LbPair` | DLMM pool instance |
| `amount_in` | `u64` | Amount of input tokens |
| `swap_for_y` | `bool` | true if swapping X for Y, false if swapping Y for X |
| `slippage` | `f64` | Slippage tolerance in percentage (e.g., 0.5 for 0.5%) |

### Returns

`Result<SwapQuote, Box<dyn std::error::Error>>` - Swap quote containing expected output amounts and price impact

### Example

```rust
use saros_dlmm_sdk_rs::math::swap_math;

let amount_in = 1000000u64; // 1 token
let slippage = 0.5; // 0.5% slippage
let swap_for_y = true; // Swapping X for Y

let swap_quote = swap_math::get_swap_quote(&lb_pair, amount_in, swap_for_y, slippage)?;

println!("Amount In: {}", swap_quote.amount_in);
println!("Amount Out: {}", swap_quote.amount_out);
println!("Min Amount Out: {}", swap_quote.min_amount_out);
println!("Price Impact: {:.4}%", swap_quote.price_impact);
```

## get_price_of_bin_by_bin_id

Gets the price of a specific bin by its ID.

### Signature

```rust
impl LbPair {
    pub fn get_price_of_bin_by_bin_id(&self, bin_id: i32) -> f64
}
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `bin_id` | `i32` | ID of the bin |

### Returns

`f64` - Price of the bin

### Example

```rust
let bin_id = lb_pair.active_bin_id;
let price = lb_pair.get_price_of_bin_by_bin_id(bin_id);
println!("Price of active bin: {:.8}", price);
```

## get_active_bins

Gets information about the active bins in the pool.

### Signature

```rust
impl LbPair {
    pub fn get_active_bins(&self) -> Vec<ActiveBin>
}
```

### Parameters

None

### Returns

`Vec<ActiveBin>` - Vector of active bin information

### Example

```rust
let active_bins = lb_pair.get_active_bins();
println!("Active bins count: {}", active_bins.len());

for bin in active_bins {
    println!("Bin ID: {}", bin.bin_id);
    println!("Price: {:.8}", bin.price);
    println!("Liquidity: {}", bin.liquidity);
}
```

## Related Resources

- [Swap Tutorial](../tutorials/swap.md)
- [Basic Swap Example](../examples/swap-example.md)

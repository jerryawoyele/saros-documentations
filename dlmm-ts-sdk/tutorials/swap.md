# Swap Tutorial: @saros-finance/dlmm-sdk

Learn how to perform token swaps using the Saros DLMM SDK.

## Overview

This tutorial will guide you through performing token swaps on the Saros DLMM protocol. You'll learn how to get swap quotes, set slippage tolerance, and execute swaps with the Dynamic Liquidity Market Maker model.

## Prerequisites

- Basic understanding of the [Quick Start Guide](../quick-start.md)
- A Solana wallet with sufficient token balances
- Node.js environment set up
- Understanding of DLMM concepts

## Step-by-Step Guide

### Step 1: Set Up Connection and Import Dependencies

```javascript
import { DLMM } from '@saros-finance/dlmm-sdk';
import { Connection, PublicKey, Keypair } from '@solana/web3.js';

// Initialize connection
const connection = new Connection('https://api.devnet.solana.com');

// For demonstration, we'll use a generated keypair
// In practice, you would use a wallet adapter
const wallet = Keypair.generate();
```

### Step 2: Load DLMM Pool

```javascript
// Define pool address
const poolAddress = new PublicKey('POOL_ADDRESS');

// Load DLMM pool
const dlmmPool = await DLMM.create(connection, poolAddress);

console.log('Pool loaded:', dlmmPool.pubkey.toString());
console.log('Token X:', dlmmPool.tokenX.toString());
console.log('Token Y:', dlmmPool.tokenY.toString());
```

### Step 3: Get Swap Quote

```javascript
// Define swap parameters
const amountIn = 1000000n; // Amount in smallest unit (bigint)
const slippage = 0.5; // 0.5% slippage tolerance
const swapForY = true; // true if swapping token X for Y, false if swapping Y for X

// Get swap quote
const swapQuote = dlmmPool.swapQuote(
  amountIn,
  swapForY,
  slippage
);

console.log('Swap Quote:', {
  amountIn: swapQuote.amountIn.toString(),
  amountOut: swapQuote.amountOut.toString(),
  minAmountOut: swapQuote.minAmountOut.toString(),
  priceImpact: swapQuote.priceImpact
});
```

### Step 4: Execute the Swap

```javascript
// Prepare swap transaction
const swapTx = await dlmmPool.swap(
  wallet.publicKey,
  swapQuote,
  swapForY
);

// Sign and send transaction
// In a real application, you would use a wallet adapter
const swapTxHash = await connection.sendTransaction(swapTx, [wallet]);

console.log('Swap transaction hash:', swapTxHash);
```

## Complete Example

```javascript
import { DLMM } from '@saros-finance/dlmm-sdk';
import { Connection, PublicKey, Keypair } from '@solana/web3.js';

async function performDlmmSwap() {
  try {
    // Initialize connection
    const connection = new Connection('https://api.devnet.solana.com');
    
    // Initialize wallet (in practice, use a wallet adapter)
    const wallet = Keypair.generate();
    
    // Define pool address
    const poolAddress = new PublicKey('POOL_ADDRESS');
    
    // Load DLMM pool
    console.log('Loading DLMM pool...');
    const dlmmPool = await DLMM.create(connection, poolAddress);
    
    console.log('Pool loaded:', dlmmPool.pubkey.toString());
    
    // Define swap parameters
    const amountIn = 1000000n; // 1 token (assuming 6 decimals)
    const slippage = 0.5; // 0.5% slippage tolerance
    const swapForY = true; // Swapping token X for Y
    
    // Get swap quote
    console.log('Getting swap quote...');
    const swapQuote = dlmmPool.swapQuote(
      amountIn,
      swapForY,
      slippage
    );
    
    console.log('Swap Quote:', {
      amountIn: swapQuote.amountIn.toString(),
      amountOut: swapQuote.amountOut.toString(),
      minAmountOut: swapQuote.minAmountOut.toString(),
      priceImpact: swapQuote.priceImpact
    });
    
    // Prepare swap transaction
    console.log('Preparing swap transaction...');
    const swapTx = await dlmmPool.swap(
      wallet.publicKey,
      swapQuote,
      swapForY
    );
    
    // In a real application, you would use a wallet adapter to sign and send
    // For demonstration, we'll just return the transaction
    console.log('Swap transaction prepared successfully!');
    
    return {
      poolAddress: dlmmPool.pubkey.toString(),
      swapQuote,
      transaction: swapTx
    };
  } catch (error) {
    console.error('DLMM swap failed:', error);
    throw error;
  }
}

// Execute the swap
performDlmmSwap()
  .then(result => {
    console.log('DLMM swap operation completed:', result);
  })
  .catch(error => {
    console.error('DLMM swap process failed:', error);
  });
```

## Understanding DLMM Swaps

DLMM swaps work differently from traditional AMM swaps:

1. **Bin-based liquidity**: Liquidity is distributed across multiple bins at different price points
2. **Dynamic pricing**: Price changes as liquidity is consumed from bins
3. **Reduced impermanent loss**: The bin structure helps reduce impermanent loss compared to traditional AMMs

## Best Practices

1. **Check pool liquidity** before performing large swaps
2. **Set appropriate slippage tolerance** based on pool depth
3. **Monitor price impact** for large trades
4. **Use devnet for testing** before executing on mainnet

## Common Issues and Solutions

### Insufficient Liquidity

If you receive an insufficient liquidity error, try:
1. Reducing the swap amount
2. Using a pool with deeper liquidity
3. Splitting the trade into multiple smaller swaps

### Slippage Tolerance Exceeded

If you receive this error:
1. Increase your slippage tolerance
2. Try with a smaller amount
3. Check if the pool has sufficient liquidity

### Transaction Timeout

Solana transactions have a limited lifetime:
1. Ensure you're using a recent blockhash
2. Sign and send transactions promptly
3. Handle timeout errors gracefully

## Next Steps

- Learn about [Liquidity Provision](./liquidity.md)
- Review the [API Reference](../api/core.md) for detailed function documentation
- Explore [Position Management](../api/position.md)

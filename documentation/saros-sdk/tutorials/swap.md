# Swap Tutorial: @saros-finance/sdk

Learn how to perform token swaps using the Saros SDK.

## Overview

This tutorial will guide you through performing token swaps on the Saros AMM. You'll learn how to get swap quotes, set slippage tolerance, and execute swaps.

## Prerequisites

- Basic understanding of the [Quick Start Guide](../quick-start.md)
- A Solana wallet with sufficient token balances
- Node.js environment set up

## Step-by-Step Guide

### Step 1: Set Up Connection and Import Dependencies

```javascript
import { Connection, PublicKey, Keypair } from '@solana/web3.js';
import { getPoolInfo, getSwapAmountSaros, swapSaros } from '@saros-finance/sdk';

// Initialize connection
const connection = new Connection('https://api.devnet.solana.com');

// For demonstration, we'll use a generated keypair
// In practice, you would use a wallet adapter
const wallet = Keypair.generate();
```

### Step 2: Define Token Information

```javascript
// Define token mint addresses (example tokens on devnet)
const tokenAMint = new PublicKey('TOKEN_A_MINT_ADDRESS');
const tokenBMint = new PublicKey('TOKEN_B_MINT_ADDRESS');

// Define user token accounts
const userTokenAAccount = new PublicKey('USER_TOKEN_A_ACCOUNT');
const userTokenBAccount = new PublicKey('USER_TOKEN_B_ACCOUNT');

// Define pool information
const poolAddress = new PublicKey('POOL_ADDRESS');
```

### Step 3: Get Pool Information

```javascript
// Fetch pool information
const poolInfo = await getPoolInfo(connection, poolAddress);

if (!poolInfo) {
  throw new Error('Failed to fetch pool information');
}

console.log('Pool Info:', poolInfo);
```

### Step 4: Calculate Swap Quote

```javascript
// Define swap parameters
const amountIn = 1000000; // Amount in smallest unit (e.g., lamports for SOL)
const slippage = 0.5; // 0.5% slippage tolerance

// Get swap quote
const swapQuote = await getSwapAmountSaros(
  connection,
  tokenAMint.toString(),
  tokenBMint.toString(),
  amountIn,
  slippage,
  {
    address: poolAddress.toString(),
    tokens: {
      [tokenAMint.toString()]: {
        mintAddress: tokenAMint.toString(),
        decimals: 9, // Adjust based on token decimals
      },
      [tokenBMint.toString()]: {
        mintAddress: tokenBMint.toString(),
        decimals: 9, // Adjust based on token decimals
      },
    },
  }
);

console.log('Expected output amount:', swapQuote.amountOut);
console.log('Minimum output amount with slippage:', swapQuote.amountOutWithSlippage);
console.log('Price impact:', swapQuote.priceImpact, '%');
```

### Step 5: Execute the Swap

```javascript
// Execute the swap
const swapResult = await swapSaros(
  connection,
  userTokenAAccount, // Source token account
  userTokenBAccount, // Destination token account
  amountIn,
  swapQuote.amountOutWithSlippage, // Minimum amount out with slippage
  null, // Host fee owner address (optional)
  poolAddress,
  wallet.publicKey.toString(),
  tokenAMint.toString(),
  tokenBMint.toString()
);

if (swapResult.isError) {
  console.error('Swap failed:', swapResult.mess);
  throw new Error(swapResult.mess);
}

console.log('Swap successful! Transaction hash:', swapResult.mess);
```

## Complete Example

```javascript
import { Connection, PublicKey, Keypair } from '@solana/web3.js';
import { getPoolInfo, getSwapAmountSaros, swapSaros } from '@saros-finance/sdk';

async function performSwap() {
  try {
    // Initialize connection
    const connection = new Connection('https://api.devnet.solana.com');
    
    // Initialize wallet (in practice, use a wallet adapter)
    const wallet = Keypair.generate();
    
    // Define token information
    const tokenAMint = new PublicKey('TOKEN_A_MINT_ADDRESS');
    const tokenBMint = new PublicKey('TOKEN_B_MINT_ADDRESS');
    const userTokenAAccount = new PublicKey('USER_TOKEN_A_ACCOUNT');
    const userTokenBAccount = new PublicKey('USER_TOKEN_B_ACCOUNT');
    const poolAddress = new PublicKey('POOL_ADDRESS');
    
    // Get pool information
    const poolInfo = await getPoolInfo(connection, poolAddress);
    if (!poolInfo) {
      throw new Error('Failed to fetch pool information');
    }
    
    // Calculate swap quote
    const amountIn = 1000000;
    const slippage = 0.5;
    
    const swapQuote = await getSwapAmountSaros(
      connection,
      tokenAMint.toString(),
      tokenBMint.toString(),
      amountIn,
      slippage,
      {
        address: poolAddress.toString(),
        tokens: {
          [tokenAMint.toString()]: {
            mintAddress: tokenAMint.toString(),
            decimals: 9,
          },
          [tokenBMint.toString()]: {
            mintAddress: tokenBMint.toString(),
            decimals: 9,
          },
        },
      }
    );
    
    // Execute the swap
    const swapResult = await swapSaros(
      connection,
      userTokenAAccount,
      userTokenBAccount,
      amountIn,
      swapQuote.amountOutWithSlippage,
      null,
      poolAddress,
      wallet.publicKey.toString(),
      tokenAMint.toString(),
      tokenBMint.toString()
    );
    
    if (swapResult.isError) {
      throw new Error(swapResult.mess);
    }
    
    console.log('Swap successful! Transaction hash:', swapResult.mess);
    return swapResult.mess;
  } catch (error) {
    console.error('Swap operation failed:', error);
    throw error;
  }
}

// Execute the swap
performSwap().then(txHash => {
  console.log('Transaction completed:', txHash);
}).catch(error => {
  console.error('Swap process failed:', error);
});
```

## Best Practices

1. **Always check pool information** before performing swaps to ensure the pool is active.
2. **Set appropriate slippage tolerance** based on pool liquidity and market conditions.
3. **Handle errors gracefully** and provide meaningful feedback to users.
4. **Validate user token balances** before initiating swaps.
5. **Use devnet for testing** before executing on mainnet.

## Common Issues and Solutions

### Insufficient Balance Error

Ensure the user has sufficient balance in their source token account, including funds for transaction fees.

### Slippage Tolerance Exceeded

If you receive this error, increase your slippage tolerance or try with a smaller amount.

### Transaction Timeout

Solana transactions have a limited lifetime. If a transaction times out, you'll need to create a new one with updated blockhash.

## Next Steps

- Learn about [Liquidity Provision](./liquidity.md)
- Explore [Staking Operations](./staking.md)
- Review the [API Reference](../api/swap.md) for detailed function documentation

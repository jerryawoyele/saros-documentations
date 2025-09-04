# Liquidity Provision Tutorial: @saros-finance/sdk

Learn how to add and remove liquidity from Saros AMM pools.

## Overview

This tutorial will guide you through providing liquidity to Saros AMM pools. You'll learn how to add liquidity, remove liquidity, and understand the concepts of LP tokens and impermanent loss.

## Prerequisites

- Basic understanding of the [Quick Start Guide](../quick-start.md)
- A Solana wallet with sufficient token balances
- Node.js environment set up
- Understanding of basic AMM concepts

## Step-by-Step Guide

### Step 1: Set Up Connection and Import Dependencies

```javascript
import { Connection, PublicKey, Keypair } from '@solana/web3.js';
import { 
  getPoolInfo, 
  depositAllTokenTypes, 
  withdrawAllTokenTypes 
} from '@saros-finance/sdk';

// Initialize connection
const connection = new Connection('https://api.devnet.solana.com');

// For demonstration, we'll use a generated keypair
// In practice, you would use a wallet adapter
const wallet = Keypair.generate();
```

### Step 2: Define Pool and Token Information

```javascript
// Define pool address
const poolAddress = new PublicKey('POOL_ADDRESS');

// Define token mint addresses
const token0MintAddress = new PublicKey('TOKEN_0_MINT_ADDRESS');
const token1MintAddress = new PublicKey('TOKEN_1_MINT_ADDRESS');

// Define user token accounts
const userToken0Account = new PublicKey('USER_TOKEN_0_ACCOUNT');
const userToken1Account = new PublicKey('USER_TOKEN_1_ACCOUNT');

// Define user LP token account
const userLpTokenAccount = new PublicKey('USER_LP_TOKEN_ACCOUNT');

// Define token swap program ID
const tokenSwapProgramId = new PublicKey('TOKEN_SWAP_PROGRAM_ID');
```

### Step 3: Get Pool Information

```javascript
// Fetch pool information
const poolInfo = await getPoolInfo(connection, poolAddress);

if (!poolInfo) {
  throw new Error('Failed to fetch pool information');
}

console.log('Pool Info:', poolInfo);

// Extract relevant information
const lpTokenMint = poolInfo.lpTokenMint;
const token0Account = poolInfo.token0Account;
const token1Account = poolInfo.token1Account;
```

### Step 4: Add Liquidity to the Pool

```javascript
// Define liquidity amounts
const token0Amount = 1000000; // Amount in smallest unit
const token1Amount = 2000000; // Amount in smallest unit
const slippage = 0.5; // 0.5% slippage tolerance

// Calculate LP token amount (simplified calculation)
// In practice, use the SDK's calculation functions
const lpTokenAmount = Math.sqrt(token0Amount * token1Amount);

// Add liquidity to the pool
const depositResult = await depositAllTokenTypes(
  connection,
  wallet.publicKey.toString(), // Wallet address
  wallet.publicKey, // User address
  userToken0Account, // User's token 0 account
  userToken1Account, // User's token 1 account
  lpTokenAmount, // LP token amount to mint
  poolAddress, // Pool address
  tokenSwapProgramId, // Token swap program ID
  token0MintAddress, // Token 0 mint address
  token1MintAddress, // Token 1 mint address
  slippage // Slippage tolerance
);

if (depositResult.isError) {
  console.error('Failed to add liquidity:', depositResult.mess);
  throw new Error(depositResult.mess);
}

console.log('Liquidity added successfully! Transaction hash:', depositResult.hash);
```

### Step 5: Remove Liquidity from the Pool

```javascript
// Define amount of LP tokens to burn
const lpTokenAmountToRemove = 500000; // Amount in smallest unit
const slippage = 0.5; // 0.5% slippage tolerance

// Remove liquidity from the pool
const withdrawResult = await withdrawAllTokenTypes(
  connection,
  wallet.publicKey.toString(), // Wallet address
  userLpTokenAccount, // User's LP token account
  userToken0Account, // User's token 0 account (to receive tokens)
  userToken1Account, // User's token 1 account (to receive tokens)
  lpTokenAmountToRemove, // LP token amount to burn
  poolAddress, // Pool address
  tokenSwapProgramId, // Token swap program ID
  token0MintAddress, // Token 0 mint address
  token1MintAddress, // Token 1 mint address
  slippage // Slippage tolerance
);

if (withdrawResult.isError) {
  console.error('Failed to remove liquidity:', withdrawResult.mess);
  throw new Error(withdrawResult.mess);
}

console.log('Liquidity removed successfully! Transaction hash:', withdrawResult.hash);
```

## Complete Example

```javascript
import { Connection, PublicKey, Keypair } from '@solana/web3.js';
import { 
  getPoolInfo, 
  depositAllTokenTypes, 
  withdrawAllTokenTypes 
} from '@saros-finance/sdk';

async function manageLiquidity() {
  try {
    // Initialize connection
    const connection = new Connection('https://api.devnet.solana.com');
    
    // Initialize wallet (in practice, use a wallet adapter)
    const wallet = Keypair.generate();
    
    // Define pool and token information
    const poolAddress = new PublicKey('POOL_ADDRESS');
    const token0MintAddress = new PublicKey('TOKEN_0_MINT_ADDRESS');
    const token1MintAddress = new PublicKey('TOKEN_1_MINT_ADDRESS');
    const userToken0Account = new PublicKey('USER_TOKEN_0_ACCOUNT');
    const userToken1Account = new PublicKey('USER_TOKEN_1_ACCOUNT');
    const userLpTokenAccount = new PublicKey('USER_LP_TOKEN_ACCOUNT');
    const tokenSwapProgramId = new PublicKey('TOKEN_SWAP_PROGRAM_ID');
    
    // Get pool information
    const poolInfo = await getPoolInfo(connection, poolAddress);
    if (!poolInfo) {
      throw new Error('Failed to fetch pool information');
    }
    
    console.log('Pool Info:', poolInfo);
    
    // Add liquidity
    const token0Amount = 1000000;
    const token1Amount = 2000000;
    const slippage = 0.5;
    const lpTokenAmount = Math.sqrt(token0Amount * token1Amount);
    
    console.log('Adding liquidity...');
    const depositResult = await depositAllTokenTypes(
      connection,
      wallet.publicKey.toString(),
      wallet.publicKey,
      userToken0Account,
      userToken1Account,
      lpTokenAmount,
      poolAddress,
      tokenSwapProgramId,
      token0MintAddress,
      token1MintAddress,
      slippage
    );
    
    if (depositResult.isError) {
      throw new Error(depositResult.mess);
    }
    
    console.log('Liquidity added successfully! Transaction hash:', depositResult.hash);
    
    // Wait for a moment before removing liquidity
    await new Promise(resolve => setTimeout(resolve, 5000));
    
    // Remove liquidity
    const lpTokenAmountToRemove = 500000;
    
    console.log('Removing liquidity...');
    const withdrawResult = await withdrawAllTokenTypes(
      connection,
      wallet.publicKey.toString(),
      userLpTokenAccount,
      userToken0Account,
      userToken1Account,
      lpTokenAmountToRemove,
      poolAddress,
      tokenSwapProgramId,
      token0MintAddress,
      token1MintAddress,
      slippage
    );
    
    if (withdrawResult.isError) {
      throw new Error(withdrawResult.mess);
    }
    
    console.log('Liquidity removed successfully! Transaction hash:', withdrawResult.hash);
    
    return {
      depositTx: depositResult.hash,
      withdrawTx: withdrawResult.hash
    };
  } catch (error) {
    console.error('Liquidity management failed:', error);
    throw error;
  }
}

// Execute liquidity management
manageLiquidity().then(result => {
  console.log('Liquidity operations completed:', result);
}).catch(error => {
  console.error('Liquidity management process failed:', error);
});
```

## Understanding LP Tokens

LP (Liquidity Provider) tokens represent your share of the liquidity pool. When you add liquidity, you receive LP tokens proportional to your contribution. When you remove liquidity, you burn these LP tokens to get back your share of the pool's tokens.

## Impermanent Loss

Impermanent loss occurs when the price of tokens in a liquidity pool changes compared to when you deposited them. The more the price changes, the greater the impermanent loss. This is a fundamental concept in AMMs that liquidity providers should understand.

## Best Practices

1. **Understand impermanent loss** before providing liquidity.
2. **Start with small amounts** when testing on devnet.
3. **Monitor pool performance** and adjust your strategy accordingly.
4. **Use appropriate slippage tolerance** to avoid failed transactions.
5. **Keep track of your LP token balances** to manage your positions effectively.

## Common Issues and Solutions

### Insufficient Token Balance

Ensure you have sufficient balances of both tokens in the pair before adding liquidity.

### Slippage Tolerance Exceeded

If you receive this error, increase your slippage tolerance or try with smaller amounts.

### LP Token Account Not Found

Make sure you have created an associated token account for the LP tokens before adding liquidity.

## Next Steps

- Learn about [Swap Operations](./swap.md)
- Explore [Staking Operations](./staking.md)
- Review the [API Reference](../api/) for detailed function documentation

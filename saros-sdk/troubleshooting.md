# Troubleshooting Guide: @saros-finance/sdk

Common issues and solutions when working with the Saros TypeScript SDK.

## Table of Contents

1. [Connection Issues](#connection-issues)
2. [Transaction Failures](#transaction-failures)
3. [Insufficient Balance Errors](#insufficient-balance-errors)
4. [Slippage Errors](#slippage-errors)
5. [Pool Not Found](#pool-not-found)
6. [Token Account Issues](#token-account-issues)
7. [Staking Problems](#staking-problems)
8. [Reward Claiming Issues](#reward-claiming-issues)

## Connection Issues

### Problem

Unable to connect to the Solana network or getting timeout errors.

### Solution

1. **Check RPC endpoint:**
   ```javascript
   // Use a reliable RPC endpoint
   const connection = new Connection('https://api.mainnet-beta.solana.com');
   // Or for devnet
   const connection = new Connection('https://api.devnet.solana.com');
   ```

2. **Add retry mechanism:**
   ```javascript
   async function connectWithRetry(endpoint, maxRetries = 3) {
     for (let i = 0; i < maxRetries; i++) {
       try {
         const connection = new Connection(endpoint);
         // Test connection
         await connection.getSlot();
         return connection;
       } catch (error) {
         if (i === maxRetries - 1) throw error;
         await new Promise(resolve => setTimeout(resolve, 1000 * (i + 1)));
       }
     }
   }
   ```

3. **Use a dedicated RPC provider:** Consider using a dedicated RPC provider like QuickNode or Alchemy for better reliability.

## Transaction Failures

### Problem

Transactions are failing with generic error messages.

### Solution

1. **Check transaction simulation:**
   ```javascript
   try {
     // Simulate transaction before sending
     const simulation = await connection.simulateTransaction(transaction);
     if (simulation.value.err) {
       console.error('Transaction simulation failed:', simulation.value.err);
       return;
     }
   } catch (error) {
     console.error('Simulation error:', error);
     return;
   }
   ```

2. **Verify account ownership:**
   ```javascript
   const accountInfo = await connection.getAccountInfo(accountPubkey);
   if (!accountInfo || accountInfo.owner.toString() !== PROGRAM_ID) {
     throw new Error('Invalid account or wrong program owner');
   }
   ```

3. **Check recent blockhash:**
   ```javascript
   // Ensure recent blockhash
   const { blockhash } = await connection.getLatestBlockhash();
   transaction.recentBlockhash = blockhash;
   ```

## Insufficient Balance Errors

### Problem

Getting "insufficient balance" errors when trying to perform operations.

### Solution

1. **Check token balances:**
   ```javascript
   import { Token, TOKEN_PROGRAM_ID } from '@solana/spl-token';
   
   async function checkTokenBalance(connection, tokenAccount) {
     const accountInfo = await connection.getTokenAccountBalance(tokenAccount);
     return accountInfo.value.uiAmount;
   }
   
   // Check balance before operations
   const balance = await checkTokenBalance(connection, userTokenAccount);
   if (balance < requiredAmount) {
     throw new Error(`Insufficient balance. Required: ${requiredAmount}, Available: ${balance}`);
   }
   ```

2. **Include transaction fees:**
   Remember to account for transaction fees when checking SOL balances:
   ```javascript
   const balance = await connection.getBalance(wallet.publicKey);
   const minBalanceForFee = 5000; // Minimum lamports for transaction fee
   if (balance < (requiredAmount + minBalanceForFee)) {
     throw new Error('Insufficient SOL for transaction fees');
   }
   ```

## Slippage Errors

### Problem

Swap transactions failing with slippage errors.

### Solution

1. **Adjust slippage tolerance:**
   ```javascript
   // For volatile pairs, use higher slippage tolerance
   const slippage = 1.0; // 1% for volatile pairs
   
   // For stable pairs, use lower slippage tolerance
   const slippage = 0.1; // 0.1% for stable pairs
   ```

2. **Check pool liquidity:**
   ```javascript
   const poolInfo = await getPoolInfo(connection, poolAddress);
   if (poolInfo.reserve0 < minimumLiquidity || poolInfo.reserve1 < minimumLiquidity) {
     throw new Error('Pool has insufficient liquidity for this trade size');
   }
   ```

3. **Split large trades:**
   For large trades, consider splitting them into multiple smaller transactions.

## Pool Not Found

### Problem

Getting null or undefined when trying to fetch pool information.

### Solution

1. **Verify pool address:**
   ```javascript
   try {
     new PublicKey(poolAddress);
   } catch (error) {
     throw new Error('Invalid pool address format');
   }
   ```

2. **Check network:**
   Ensure you're using the correct network (mainnet vs devnet) for the pool address.

3. **Verify pool existence:**
   ```javascript
   const accountInfo = await connection.getAccountInfo(poolAddress);
   if (!accountInfo) {
     throw new Error('Pool account does not exist');
   }
   ```

## Token Account Issues

### Problem

Token accounts not found or invalid token accounts.

### Solution

1. **Create associated token accounts:**
   ```javascript
   import { Token, ASSOCIATED_TOKEN_PROGRAM_ID, TOKEN_PROGRAM_ID } from '@solana/spl-token';
   
   async function createAssociatedTokenAccount(connection, wallet, mint) {
     const associatedTokenAddress = await Token.getAssociatedTokenAddress(
       ASSOCIATED_TOKEN_PROGRAM_ID,
       TOKEN_PROGRAM_ID,
       mint,
       wallet.publicKey
     );
     
     const accountInfo = await connection.getAccountInfo(associatedTokenAddress);
     if (!accountInfo) {
       // Create the associated token account
       const transaction = new Transaction().add(
         Token.createAssociatedTokenAccountInstruction(
           ASSOCIATED_TOKEN_PROGRAM_ID,
           TOKEN_PROGRAM_ID,
           mint,
           associatedTokenAddress,
           wallet.publicKey,
           wallet.publicKey
         )
       );
       
       const signature = await connection.sendTransaction(transaction, [wallet]);
       await connection.confirmTransaction(signature);
     }
     
     return associatedTokenAddress;
   }
   ```

2. **Verify token account ownership:**
   ```javascript
   const tokenAccountInfo = await connection.getTokenAccountBalance(tokenAccount);
   if (tokenAccountInfo.value.amount === '0') {
     console.warn('Token account has zero balance');
   }
   ```

## Staking Problems

### Problem

Unable to stake LP tokens or getting errors during staking operations.

### Solution

1. **Check LP token balance:**
   ```javascript
   const lpTokenBalance = await checkTokenBalance(connection, userLpTokenAccount);
   if (lpTokenBalance < amountToStake) {
     throw new Error(`Insufficient LP tokens. Available: ${lpTokenBalance}`);
   }
   ```

2. **Verify farm status:**
   ```javascript
   const farmInfo = await getFarmInfo(connection, farmAddress);
   if (!farmInfo.isActive) {
     throw new Error('Farm is not currently active');
   }
   ```

3. **Check minimum staking amount:**
   Some farms have minimum staking requirements.

## Reward Claiming Issues

### Problem

Unable to claim rewards or zero rewards being claimed.

### Solution

1. **Check reward accrual:**
   ```javascript
   const userStakeInfo = await getUserStakeInfo(connection, userAddress, farmAddress);
   if (userStakeInfo.pendingRewards === 0) {
     console.log('No rewards available to claim');
     return;
   }
   ```

2. **Verify reward token account:**
   Ensure the reward token account exists and is properly initialized.

3. **Check farm reward distribution:**
   Some farms may have paused reward distribution.

## General Debugging Tips

1. **Enable debug logging:**
   ```javascript
   // Set environment variable for debugging
   process.env.DEBUG = 'saros-sdk:*';
   ```

2. **Use Solana Explorer:**
   Check transaction status on [Solana Explorer](https://explorer.solana.com/) using the transaction hash.

3. **Check program logs:**
   ```javascript
   const transactionDetails = await connection.getParsedTransaction(txHash, 'confirmed');
   console.log('Transaction logs:', transactionDetails.meta.logMessages);
   ```

## Need More Help?

If you're still experiencing issues:

1. Check the [FAQ](./faq.md) for common questions
2. Review the [API Reference](./api/) for detailed function documentation
3. File an issue on the [GitHub repository](https://github.com/saros-xyz/saros-sdk/issues)
4. Join the Saros community on Discord for real-time support

## Related Resources

- [Quick Start Guide](./quick-start.md)
- [API Reference](./api/)
- [FAQ](./faq.md)

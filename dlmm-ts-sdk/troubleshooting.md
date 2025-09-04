# Troubleshooting Guide: @saros-finance/dlmm-sdk

Common issues and solutions when working with the Saros DLMM TypeScript SDK.

## Table of Contents

1. [Connection Issues](#connection-issues)
2. [Transaction Failures](#transaction-failures)
3. [Insufficient Balance Errors](#insufficient-balance-errors)
4. [Slippage Errors](#slippage-errors)
5. [Pool Loading Issues](#pool-loading-issues)
6. [Position Management Issues](#position-management-issues)
7. [Fee Claiming Problems](#fee-claiming-problems)
8. [Debugging Tips](#debugging-tips)

## Connection Issues

### Problem: Cannot connect to Solana network

**Error Message**: `Error: Failed to fetch` or `Error: connect ECONNREFUSED`

**Solution**:
1. Check your RPC endpoint URL
2. Verify network connectivity
3. Try a different RPC provider

```javascript
// Check RPC endpoint
const connection = new Connection('https://api.devnet.solana.com');

// Test connection
try {
  const slot = await connection.getSlot();
  console.log('Connection successful, current slot:', slot);
} catch (error) {
  console.error('Connection failed:', error);
}
```

### Problem: Slow RPC responses

**Solution**:
1. Use a premium RPC provider
2. Implement retry logic
3. Add timeouts

```javascript
// Implement retry logic
async function withRetry(fn, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await fn();
    } catch (error) {
      if (i === maxRetries - 1) throw error;
      await new Promise(resolve => setTimeout(resolve, 1000 * (i + 1)));
    }
  }
}

// Usage
const dlmmPool = await withRetry(() => DLMM.create(connection, poolAddress));
```

## Transaction Failures

### Problem: Transaction fails with "Transaction expired"

**Solution**:
1. Increase transaction expiration time
2. Ensure wallet is connected
3. Check for sufficient SOL for fees

```javascript
// Set longer transaction expiration
const recentBlockhash = await connection.getLatestBlockhash();
const transaction = new Transaction({
  recentBlockhash: recentBlockhash.blockhash,
  feePayer: wallet.publicKey,
  blockhash: recentBlockhash.blockhash,
  lastValidBlockHeight: recentBlockhash.lastValidBlockHeight + 150
});
```

### Problem: Transaction fails with "Account not found"

**Solution**:
1. Ensure token accounts exist
2. Create associated token accounts if needed

```javascript
import { getOrCreateAssociatedTokenAccount } from '@solana/spl-token';

// Create token accounts if they don't exist
const tokenXAccount = await getOrCreateAssociatedTokenAccount(
  connection,
  wallet, // payer
  dlmmPool.tokenX,
  wallet.publicKey
);
```

## Insufficient Balance Errors

### Problem: "Insufficient token balance" error

**Solution**:
1. Check token account balances
2. Ensure sufficient SOL for transaction fees
3. Verify token decimals

```javascript
// Check token balances
const tokenXAccount = await connection.getTokenAccountBalance(tokenXAccountPubkey);
const tokenYAccount = await connection.getTokenAccountBalance(tokenYAccountPubkey);

console.log('Token X balance:', tokenXAccount.value.uiAmount);
console.log('Token Y balance:', tokenYAccount.value.uiAmount);

// Check SOL balance
const solBalance = await connection.getBalance(wallet.publicKey);
console.log('SOL balance:', solBalance / 1e9);
```

### Problem: Incorrect token amounts

**Solution**:
1. Account for token decimals
2. Use BigInt for large numbers

```javascript
// Correctly handle token decimals
const tokenXDecimals = 6; // Example: 6 decimals
const amountX = 1n * 10n ** BigInt(tokenXDecimals); // 1 token with correct decimals

// Or use a helper function
function toTokenAmount(amount, decimals) {
  return BigInt(Math.floor(amount * 10 ** decimals));
}

const amountX = toTokenAmount(1.5, 6); // 1.5 tokens with 6 decimals
```

## Slippage Errors

### Problem: Swap fails due to slippage

**Solution**:
1. Increase slippage tolerance
2. Check pool liquidity
3. Split large trades

```javascript
// Check pool liquidity before large swaps
const swapQuote = dlmmPool.swapQuote(amountIn, swapForY, slippage);

console.log('Price impact:', swapQuote.priceImpact.toFixed(2) + '%');

if (swapQuote.priceImpact > 5) {
  console.warn('High price impact, consider splitting the trade');
}

// Use appropriate slippage tolerance
const slippage = swapQuote.priceImpact > 1 ? swapQuote.priceImpact * 2 : 0.5;
```

## Pool Loading Issues

### Problem: Cannot load pool data

**Error Message**: `Error: Pool not found` or `Error: Invalid pool address`

**Solution**:
1. Verify pool address
2. Check if pool exists on the network
3. Ensure correct network (devnet vs mainnet)

```javascript
// Validate pool address
try {
  const poolPubkey = new PublicKey('POOL_ADDRESS');
  // Address is valid if no error is thrown
} catch (error) {
  console.error('Invalid pool address:', error);
}

// Check if account exists
const accountInfo = await connection.getAccountInfo(poolPubkey);
if (!accountInfo) {
  console.error('Pool account does not exist');
}
```

## Position Management Issues

### Problem: Cannot find user positions

**Solution**:
1. Verify wallet address
2. Check if positions exist
3. Ensure correct pool address

```javascript
// Debug position fetching
console.log('Wallet public key:', wallet.publicKey.toString());

const positions = await dlmmPool.getPositionsByUser(wallet.publicKey);
console.log('Positions found:', positions.length);

if (positions.length === 0) {
  console.log('No positions found for this wallet in this pool');
}
```

### Problem: Cannot remove liquidity

**Solution**:
1. Verify position ownership
2. Check liquidity amounts
3. Ensure position is active

```javascript
// Validate position before removing liquidity
const positions = await dlmmPool.getPositionsByUser(wallet.publicKey);

if (positions.length > 0) {
  const position = positions[0];
  console.log('Position liquidity:', position.totalXAmount, position.totalYAmount);
  
  if (position.totalXAmount > 0n || position.totalYAmount > 0n) {
    // Safe to remove liquidity
    const removeTx = await dlmmPool.removeLiquidity(
      wallet.publicKey,
      position.positionData.positionBinData
    );
  } else {
    console.log('No liquidity to remove');
  }
}
```

## Fee Claiming Problems

### Problem: Fee claiming fails

**Solution**:
1. Verify position ownership
2. Check if fees are available
3. Ensure sufficient SOL for transaction

```javascript
// Check if fees are available before claiming
const positions = await dlmmPool.getPositionsByUser(wallet.publicKey);

positions.forEach((position, index) => {
  // Note: Actual fee checking would depend on SDK implementation
  console.log(`Position ${index + 1} fees:`, {
    xFee: position.totalXAmount > 0n ? 'Available' : 'None',
    yFee: position.totalYAmount > 0n ? 'Available' : 'None'
  });
});
```

## Debugging Tips

### 1. Enable Detailed Logging

```javascript
// Add logging to track execution
console.log('Starting DLMM operation...');

try {
  const result = await dlmmPool.someOperation();
  console.log('Operation successful:', result);
} catch (error) {
  console.error('Operation failed:', error);
  console.error('Error stack:', error.stack);
}
```

### 2. Check SDK Version

```bash
npm list @saros-finance/dlmm-sdk
```

Ensure you're using the latest version compatible with your implementation.

### 3. Use Solana Explorer

Check transaction status on [Solana Explorer](https://explorer.solana.com/) to get more details about failed transactions.

### 4. Test with Minimal Examples

Isolate issues by creating minimal reproduction cases:

```javascript
// Minimal swap example for testing
import { DLMM } from '@saros-finance/dlmm-sdk';
import { Connection, PublicKey, Keypair } from '@solana/web3.js';

async function testSwap() {
  const connection = new Connection('https://api.devnet.solana.com');
  const poolAddress = new PublicKey('POOL_ADDRESS');
  
  try {
    const dlmmPool = await DLMM.create(connection, poolAddress);
    console.log('Pool loaded successfully');
    
    const swapQuote = dlmmPool.swapQuote(1000000n, true, 0.5);
    console.log('Swap quote generated');
    
    // If we get here, the basic functionality works
    console.log('Basic DLMM functionality working correctly');
  } catch (error) {
    console.error('Test failed:', error);
  }
}
```

## Getting Help

If you're still experiencing issues:

1. Check the [FAQ](./faq.md) for common questions
2. Review the [API Reference](./api/core.md) for detailed function documentation
3. Look at the [Examples](./examples/) for working code
4. File an issue on the SDK repository if you believe you've found a bug

## Related Resources

- [Developer Experience Analysis](./developer-experience.md)
- [API Reference](./api/core.md)
- [Examples](./examples/)
- [Tutorials](./tutorials/)

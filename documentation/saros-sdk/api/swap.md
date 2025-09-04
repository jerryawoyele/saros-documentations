# Swap Functions API Reference: @saros-finance/sdk

Detailed documentation for all swap-related functions in the Saros SDK.

## Table of Contents

1. [getPoolInfo](#getpoolinfo)
2. [getSwapAmountSaros](#getswapamountsaros)
3. [swapSaros](#swapsaros)
4. [swapTransSaros](#swaptranssaros)

## getPoolInfo

Fetches information about a specific liquidity pool.

### Syntax

```javascript
getPoolInfo(connection, poolAddress)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `connection` | `Connection` | Solana RPC connection |
| `poolAddress` | `PublicKey` | Address of the liquidity pool |

### Returns

`Promise<PoolInfo | null>` - Pool information or null if not found

### Example

```javascript
import { Connection, PublicKey } from '@solana/web3.js';
import { getPoolInfo } from '@saros-finance/sdk';

const connection = new Connection('https://api.devnet.solana.com');
const poolAddress = new PublicKey('POOL_ADDRESS');

const poolInfo = await getPoolInfo(connection, poolAddress);
console.log(poolInfo);
```

## getSwapAmountSaros

Calculates the expected output amount for a swap operation.

### Syntax

```javascript
getSwapAmountSaros(connection, fromCoin, toCoin, amount, slippage, pool)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `connection` | `Connection` | Solana RPC connection |
| `fromCoin` | `string` | Mint address of the source token |
| `toCoin` | `string` | Mint address of the destination token |
| `amount` | `number` | Amount of source tokens to swap |
| `slippage` | `number` | Slippage tolerance in percentage (e.g., 0.5 for 0.5%) |
| `pool` | `PoolInfo` | Pool information object |

### Returns

`Promise<SwapQuote>` - Swap quote containing expected output amounts

### Example

```javascript
import { Connection } from '@solana/web3.js';
import { getSwapAmountSaros } from '@saros-finance/sdk';

const connection = new Connection('https://api.devnet.solana.com');
const fromCoin = 'TOKEN_A_MINT_ADDRESS';
const toCoin = 'TOKEN_B_MINT_ADDRESS';
const amount = 1000000; // 1 token
const slippage = 0.5; // 0.5% slippage
const pool = { /* pool information */ };

const swapQuote = await getSwapAmountSaros(
  connection,
  fromCoin,
  toCoin,
  amount,
  slippage,
  pool
);

console.log('Expected output:', swapQuote.amountOut);
console.log('Minimum output with slippage:', swapQuote.amountOutWithSlippage);
```

## swapSaros

Executes a token swap operation.

### Syntax

```javascript
swapSaros(connection, userTokenSource, userTokenDestination, amountFrom, minimumAmountTo, hostFeeOwnerAddress, poolAddress, walletAddress, fromCoinMint, toCoinMint)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `connection` | `Connection` | Solana RPC connection |
| `userTokenSource` | `PublicKey` | User's source token account |
| `userTokenDestination` | `PublicKey` | User's destination token account |
| `amountFrom` | `number` | Amount of source tokens to swap |
| `minimumAmountTo` | `number` | Minimum amount of destination tokens to receive |
| `hostFeeOwnerAddress` | `string | null` | Host fee owner address (optional) |
| `poolAddress` | `PublicKey` | Address of the liquidity pool |
| `walletAddress` | `string` | User's wallet address |
| `fromCoinMint` | `string` | Mint address of the source token |
| `toCoinMint` | `string` | Mint address of the destination token |

### Returns

`Promise<SwapResult>` - Swap result containing transaction hash or error message

### Example

```javascript
import { Connection, PublicKey } from '@solana/web3.js';
import { swapSaros } from '@saros-finance/sdk';

const connection = new Connection('https://api.devnet.solana.com');
const userTokenSource = new PublicKey('USER_SOURCE_ACCOUNT');
const userTokenDestination = new PublicKey('USER_DESTINATION_ACCOUNT');
const amountFrom = 1000000; // 1 token
const minimumAmountTo = 995000; // Expected amount minus slippage
const hostFeeOwnerAddress = null;
const poolAddress = new PublicKey('POOL_ADDRESS');
const walletAddress = 'USER_WALLET_ADDRESS';
const fromCoinMint = 'TOKEN_A_MINT_ADDRESS';
const toCoinMint = 'TOKEN_B_MINT_ADDRESS';

const swapResult = await swapSaros(
  connection,
  userTokenSource,
  userTokenDestination,
  amountFrom,
  minimumAmountTo,
  hostFeeOwnerAddress,
  poolAddress,
  walletAddress,
  fromCoinMint,
  toCoinMint
);

if (!swapResult.isError) {
  console.log('Swap successful! Transaction hash:', swapResult.mess);
} else {
  console.error('Swap failed:', swapResult.mess);
}
```

## swapTransSaros

Creates a transaction for a token swap operation without executing it.

### Syntax

```javascript
swapTransSaros(connection, userTokenSource, userTokenDestination, amountFrom, minimumAmountTo, hostFeeOwnerAddress, poolAddress, walletAddress, fromCoinMint, toCoinMint)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `connection` | `Connection` | Solana RPC connection |
| `userTokenSource` | `PublicKey` | User's source token account |
| `userTokenDestination` | `PublicKey` | User's destination token account |
| `amountFrom` | `number` | Amount of source tokens to swap |
| `minimumAmountTo` | `number` | Minimum amount of destination tokens to receive |
| `hostFeeOwnerAddress` | `string | null` | Host fee owner address (optional) |
| `poolAddress` | `PublicKey` | Address of the liquidity pool |
| `walletAddress` | `string` | User's wallet address |
| `fromCoinMint` | `string` | Mint address of the source token |
| `toCoinMint` | `string` | Mint address of the destination token |

### Returns

`Promise<Transaction>` - Prepared swap transaction

### Example

```javascript
import { Connection, PublicKey } from '@solana/web3.js';
import { swapTransSaros } from '@saros-finance/sdk';

const connection = new Connection('https://api.devnet.solana.com');
const userTokenSource = new PublicKey('USER_SOURCE_ACCOUNT');
const userTokenDestination = new PublicKey('USER_DESTINATION_ACCOUNT');
const amountFrom = 1000000; // 1 token
const minimumAmountTo = 995000; // Expected amount minus slippage
const hostFeeOwnerAddress = null;
const poolAddress = new PublicKey('POOL_ADDRESS');
const walletAddress = 'USER_WALLET_ADDRESS';
const fromCoinMint = 'TOKEN_A_MINT_ADDRESS';
const toCoinMint = 'TOKEN_B_MINT_ADDRESS';

const swapTransaction = await swapTransSaros(
  connection,
  userTokenSource,
  userTokenDestination,
  amountFrom,
  minimumAmountTo,
  hostFeeOwnerAddress,
  poolAddress,
  walletAddress,
  fromCoinMint,
  toCoinMint
);

// Sign and send the transaction with the user's wallet
// const transactionHash = await connection.sendTransaction(swapTransaction, [wallet]);
```

## Related Resources

- [Swap Tutorial](../tutorials/swap.md)
- [Basic Swap Example](../examples/swap-example.md)

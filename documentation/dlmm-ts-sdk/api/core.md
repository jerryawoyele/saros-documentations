# Core Functions API Reference: @saros-finance/dlmm-sdk

Detailed documentation for all core functions in the Saros DLMM TypeScript SDK.

## Table of Contents

1. [DLMM Class](#dlmm-class)
2. [create](#create)
3. [swapQuote](#swapquote)
4. [swap](#swap)
5. [getPriceOfBinByBinId](#getpriceofbinbybinid)
6. [getActiveBins](#getactivebins)

## DLMM Class

The main class for interacting with Saros DLMM pools.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `pubkey` | `PublicKey` | The pool's public key |
| `tokenX` | `PublicKey` | The mint address of token X |
| `tokenY` | `PublicKey` | The mint address of token Y |
| `activeBinId` | `number` | The ID of the currently active bin |
| `bins` | `Bin[]` | Array of all bins in the pool |

## create

Creates a DLMM instance by loading pool data from the blockchain.

### Syntax

```javascript
static async create(connection, poolAddress)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `connection` | `Connection` | Solana RPC connection |
| `poolAddress` | `PublicKey` | Address of the DLMM pool |

### Returns

`Promise<DLMM>` - DLMM instance

### Example

```javascript
import { DLMM } from '@saros-finance/dlmm-sdk';
import { Connection, PublicKey } from '@solana/web3.js';

const connection = new Connection('https://api.devnet.solana.com');
const poolAddress = new PublicKey('POOL_ADDRESS');

const dlmmPool = await DLMM.create(connection, poolAddress);
console.log('Pool loaded:', dlmmPool.pubkey.toString());
```

## swapQuote

Calculates the expected output amount for a swap operation.

### Syntax

```javascript
swapQuote(amountIn, swapForY, slippage)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `amountIn` | `bigint` | Amount of input tokens |
| `swapForY` | `boolean` | true if swapping X for Y, false if swapping Y for X |
| `slippage` | `number` | Slippage tolerance in percentage (e.g., 0.5 for 0.5%) |

### Returns

`SwapQuote` - Swap quote containing expected output amounts and price impact

### Example

```javascript
const amountIn = 1000000n; // 1 token
const slippage = 0.5; // 0.5% slippage
const swapForY = true; // Swapping X for Y

const swapQuote = dlmmPool.swapQuote(amountIn, swapForY, slippage);

console.log('Amount In:', swapQuote.amountIn.toString());
console.log('Amount Out:', swapQuote.amountOut.toString());
console.log('Min Amount Out:', swapQuote.minAmountOut.toString());
console.log('Price Impact:', swapQuote.priceImpact);
```

## swap

Prepares a transaction for a token swap operation.

### Syntax

```javascript
async swap(walletPubkey, swapQuote, swapForY)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `walletPubkey` | `PublicKey` | User's wallet public key |
| `swapQuote` | `SwapQuote` | Swap quote from swapQuote() |
| `swapForY` | `boolean` | true if swapping X for Y, false if swapping Y for X |

### Returns

`Promise<Transaction>` - Prepared swap transaction

### Example

```javascript
const swapQuote = dlmmPool.swapQuote(1000000n, true, 0.5);
const swapTx = await dlmmPool.swap(wallet.publicKey, swapQuote, true);

// Sign and send transaction
// const swapTxHash = await connection.sendTransaction(swapTx, [wallet]);
```

## getPriceOfBinByBinId

Gets the price of a specific bin by its ID.

### Syntax

```javascript
getPriceOfBinByBinId(binId)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `binId` | `number` | ID of the bin |

### Returns

`number` - Price of the bin

### Example

```javascript
const binId = dlmmPool.activeBinId;
const price = dlmmPool.getPriceOfBinByBinId(binId);
console.log('Price of active bin:', price);
```

## getActiveBins

Gets information about the active bins in the pool.

### Syntax

```javascript
getActiveBins()
```

### Parameters

None

### Returns

`ActiveBin[]` - Array of active bin information

### Example

```javascript
const activeBins = dlmmPool.getActiveBins();
console.log('Active bins count:', activeBins.length);

activeBins.forEach(bin => {
  console.log('Bin ID:', bin.binId);
  console.log('Price:', bin.price);
  console.log('Liquidity:', bin.liquidity);
});
```

## Related Resources

- [Swap Tutorial](../tutorials/swap.md)
- [Basic Swap Example](../examples/swap-example.md)

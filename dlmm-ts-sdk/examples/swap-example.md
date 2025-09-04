# Basic Swap Example: @saros-finance/dlmm-sdk

This example demonstrates how to perform a basic token swap using the Saros DLMM SDK.

## Code Example

```javascript
import { DLMM } from '@saros-finance/dlmm-sdk';
import { Connection, PublicKey, Keypair } from '@solana/web3.js';

// Configuration
const RPC_ENDPOINT = 'https://api.devnet.solana.com';
const POOL_ADDRESS = 'POOL_ADDRESS_HERE';

async function performBasicDlmmSwap() {
  try {
    // Initialize connection
    const connection = new Connection(RPC_ENDPOINT);
    
    // Initialize wallet (in practice, use a wallet adapter)
    const wallet = Keypair.generate();
    
    // Load DLMM pool
    console.log('Loading DLMM pool...');
    const poolAddress = new PublicKey(POOL_ADDRESS);
    const dlmmPool = await DLMM.create(connection, poolAddress);
    
    console.log('Pool loaded successfully');
    console.log('Pool address:', dlmmPool.pubkey.toString());
    console.log('Token X:', dlmmPool.tokenX.toString());
    console.log('Token Y:', dlmmPool.tokenY.toString());
    console.log('Active bin ID:', dlmmPool.activeBinId);
    
    // Define swap parameters
    const amountIn = 1000000n; // 1 token (assuming 6 decimals)
    const slippage = 0.5; // 0.5% slippage tolerance
    const swapForY = true; // true if swapping token X for Y
    
    // Get swap quote
    console.log('Getting swap quote...');
    const swapQuote = dlmmPool.swapQuote(
      amountIn,
      swapForY,
      slippage
    );
    
    console.log('Swap Quote:');
    console.log('  Amount In:', swapQuote.amountIn.toString());
    console.log('  Amount Out:', swapQuote.amountOut.toString());
    console.log('  Minimum Amount Out:', swapQuote.minAmountOut.toString());
    console.log('  Price Impact:', swapQuote.priceImpact.toFixed(4) + '%');
    
    // Prepare swap transaction
    console.log('Preparing swap transaction...');
    const swapTx = await dlmmPool.swap(
      wallet.publicKey,
      swapQuote,
      swapForY
    );
    
    console.log('Swap transaction prepared successfully!');
    console.log('Transaction instructions:', swapTx.instructions.length);
    
    // In a real application, you would use a wallet adapter to sign and send
    // const swapTxHash = await window.solana.signAndSendTransaction(swapTx);
    
    return {
      poolAddress: dlmmPool.pubkey.toString(),
      swapQuote: {
        amountIn: swapQuote.amountIn.toString(),
        amountOut: swapQuote.amountOut.toString(),
        minAmountOut: swapQuote.minAmountOut.toString(),
        priceImpact: swapQuote.priceImpact
      },
      transactionPrepared: true
    };
  } catch (error) {
    console.error('DLMM swap failed:', error);
    throw error;
  }
}

// Execute the swap
performBasicDlmmSwap()
  .then(result => {
    console.log('DLMM swap operation completed:', result);
  })
  .catch(error => {
    console.error('DLMM swap process failed:', error);
  });
```

## How to Run

1. Install dependencies:
   ```bash
   npm install @saros-finance/dlmm-sdk @solana/web3.js
   ```

2. Replace the placeholder addresses with actual addresses:
   - `POOL_ADDRESS_HERE` with the actual pool address

3. Run the script:
   ```bash
   node basic-dlmm-swap.js
   ```

## Expected Output

When run successfully, the script will output:

```
Loading DLMM pool...
Pool loaded successfully
Pool address: ACTUAL_POOL_ADDRESS
Token X: TOKEN_X_MINT
Token Y: TOKEN_Y_MINT
Active bin ID: 123456
Getting swap quote...
Swap Quote:
  Amount In: 1000000
  Amount Out: 995000
  Minimum Amount Out: 990025
  Price Impact: 0.1234%
Preparing swap transaction...
Swap transaction prepared successfully!
Transaction instructions: 3
DLMM swap operation completed: {
  poolAddress: 'ACTUAL_POOL_ADDRESS',
  swapQuote: {
    amountIn: '1000000',
    amountOut: '995000',
    minAmountOut: '990025',
    priceImpact: 0.1234
  },
  transactionPrepared: true
}
```

## Key Points

1. **BigInt Usage**: DLMM SDK uses BigInt for token amounts to handle large numbers accurately.

2. **Slippage Tolerance**: The example uses 0.5% slippage tolerance to protect against price changes.

3. **Price Impact**: DLMM provides price impact information to help users understand the cost of their trades.

4. **Transaction Preparation**: The example shows how to prepare transactions without executing them.

## Testing on Devnet

This example is designed to be tested on Solana's devnet. To test on mainnet, simply change the RPC endpoint to a mainnet endpoint.

## Related Resources

- [Swap Tutorial](../tutorials/swap.md)
- [API Reference: Core Functions](../api/core.md)

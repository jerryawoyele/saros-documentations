# Basic Swap Example: @saros-finance/sdk

This example demonstrates how to perform a basic token swap using the Saros SDK.

## Code Example

```javascript
import { Connection, PublicKey } from '@solana/web3.js';
import { getPoolInfo, getSwapAmountSaros, swapSaros } from '@saros-finance/sdk';

// Configuration
const RPC_ENDPOINT = 'https://api.devnet.solana.com';
const POOL_ADDRESS = 'POOL_ADDRESS_HERE';
const TOKEN_A_MINT = 'TOKEN_A_MINT_ADDRESS';
const TOKEN_B_MINT = 'TOKEN_B_MINT_ADDRESS';

async function performBasicSwap() {
  try {
    // Initialize connection
    const connection = new Connection(RPC_ENDPOINT);
    
    // Get pool information
    const poolAddress = new PublicKey(POOL_ADDRESS);
    const poolInfo = await getPoolInfo(connection, poolAddress);
    
    if (!poolInfo) {
      throw new Error('Failed to fetch pool information');
    }
    
    console.log('Pool Info:', poolInfo);
    
    // Define swap parameters
    const amountIn = 1000000; // 1 token (assuming 6 decimals)
    const slippage = 0.5; // 0.5% slippage tolerance
    
    // Get swap quote
    const swapQuote = await getSwapAmountSaros(
      connection,
      TOKEN_A_MINT,
      TOKEN_B_MINT,
      amountIn,
      slippage,
      {
        address: POOL_ADDRESS,
        tokens: {
          [TOKEN_A_MINT]: {
            mintAddress: TOKEN_A_MINT,
            decimals: 6,
          },
          [TOKEN_B_MINT]: {
            mintAddress: TOKEN_B_MINT,
            decimals: 6,
          },
        },
      }
    );
    
    console.log('Swap Quote:', swapQuote);
    
    // In a real application, you would use actual user accounts
    // For this example, we're using placeholder addresses
    const userSourceAccount = new PublicKey('USER_SOURCE_TOKEN_ACCOUNT');
    const userDestinationAccount = new PublicKey('USER_DESTINATION_TOKEN_ACCOUNT');
    const userWallet = 'USER_WALLET_ADDRESS';
    
    // Execute the swap (in a real app, this would be signed by the user's wallet)
    /*
    const swapResult = await swapSaros(
      connection,
      userSourceAccount,
      userDestinationAccount,
      amountIn,
      swapQuote.amountOutWithSlippage,
      null, // Host fee owner address
      poolAddress,
      userWallet,
      TOKEN_A_MINT,
      TOKEN_B_MINT
    );
    
    if (swapResult.isError) {
      throw new Error(swapResult.mess);
    }
    
    console.log('Swap successful! Transaction hash:', swapResult.mess);
    return swapResult.mess;
    */
    
    // For demonstration, we'll just return the quote
    return swapQuote;
  } catch (error) {
    console.error('Swap failed:', error);
    throw error;
  }
}

// Execute the swap
performBasicSwap()
  .then(result => {
    console.log('Swap operation completed:', result);
  })
  .catch(error => {
    console.error('Swap process failed:', error);
  });
```

## How to Run

1. Install dependencies:
   ```bash
   npm install @saros-finance/sdk @solana/web3.js
   ```

2. Replace the placeholder addresses with actual addresses:
   - `POOL_ADDRESS_HERE` with the actual pool address
   - `TOKEN_A_MINT_ADDRESS` and `TOKEN_B_MINT_ADDRESS` with actual token mint addresses
   - `USER_SOURCE_TOKEN_ACCOUNT` and `USER_DESTINATION_TOKEN_ACCOUNT` with actual user token accounts
   - `USER_WALLET_ADDRESS` with the actual user wallet address

3. Run the script:
   ```bash
   node basic-swap.js
   ```

## Expected Output

When run successfully, the script will output:

```
Pool Info: { /* pool information */ }
Swap Quote: { 
  amountOut: 995000,
  amountOutWithSlippage: 990025,
  priceImpact: 0.1
}
Swap operation completed: { 
  amountOut: 995000,
  amountOutWithSlippage: 990025,
  priceImpact: 0.1
}
```

## Key Points

1. **Slippage Tolerance**: The example uses 0.5% slippage tolerance to protect against price changes during transaction execution.

2. **Pool Information**: Always fetch pool information before performing swaps to ensure the pool is active and has sufficient liquidity.

3. **Error Handling**: The example includes proper error handling for common failure scenarios.

4. **Transaction Signing**: In a real application, transactions would need to be signed by the user's wallet.

## Testing on Devnet

This example is designed to be tested on Solana's devnet. To test on mainnet, simply change the RPC endpoint to a mainnet endpoint.

## Related Resources

- [Swap Tutorial](../tutorials/swap.md)
- [API Reference: Swap Functions](../api/swap.md)

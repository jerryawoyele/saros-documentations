# Liquidity Management Example: @saros-finance/sdk

This example demonstrates how to add and remove liquidity from Saros AMM pools using the Saros SDK.

## Code Example

```javascript
import { Connection, PublicKey } from '@solana/web3.js';
import { 
  getPoolInfo, 
  depositAllTokenTypes, 
  withdrawAllTokenTypes 
} from '@saros-finance/sdk';

// Configuration
const RPC_ENDPOINT = 'https://api.devnet.solana.com';
const POOL_ADDRESS = 'POOL_ADDRESS_HERE';
const TOKEN_0_MINT = 'TOKEN_0_MINT_ADDRESS';
const TOKEN_1_MINT = 'TOKEN_1_MINT_ADDRESS';
const TOKEN_SWAP_PROGRAM_ID = 'TOKEN_SWAP_PROGRAM_ID';

async function manageLiquidity() {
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
    
    // Define liquidity parameters
    const token0Amount = 1000000; // 1 token (assuming 6 decimals)
    const token1Amount = 2000000; // 2 tokens (assuming 6 decimals)
    const slippage = 0.5; // 0.5% slippage tolerance
    
    // Calculate LP token amount (simplified)
    const lpTokenAmount = Math.sqrt(token0Amount * token1Amount);
    
    // In a real application, you would use actual user accounts
    // For this example, we're using placeholder addresses
    const userToken0Account = new PublicKey('USER_TOKEN_0_ACCOUNT');
    const userToken1Account = new PublicKey('USER_TOKEN_1_ACCOUNT');
    const userLpTokenAccount = new PublicKey('USER_LP_TOKEN_ACCOUNT');
    const userWallet = 'USER_WALLET_ADDRESS';
    
    // Add liquidity to the pool (in a real app, this would be signed by the user's wallet)
    /*
    console.log('Adding liquidity...');
    const depositResult = await depositAllTokenTypes(
      connection,
      userWallet,
      new PublicKey(userWallet),
      userToken0Account,
      userToken1Account,
      lpTokenAmount,
      poolAddress,
      new PublicKey(TOKEN_SWAP_PROGRAM_ID),
      new PublicKey(TOKEN_0_MINT),
      new PublicKey(TOKEN_1_MINT),
      slippage
    );
    
    if (depositResult.isError) {
      throw new Error(depositResult.mess);
    }
    
    console.log('Liquidity added successfully! Transaction hash:', depositResult.hash);
    
    // Wait before removing liquidity
    await new Promise(resolve => setTimeout(resolve, 5000));
    
    // Remove liquidity from the pool (in a real app, this would be signed by the user's wallet)
    const lpTokenAmountToRemove = lpTokenAmount / 2; // Remove half of the liquidity
    
    console.log('Removing liquidity...');
    const withdrawResult = await withdrawAllTokenTypes(
      connection,
      userWallet,
      userLpTokenAccount,
      userToken0Account,
      userToken1Account,
      lpTokenAmountToRemove,
      poolAddress,
      new PublicKey(TOKEN_SWAP_PROGRAM_ID),
      new PublicKey(TOKEN_0_MINT),
      new PublicKey(TOKEN_1_MINT),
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
    */
    
    // For demonstration, we'll just return the parameters
    return {
      token0Amount,
      token1Amount,
      lpTokenAmount,
      slippage
    };
  } catch (error) {
    console.error('Liquidity management failed:', error);
    throw error;
  }
}

// Execute liquidity management
manageLiquidity()
  .then(result => {
    console.log('Liquidity operations completed:', result);
  })
  .catch(error => {
    console.error('Liquidity management process failed:', error);
  });
```

## How to Run

1. Install dependencies:
   ```bash
   npm install @saros-finance/sdk @solana/web3.js
   ```

2. Replace the placeholder addresses with actual addresses:
   - `POOL_ADDRESS_HERE` with the actual pool address
   - `TOKEN_0_MINT_ADDRESS` and `TOKEN_1_MINT_ADDRESS` with actual token mint addresses
   - `TOKEN_SWAP_PROGRAM_ID` with the actual token swap program ID
   - `USER_TOKEN_0_ACCOUNT`, `USER_TOKEN_1_ACCOUNT`, and `USER_LP_TOKEN_ACCOUNT` with actual user token accounts
   - `USER_WALLET_ADDRESS` with the actual user wallet address

3. Run the script:
   ```bash
   node liquidity-management.js
   ```

## Expected Output

When run successfully, the script will output:

```
Pool Info: { /* pool information */ }
Liquidity operations completed: { 
  token0Amount: 1000000,
  token1Amount: 2000000,
  lpTokenAmount: 1414213,
  slippage: 0.5
}
```

## Key Points

1. **Balanced Proportion**: When adding liquidity, you need to provide tokens in the same proportion as the current pool ratio to avoid impermanent loss.

2. **Slippage Tolerance**: The example uses 0.5% slippage tolerance to protect against price changes during transaction execution.

3. **LP Token Calculation**: The example shows a simplified calculation for LP tokens. In practice, the SDK handles this automatically.

4. **Transaction Signing**: In a real application, transactions would need to be signed by the user's wallet.

## Testing on Devnet

This example is designed to be tested on Solana's devnet. To test on mainnet, simply change the RPC endpoint to a mainnet endpoint.

## Related Resources

- [Liquidity Tutorial](../tutorials/liquidity.md)
- [API Reference: Farm Functions](../api/farm.md)

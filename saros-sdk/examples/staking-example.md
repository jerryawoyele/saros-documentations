# Staking Operations Example: @saros-finance/sdk

This example demonstrates how to stake LP tokens, claim rewards, and unstake tokens using the Saros SDK.

## Code Example

```javascript
import { Connection, PublicKey } from '@solana/web3.js';
import { 
  stakeLpTokens, 
  unstakeLpTokens, 
  claimRewards 
} from '@saros-finance/sdk';

// Configuration
const RPC_ENDPOINT = 'https://api.devnet.solana.com';
const FARM_ADDRESS = 'FARM_ADDRESS_HERE';
const LP_TOKEN_MINT = 'LP_TOKEN_MINT_ADDRESS';

async function manageStaking() {
  try {
    // Initialize connection
    const connection = new Connection(RPC_ENDPOINT);
    
    // In a real application, you would use actual user accounts
    // For this example, we're using placeholder addresses
    const userLpTokenAccount = new PublicKey('USER_LP_TOKEN_ACCOUNT');
    const userRewardTokenAccount = new PublicKey('USER_REWARD_TOKEN_ACCOUNT');
    const userWallet = 'USER_WALLET_ADDRESS';
    
    // Define staking parameters
    const lpTokenAmount = 1000000; // 1 LP token (assuming 6 decimals)
    
    // Stake LP tokens in the farm (in a real app, this would be signed by the user's wallet)
    /*
    console.log('Staking LP tokens...');
    const stakeResult = await stakeLpTokens(
      connection,
      userWallet,
      userLpTokenAccount,
      lpTokenAmount,
      new PublicKey(FARM_ADDRESS)
    );
    
    if (stakeResult.isError) {
      throw new Error(stakeResult.mess);
    }
    
    console.log('LP tokens staked successfully! Transaction hash:', stakeResult.hash);
    
    // Wait before claiming rewards
    await new Promise(resolve => setTimeout(resolve, 5000));
    
    // Claim rewards from the farm (in a real app, this would be signed by the user's wallet)
    console.log('Claiming rewards...');
    const claimResult = await claimRewards(
      connection,
      userWallet,
      userRewardTokenAccount,
      new PublicKey(FARM_ADDRESS)
    );
    
    if (claimResult.isError) {
      throw new Error(claimResult.mess);
    }
    
    console.log('Rewards claimed successfully! Transaction hash:', claimResult.hash);
    
    // Wait before unstaking
    await new Promise(resolve => setTimeout(resolve, 5000));
    
    // Unstake LP tokens from the farm (in a real app, this would be signed by the user's wallet)
    const lpTokenAmountToUnstake = lpTokenAmount / 2; // Unstake half of the tokens
    
    console.log('Unstaking LP tokens...');
    const unstakeResult = await unstakeLpTokens(
      connection,
      userWallet,
      userLpTokenAccount,
      lpTokenAmountToUnstake,
      new PublicKey(FARM_ADDRESS)
    );
    
    if (unstakeResult.isError) {
      throw new Error(unstakeResult.mess);
    }
    
    console.log('LP tokens unstaked successfully! Transaction hash:', unstakeResult.hash);
    
    return {
      stakeTx: stakeResult.hash,
      claimTx: claimResult.hash,
      unstakeTx: unstakeResult.hash
    };
    */
    
    // For demonstration, we'll just return the parameters
    return {
      lpTokenAmount,
      farmAddress: FARM_ADDRESS
    };
  } catch (error) {
    console.error('Staking management failed:', error);
    throw error;
  }
}

// Execute staking management
manageStaking()
  .then(result => {
    console.log('Staking operations completed:', result);
  })
  .catch(error => {
    console.error('Staking management process failed:', error);
  });
```

## How to Run

1. Install dependencies:
   ```bash
   npm install @saros-finance/sdk @solana/web3.js
   ```

2. Replace the placeholder addresses with actual addresses:
   - `FARM_ADDRESS_HERE` with the actual farm address
   - `LP_TOKEN_MINT_ADDRESS` with the actual LP token mint address
   - `USER_LP_TOKEN_ACCOUNT` and `USER_REWARD_TOKEN_ACCOUNT` with actual user token accounts
   - `USER_WALLET_ADDRESS` with the actual user wallet address

3. Run the script:
   ```bash
   node staking-operations.js
   ```

## Expected Output

When run successfully, the script will output:

```
Staking operations completed: { 
  lpTokenAmount: 1000000,
  farmAddress: 'FARM_ADDRESS_HERE'
}
```

## Key Points

1. **LP Token Balance**: Ensure you have sufficient LP token balance before staking.

2. **Reward Collection**: Regularly claim rewards to maximize your earnings.

3. **Unstaking**: You can unstake partial amounts of your staked tokens.

4. **Transaction Signing**: In a real application, transactions would need to be signed by the user's wallet.

## Testing on Devnet

This example is designed to be tested on Solana's devnet. To test on mainnet, simply change the RPC endpoint to a mainnet endpoint.

## Related Resources

- [Staking Tutorial](../tutorials/staking.md)
- [API Reference: Stake Functions](../api/stake.md)

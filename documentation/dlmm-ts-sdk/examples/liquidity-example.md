# Liquidity Management Example: @saros-finance/dlmm-sdk

This example demonstrates how to add and manage liquidity in Saros DLMM pools using different strategies.

## Code Example

```javascript
import { DLMM, StrategyType } from '@saros-finance/dlmm-sdk';
import { Connection, PublicKey, Keypair } from '@solana/web3.js';

// Configuration
const RPC_ENDPOINT = 'https://api.devnet.solana.com';
const POOL_ADDRESS = 'POOL_ADDRESS_HERE';

async function manageDlmmLiquidity() {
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
    console.log('Active bin ID:', dlmmPool.activeBinId);
    console.log('Total bins:', dlmmPool.bins.length);
    
    // Define liquidity parameters
    const amountX = 1000000n; // 1 token X (assuming 6 decimals)
    const amountY = 2000000n; // 2 tokens Y (assuming 6 decimals)
    
    // Add liquidity using spot strategy
    console.log('Adding liquidity with spot strategy...');
    const spotLiquidityParams = {
      amountX,
      amountY,
      strategy: StrategyType.SPOT_IMBALANCED
    };
    
    const spotLiquidityTx = await dlmmPool.addLiquidityByStrategy(
      wallet.publicKey,
      spotLiquidityParams
    );
    
    console.log('Spot liquidity transaction prepared successfully!');
    console.log('Transaction instructions:', spotLiquidityTx.instructions.length);
    
    // Add liquidity using curve strategy
    console.log('Adding liquidity with curve strategy...');
    const curveLiquidityParams = {
      amountX,
      amountY,
      strategy: StrategyType.CURVE_IMBALANCED
    };
    
    const curveLiquidityTx = await dlmmPool.addLiquidityByStrategy(
      wallet.publicKey,
      curveLiquidityParams
    );
    
    console.log('Curve liquidity transaction prepared successfully!');
    console.log('Transaction instructions:', curveLiquidityTx.instructions.length);
    
    // Get user positions
    console.log('Fetching user positions...');
    const userPositions = await dlmmPool.getPositionsByUser(wallet.publicKey);
    
    console.log('User positions found:', userPositions.length);
    
    if (userPositions.length > 0) {
      const firstPosition = userPositions[0];
      console.log('First position details:');
      console.log('  Total X Amount:', firstPosition.totalXAmount.toString());
      console.log('  Total Y Amount:', firstPosition.totalYAmount.toString());
      console.log('  Position Count:', firstPosition.positionData.positionBinData.length);
      
      // Remove liquidity from first position (partial removal)
      console.log('Removing partial liquidity from first position...');
      
      // For demonstration, we'll remove from just the first bin
      const firstBinData = firstPosition.positionData.positionBinData[0];
      const removeBinData = [{
        binId: firstBinData.binId,
        liquidity: firstBinData.liquidity.shrn(1), // Remove half liquidity
        xAmount: firstBinData.xAmount.shrn(1), // Remove half X amount
        yAmount: firstBinData.yAmount.shrn(1) // Remove half Y amount
      }];
      
      const removeLiquidityTx = await dlmmPool.removeLiquidity(
        wallet.publicKey,
        removeBinData
      );
      
      console.log('Remove liquidity transaction prepared successfully!');
      console.log('Transaction instructions:', removeLiquidityTx.instructions.length);
    }
    
    return {
      poolAddress: dlmmPool.pubkey.toString(),
      userPositions: userPositions.length,
      spotLiquidityPrepared: true,
      curveLiquidityPrepared: true,
      removeLiquidityPrepared: userPositions.length > 0
    };
  } catch (error) {
    console.error('DLMM liquidity management failed:', error);
    throw error;
  }
}

// Execute liquidity management
manageDlmmLiquidity()
  .then(result => {
    console.log('DLMM liquidity operations completed:', result);
  })
  .catch(error => {
    console.error('DLMM liquidity management process failed:', error);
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
   node dlmm-liquidity-management.js
   ```

## Expected Output

When run successfully, the script will output:

```
Loading DLMM pool...
Pool loaded successfully
Pool address: ACTUAL_POOL_ADDRESS
Active bin ID: 123456
Total bins: 45
Adding liquidity with spot strategy...
Spot liquidity transaction prepared successfully!
Transaction instructions: 5
Adding liquidity with curve strategy...
Curve liquidity transaction prepared successfully!
Transaction instructions: 7
Fetching user positions...
User positions found: 2
First position details:
  Total X Amount: 1000000
  Total Y Amount: 2000000
  Position Count: 3
Removing partial liquidity from first position...
Remove liquidity transaction prepared successfully!
Transaction instructions: 4
DLMM liquidity operations completed: {
  poolAddress: 'ACTUAL_POOL_ADDRESS',
  userPositions: 2,
  spotLiquidityPrepared: true,
  curveLiquidityPrepared: true,
  removeLiquidityPrepared: true
}
```

## Key Points

1. **Strategy Types**: DLMM supports different liquidity provision strategies (SPOT, CURVE, etc.) for different risk profiles.

2. **BigInt Usage**: All token amounts are handled as BigInt for precision.

3. **Position Management**: Users can have multiple positions and manage them individually.

4. **Partial Removal**: Liquidity can be removed partially from specific bins.

## Testing on Devnet

This example is designed to be tested on Solana's devnet. To test on mainnet, simply change the RPC endpoint to a mainnet endpoint.

## Related Resources

- [Liquidity Tutorial](../tutorials/liquidity.md)
- [API Reference: Liquidity Functions](../api/liquidity.md)

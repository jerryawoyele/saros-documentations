# Frequently Asked Questions: @saros-finance/sdk

Common questions and answers about the Saros TypeScript SDK.

## General Questions

### What is the @saros-finance/sdk?

The @saros-finance/sdk is a TypeScript library that provides developers with easy-to-use functions for interacting with the Saros Finance protocol on Solana. It includes functionality for swapping tokens, providing liquidity, and staking LP tokens to earn rewards.

### Which Solana networks does the SDK support?

The SDK supports both Solana mainnet-beta and devnet. You can configure the network by specifying the appropriate RPC endpoint when initializing the connection.

### How do I install the SDK?

You can install the SDK using npm:

```bash
npm install @saros-finance/sdk
```

### What are the prerequisites for using the SDK?

- Node.js 14 or higher
- A Solana wallet (for signing transactions)
- Basic knowledge of Solana development
- Understanding of DeFi concepts

## Installation and Setup

### How do I set up the SDK in my project?

```javascript
import SarosSDK from '@saros-finance/sdk';
import { Connection } from '@solana/web3.js';

const connection = new Connection('https://api.mainnet-beta.solana.com');
const sarosSDK = SarosSDK;
```

### Can I use the SDK with other Solana libraries?

Yes, the SDK is designed to work seamlessly with other Solana libraries like @solana/web3.js and @solana/spl-token.

### How do I configure the SDK for devnet testing?

Simply change the RPC endpoint when initializing the connection:

```javascript
const connection = new Connection('https://api.devnet.solana.com');
```

## Swap Operations

### How do I perform a token swap?

```javascript
const result = await swapSaros(
  connection,
  userTokenSourceAddress,
  userTokenDestinationAddress,
  amountFrom,
  minimumAmountTo,
  hostFeeOwnerAddress,
  poolAddress,
  walletAddress,
  fromCoinMint,
  toCoinMint
);
```

### What is slippage tolerance?

Slippage tolerance is the maximum percentage difference you're willing to accept between the quoted price and the actual price at execution time. Higher slippage tolerance allows transactions to succeed in volatile markets but may result in less favorable prices.

### How do I calculate the minimum amount out with slippage?

```javascript
const swapQuote = await getSwapAmountSaros(
  connection,
  fromCoin,
  toCoin,
  amount,
  slippage,
  pool
);

const minimumAmountOut = swapQuote.amountOutWithSlippage;
```

## Liquidity Operations

### How do I add liquidity to a pool?

```javascript
const result = await depositAllTokenTypes(
  connection,
  walletAddress,
  userAddress,
  userToken0Address,
  userToken1Address,
  lpTokenAmount,
  poolAddress,
  tokenSwapProgramId,
  token0MintAddress,
  token1MintAddress,
  slippage
);
```

### What are LP tokens?

LP (Liquidity Provider) tokens represent your share of a liquidity pool. When you add liquidity, you receive LP tokens proportional to your contribution. These tokens can be staked to earn additional rewards.

### What is impermanent loss?

Impermanent loss occurs when the price of tokens in a liquidity pool changes compared to when you deposited them. The more the price changes, the greater the impermanent loss. This is a fundamental concept in AMMs that liquidity providers should understand.

## Staking and Farming

### How do I stake LP tokens?

```javascript
const result = await stakeLpTokens(
  connection,
  walletAddress,
  userLpTokenAccount,
  lpTokenAmount,
  farmAddress
);
```

### How do I claim my rewards?

```javascript
const result = await claimRewards(
  connection,
  walletAddress,
  userRewardTokenAccount,
  farmAddress
);
```

### Can I unstake only a portion of my LP tokens?

Yes, you can specify the exact amount of LP tokens you want to unstake:

```javascript
const result = await unstakeLpTokens(
  connection,
  walletAddress,
  userLpTokenAccount,
  partialAmount,
  farmAddress
);
```

## Error Handling

### What should I do if a transaction fails?

1. Check the error message for specific details
2. Verify your token balances
3. Ensure all required accounts exist
4. Check the transaction on Solana Explorer
5. Review the [Troubleshooting Guide](./troubleshooting.md)

### How do I handle insufficient balance errors?

Always check token balances before performing operations:

```javascript
const balance = await connection.getTokenAccountBalance(tokenAccount);
if (balance.value.uiAmount < requiredAmount) {
  throw new Error('Insufficient balance');
}
```

## Performance and Best Practices

### How can I improve the performance of my application?

1. Cache frequently accessed data like pool information
2. Use connection pooling for high-throughput applications
3. Implement retry mechanisms for failed transactions
4. Batch related operations when possible

### What are the best practices for error handling?

1. Always check transaction simulations before sending
2. Implement proper error logging
3. Provide user-friendly error messages
4. Handle network timeouts gracefully

### How do I handle rate limiting?

1. Implement exponential backoff for retry attempts
2. Cache data to reduce RPC calls
3. Consider using a dedicated RPC provider
4. Batch requests when possible

## Security

### Is the SDK secure to use?

The SDK is designed with security in mind, but you should always:
1. Audit the code before using it in production
2. Keep dependencies up to date
3. Follow Solana security best practices
4. Test thoroughly on devnet before mainnet deployment

### How do I protect user funds?

1. Always validate user inputs
2. Implement proper slippage protection
3. Use secure wallet integration
4. Provide clear transaction confirmations

## Development and Testing

### How do I test my integration with the SDK?

1. Use Solana's devnet for testing
2. Create mock implementations for unit tests
3. Test edge cases like insufficient balances
4. Simulate network failures

### Where can I find example implementations?

Check out the [Code Examples](./examples/) directory for working examples of common use cases.

## Support

### Where can I get help if I encounter issues?

1. Review the [Troubleshooting Guide](./troubleshooting.md)
2. Check the [API Reference](./api/) for detailed function documentation
3. File an issue on the [GitHub repository](https://github.com/saros-xyz/saros-sdk/issues)
4. Join the Saros community on Discord for real-time support

### How do I contribute to the SDK?

1. Fork the repository on GitHub
2. Create a feature branch
3. Implement your changes
4. Add tests for new functionality
5. Submit a pull request

## Updates and Maintenance

### How often is the SDK updated?

The SDK is updated regularly to fix bugs, add new features, and maintain compatibility with the Saros protocol.

### How do I stay informed about updates?

1. Watch the GitHub repository
2. Join the Saros Discord community
3. Follow Saros on Twitter
4. Check the changelog in the repository

### What happens if I don't update the SDK?

Using an outdated version may result in:
1. Compatibility issues with protocol upgrades
2. Missing security fixes
3. Lack of support for new features
4. Potential bugs that have been fixed in newer versions

## Related Resources

- [Quick Start Guide](./quick-start.md)
- [Troubleshooting Guide](./troubleshooting.md)
- [API Reference](./api/)
- [Code Examples](./examples/)

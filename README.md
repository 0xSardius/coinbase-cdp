# Coinbase CDP AgentKit Skill

A Claude Code skill for building blockchain-enabled AI agents with Coinbase Developer Platform (CDP).

## Installation

### From skills.sh

```bash
claude skills add coinbase-cdp
```

### Manual Installation

Clone this repository to your `.claude/skills/` directory:

```bash
git clone https://github.com/0xSardius/coinbase-cdp ~/.claude/skills/coinbase-cdp
```

## What This Skill Does

Helps you build AI agents that interact with blockchain networks using Coinbase's AgentKit toolkit:

- **AgentKit Setup** - Initialize agents with wallet and action providers
- **Wallet Management** - CDP Wallet v1/v2, Viem, Privy, Solana keypair providers
- **Action Providers** - Create custom blockchain actions, use built-in providers
- **Framework Integration** - LangChain, Vercel AI SDK, OpenAI Agents SDK, MCP
- **Multi-chain Support** - Ethereum, Base, Polygon, Arbitrum, Optimism, Solana

## When to Use

This skill activates when you're working on:

- Building onchain AI agents
- Integrating CDP wallets into applications
- Creating custom action providers
- Setting up LangChain/Vercel AI SDK with blockchain capabilities
- Deploying tokens, NFTs, or smart contracts via agents

## Quick Example

```typescript
import { AgentKit, CdpWalletProvider, walletActionProvider } from "@coinbase/agentkit";

const walletProvider = await CdpWalletProvider.configureWithWallet({
  apiKeyName: process.env.CDP_API_KEY_NAME,
  apiKeyPrivate: process.env.CDP_API_KEY_PRIVATE_KEY,
  networkId: "base-sepolia",
});

const agentKit = await AgentKit.from({
  walletProvider,
  actionProviders: [walletActionProvider()],
});
```

## Resources

- [Coinbase CDP Documentation](https://docs.cdp.coinbase.com)
- [AgentKit GitHub](https://github.com/coinbase/agentkit)
- [CDP Portal](https://portal.cdp.coinbase.com) - Get API keys

## License

MIT

---
name: coinbase-cdp
description: Build blockchain-enabled AI agents with Coinbase Developer Platform (CDP). Use when developing with AgentKit, CDP wallets, onchain actions, or integrating AI frameworks (LangChain, Vercel AI SDK, OpenAI Agents SDK, MCP) with Ethereum, Base, or Solana. Triggers on CDP, AgentKit, Coinbase wallet, onchain agent, blockchain AI agent, or crypto AI development tasks.
---

# Coinbase Developer Platform (CDP) AgentKit

Build AI agents that interact with blockchain networks using Coinbase's AgentKit toolkit.

## Quick Start

### Create a New Project

**TypeScript:**
```bash
npm create onchain-agent@latest
```

**Python:**
```bash
pipx run create-onchain-agent
```

### Minimal AgentKit Setup

**TypeScript:**
```typescript
import {
  AgentKit,
  CdpWalletProvider,
  walletActionProvider,
  cdpApiActionProvider,
} from "@coinbase/agentkit";

// Configure wallet provider
const walletProvider = await CdpWalletProvider.configureWithWallet({
  apiKeyName: process.env.CDP_API_KEY_NAME,
  apiKeyPrivate: process.env.CDP_API_KEY_PRIVATE_KEY?.replace(/\\n/g, "\n"),
  networkId: "base-sepolia", // or "base-mainnet", "ethereum-mainnet", etc.
});

// Initialize AgentKit with action providers
const agentKit = await AgentKit.from({
  walletProvider,
  actionProviders: [
    walletActionProvider(),
    cdpApiActionProvider({
      apiKeyName: process.env.CDP_API_KEY_NAME,
      apiKeyPrivateKey: process.env.CDP_API_KEY_PRIVATE_KEY?.replace(/\\n/g, "\n"),
    }),
  ],
});
```

**Python:**
```python
from coinbase_agentkit import (
    AgentKit,
    AgentKitConfig,
    CdpWalletProvider,
    CdpWalletProviderConfig,
    cdp_api_action_provider,
)

wallet_provider = CdpWalletProvider(CdpWalletProviderConfig(
    api_key_name="CDP_API_KEY_NAME",
    api_key_private="CDP_API_KEY_PRIVATE_KEY",
    network_id="base-sepolia",
))

agent_kit = AgentKit(AgentKitConfig(
    wallet_provider=wallet_provider,
    action_providers=[cdp_api_action_provider()],
))
```

## Environment Variables

```bash
CDP_API_KEY_NAME=your_cdp_key_name        # From portal.cdp.coinbase.com
CDP_API_KEY_PRIVATE_KEY=your_private_key  # Include full key with newlines
OPENAI_API_KEY=your_openai_key            # For LangChain/OpenAI integrations
NETWORK_ID=base-sepolia                   # Network to use
```

## Wallet Providers

### CDP Wallet v2 (Recommended)

```typescript
import { CdpV2WalletProvider } from "@coinbase/agentkit";

const walletProvider = await CdpV2WalletProvider.configureWithWallet({
  apiKeyId: process.env.CDP_API_KEY_ID,
  apiKeySecret: process.env.CDP_API_KEY_SECRET,
  walletSecret: process.env.CDP_WALLET_SECRET,
  networkId: "base-sepolia", // Supports EVM and Solana
  address: process.env.ADDRESS as `0x${string}` | undefined, // Optional existing address
  idempotencyKey: process.env.IDEMPOTENCY_KEY, // Optional for account creation
});
```

### CDP Wallet v1

```typescript
import { CdpWalletProvider } from "@coinbase/agentkit";

const walletProvider = await CdpWalletProvider.configureWithWallet({
  apiKeyName: "CDP_API_KEY_NAME",
  apiKeyPrivate: "CDP_API_KEY_PRIVATE_KEY",
  networkId: "base-mainnet",
});

// From mnemonic
const walletProvider = await CdpWalletProvider.configureWithWallet({
  mnemonicPhrase: "your twelve word mnemonic phrase here",
});

// Export wallet data
const walletData = await walletProvider.exportWallet();

// Import from wallet data
const walletProvider = await CdpWalletProvider.configureWithWallet({
  cdpWalletData: "WALLET_DATA_JSON_STRING",
  apiKeyName: "CDP_API_KEY_NAME",
  apiKeyPrivate: "CDP_API_KEY_PRIVATE_KEY",
});
```

### Viem Wallet Provider

```typescript
import { ViemWalletProvider } from "@coinbase/agentkit";
import { privateKeyToAccount } from "viem/accounts";
import { baseSepolia } from "viem/chains";
import { http, createWalletClient } from "viem";

const account = privateKeyToAccount("0x...");
const client = createWalletClient({
  account,
  chain: baseSepolia,
  transport: http(),
});
const walletProvider = new ViemWalletProvider(client);
```

### Solana Keypair Wallet

```typescript
import { SolanaKeypairWalletProvider, SOLANA_NETWORK_ID } from "@coinbase/agentkit";

const walletProvider = await SolanaKeypairWalletProvider.fromNetwork(
  "solana-devnet", // or "solana-mainnet", "solana-testnet"
  process.env.SOLANA_PRIVATE_KEY
);

// Or with custom RPC
const walletProvider = await SolanaKeypairWalletProvider.fromRpcUrl(
  "https://your-rpc-url.com",
  process.env.SOLANA_PRIVATE_KEY
);
```

### Privy Server Wallet

```typescript
import { PrivyWalletProvider } from "@coinbase/agentkit";

// EVM
const walletProvider = await PrivyWalletProvider.configureWithWallet({
  appId: "PRIVY_APP_ID",
  appSecret: "PRIVY_APP_SECRET",
  chainId: "84532", // base-sepolia
  walletId: "PRIVY_WALLET_ID", // optional
});

// Solana
const walletProvider = await PrivyWalletProvider.configureWithWallet({
  appId: "PRIVY_APP_ID",
  appSecret: "PRIVY_APP_SECRET",
  chainType: "solana",
  networkId: "solana-devnet",
});
```

## Action Providers

### Built-in Actions

Default wallet actions:
- `get_wallet_details` - Get wallet address and details
- `native_transfer` - Transfer native assets (ETH, SOL, etc.)
- `get_balance` - Get asset balances

### Adding Action Providers

```typescript
import {
  walletActionProvider,
  erc721ActionProvider,
  cdpApiActionProvider,
  cdpWalletActionProvider,
  pythActionProvider,
} from "@coinbase/agentkit";

const agentKit = await AgentKit.from({
  walletProvider,
  actionProviders: [
    walletActionProvider(),
    erc721ActionProvider(),
    pythActionProvider(),
    cdpApiActionProvider({
      apiKeyName: process.env.CDP_API_KEY_NAME,
      apiKeyPrivateKey: process.env.CDP_API_KEY_PRIVATE_KEY?.replace(/\\n/g, "\n"),
    }),
  ],
});
```

### Creating Custom Action Providers

**TypeScript:**
```typescript
import { ActionProvider, WalletProvider, Network, CreateAction } from "@coinbase/agentkit";
import { z } from "zod";

// tsconfig.json requires: "experimentalDecorators": true, "emitDecoratorMetadata": true

const MyActionSchema = z.object({
  recipient: z.string().describe("The recipient address"),
  amount: z.string().describe("The amount to send"),
});

class MyActionProvider extends ActionProvider<WalletProvider> {
  constructor() {
    super("my-action-provider", []);
  }

  @CreateAction({
    name: "my-custom-action",
    description: "Description of what this action does",
    schema: MyActionSchema,
  })
  async myAction(
    walletProvider: WalletProvider,
    args: z.infer<typeof MyActionSchema>
  ): Promise<string> {
    // Implement action logic
    return `Sent ${args.amount} to ${args.recipient}`;
  }

  supportsNetwork = (network: Network) => true;
}

export const myActionProvider = () => new MyActionProvider();
```

**Python:**
```python
from pydantic import BaseModel
from coinbase_agentkit import ActionProvider, WalletProvider, Network, create_action

class MyActionSchema(BaseModel):
    recipient: str
    amount: str

class MyActionProvider(ActionProvider):
    def __init__(self):
        super().__init__("my-action-provider", [])

    @create_action(
        name="my-custom-action",
        description="Description of what this action does",
        schema=MyActionSchema
    )
    def my_action(self, wallet_provider: WalletProvider, args: dict) -> str:
        return f"Sent {args['amount']} to {args['recipient']}"

    def supports_network(self, network: Network) -> bool:
        return True

def my_action_provider():
    return MyActionProvider()
```

## Framework Integrations

### LangChain

```typescript
import { getLangChainTools } from "@coinbase/agentkit-langchain";

const tools = await getLangChainTools(agentKit);

// Use with LangChain agent
import { ChatOpenAI } from "@langchain/openai";
import { createReactAgent } from "@langchain/langgraph/prebuilt";

const llm = new ChatOpenAI({ model: "gpt-4" });
const agent = createReactAgent({ llm, tools });
```

**Python:**
```python
from coinbase_agentkit_langchain import get_langchain_tools

tools = get_langchain_tools(agent_kit)

from langchain_openai import ChatOpenAI
from langgraph.prebuilt import create_react_agent

llm = ChatOpenAI(model="gpt-4")
agent = create_react_agent(llm, tools)
```

### Vercel AI SDK

```typescript
import { getVercelAITools } from "@coinbase/agentkit";
import { openai } from "@ai-sdk/openai";
import { generateText } from "ai";

const tools = await getVercelAITools(agentKit);

const result = await generateText({
  model: openai("gpt-4"),
  tools,
  maxSteps: 10,
  prompt: "What is my wallet address?",
});
```

### Model Context Protocol (MCP)

For Claude Desktop integration, configure `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "agentkit": {
      "command": "node",
      "args": ["/path/to/agentkit/mcp-server/index.js"],
      "env": {
        "CDP_API_KEY_NAME": "your_key_name",
        "CDP_API_KEY_PRIVATE_KEY": "your_private_key"
      }
    }
  }
}
```

### OpenAI Agents SDK (Python)

```python
from agents import Agent, Runner
from coinbase_agentkit import AgentKit

agent_kit = AgentKit(config)
tools = agent_kit.get_tools()

agent = Agent(
    name="Crypto Agent",
    instructions="You are a helpful crypto assistant.",
    tools=tools,
)

runner = Runner(agent)
result = runner.run("What is my wallet balance?")
```

## Supported Networks

**EVM Networks:**
- `base-mainnet`, `base-sepolia`
- `ethereum-mainnet`, `ethereum-sepolia`
- `polygon-mainnet`, `polygon-amoy`
- `arbitrum-mainnet`, `arbitrum-sepolia`
- `optimism-mainnet`, `optimism-sepolia`

**Solana Networks:**
- `solana-mainnet`
- `solana-devnet`
- `solana-testnet`

## Common Patterns

### Persisting Wallet Data

```typescript
import * as fs from "fs";

// Save wallet
const walletData = await walletProvider.exportWallet();
fs.writeFileSync("wallet_data.txt", walletData);

// Load wallet
const savedData = fs.readFileSync("wallet_data.txt", "utf8");
const walletProvider = await CdpWalletProvider.configureWithWallet({
  cdpWalletData: savedData,
  apiKeyName: process.env.CDP_API_KEY_NAME,
  apiKeyPrivate: process.env.CDP_API_KEY_PRIVATE_KEY,
});
```

### Network Switching

Each network requires a separate wallet. Rename `wallet_data.txt` when switching networks to create a new wallet.

### Test Interactions

```
What is your wallet address?
Transfer 0.001 ETH to 0x4c8bbcfc6DaE447228FcbB220C1DD4cae623EaaF
Get the balance of my wallet
Deploy an ERC-20 token with total supply 1 billion
What is the price of BTC?
```

## Troubleshooting

### CDP Action Provider Issues
- Verify CDP API keys are correctly set in environment
- Check network is supported by the action provider
- Ensure sufficient funds for transactions

### Model Provider Issues
- Confirm correct API key for your model provider
- Use a model that supports tool usage (e.g., GPT-4, Claude)
- Install the correct model provider package

### Wallet Issues
- Different networks require different wallets
- Delete/rename `wallet_data.txt` to create a new wallet
- Check private key format (should start with `0x` for EVM)

### Debugging

```typescript
const tools = await getVercelAITools(agentKit, { debug: true });
```

## Package References

**npm:**
- `@coinbase/agentkit`
- `@coinbase/agentkit-langchain`
- `@coinbase/coinbase-sdk`

**PyPI:**
- `coinbase-agentkit`
- `coinbase-agentkit-langchain`
- `cdp-sdk`

## Resources

- [AgentKit GitHub](https://github.com/coinbase/agentkit)
- [CDP Portal](https://portal.cdp.coinbase.com) - Get API keys
- [CDP Documentation](https://docs.cdp.coinbase.com)
- [Replit Templates](https://replit.com/@CoinbaseDev)

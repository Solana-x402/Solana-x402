# X402 Protocol - Solana API

> **The future of API monetization.** Pay-per-request blockchain data access with zero registration.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![Solana](https://img.shields.io/badge/Solana-Mainnet-purple)](https://solana.com)
[![Status](https://img.shields.io/badge/Status-Live-brightgreen)](https://x402.org)

## 🚀 What is X402?

X402 is a revolutionary protocol that enables **autonomous agents and developers** to access Solana blockchain data through a pay-per-request model using the HTTP 402 Payment Required standard. No registration, no API keys, no rate limits just code, payment, and data.

### Key Features

- 🔓 **Zero Registration** - No sign-up forms, no email verification, no waiting
- ⚡ **Instant Access** - Make a request, pay $0.01, get your data in ~1 second
- 🔐 **Payment IS Authentication** - Cryptographic payment proof replaces API keys
- 🤖 **Agent Native** - Designed for autonomous systems from day one
- 📈 **Unlimited Scale** - Pay per request, no artificial limits or throttling
- 💰 **True Pay-Per-Use** - $0.01 per request, only pay for what you consume

## 🎯 Why X402?

### The Problem with Traditional APIs

- ❌ **API Key Hell** - Manual registration, key rotation, security overhead
- ❌ **Rate Limiting** - Artificial constraints, throttling, unpredictable access
- ❌ **Subscription Lock-in** - Monthly fees, tier limitations, unused capacity waste
- ❌ **Human Required** - Agents can't autonomously discover and pay for services

### The X402 Solution

- ✅ **Zero Registration** - Instant access, payment IS authentication
- ✅ **Unlimited Scale** - Pay per request, no artificial limits
- ✅ **True Pay-Per-Use** - $0.01 per request, only pay for what you consume
- ✅ **Agent Native** - Fully autonomous discovery, payment, and consumption

## 🏗️ How It Works

```
1. REQUEST     → Agent makes HTTP call to endpoint
2. 402 RESPONSE → Server returns payment details
3. ON-CHAIN PAY → Solana micropayment
4. PROOF SENT   → Payment signature attached to retry
5. DATA DELIVERED → Instant response with data
```

## 📡 API Endpoints

### Account Operations

Get comprehensive account information, transaction history, and portfolio data.

| Endpoint                                 | Description                                  | Price |
| ---------------------------------------- | -------------------------------------------- | ----- |
| `GET /account/{address}`                 | Account details including balance and tokens | $0.01 |
| `GET /account/{address}/spl-transfers`   | SPL token transfer history                   | $0.01 |
| `GET /account/{address}/swaps`           | Token swap transactions across DEXs          | $0.01 |
| `GET /account/{address}/balance-changes` | Balance change activities with context       | $0.01 |
| `GET /account/{address}/portfolio`       | Complete portfolio overview with USD values  | $0.01 |
| `GET /account/{address}/metadata`        | Account metadata and program associations    | $0.01 |

### Token Data

Access token-specific information including transfers, prices, and holders.

| Endpoint                      | Description                           | Price |
| ----------------------------- | ------------------------------------- | ----- |
| `GET /token/{mint}/transfers` | All transfer events for a token       | $0.01 |
| `GET /token/{mint}/swaps`     | Swap activity across all DEXs         | $0.01 |
| `GET /token/{mint}/metadata`  | Token name, symbol, decimals, supply  | $0.01 |
| `GET /token/{mint}/price`     | Current and historical price data     | $0.01 |
| `GET /token/{mint}/holders`   | Top holders with balance distribution | $0.01 |

### Transaction Tools

Decode and analyze Solana transactions with detailed breakdowns.

| Endpoint                              | Description                          | Price |
| ------------------------------------- | ------------------------------------ | ----- |
| `GET /transaction/{signature}`        | Complete transaction information     | $0.01 |
| `GET /transaction/{signature}/decode` | Human-readable instruction breakdown | $0.01 |

### Market Data

Real-time market data and price feeds.

| Endpoint            | Description                      | Price |
| ------------------- | -------------------------------- | ----- |
| `GET /price/{mint}` | Current market price and metrics | $0.01 |

### Trading Execution

Execute token purchases and sales through aggregated DEX routing.

| Endpoint      | Description                          | Price                                |
| ------------- | ------------------------------------ | ------------------------------------ |
| `POST /trade` | Buy/sell tokens with optimal routing | $0.01 + 0.25% built into transaction |

## 💻 Quick Start

### Basic Request Flow

```javascript
// 1. Make initial request
const response = await fetch("https://api.solana402.xyz/account/8xKw...9mPq");

// 2. Receive 402 Payment Required
if (response.status === 402) {
  const paymentDetails = await response.json();
  // {
  //   "payment_address": "9yL1...8nQr",
  //   "amount_lamports": 10000000,
  //   "request_id": "req_abc123"
  // }

  // 3. Make Solana payment
  const signature = await sendPayment(paymentDetails.payment_address, paymentDetails.amount_lamports);

  // 4. Retry with proof
  const dataResponse = await fetch("https://api.solana402.xyz/account/8xKw...9mPq", {
    headers: {
      "X-Payment-Signature": signature,
      "X-Request-ID": paymentDetails.request_id,
    },
  });

  // 5. Receive data
  const data = await dataResponse.json();
  console.log(data);
}
```

### Example Response

```json
{
  "address": "8xKw...9mPq",
  "balance": "123.45 SOL",
  "lamports": 123450000000,
  "executable": false,
  "owner": "11111111111111111111111111111111",
  "tokens": [
    {
      "symbol": "USDC",
      "balance": "1000.00",
      "value_usd": "1000.00"
    }
  ]
}
```

## 🪙 SOLx402 Token

The protocol token that captures value from API usage.

### Token Benefits

**💰 Earn from Usage**

- 100% of API fees used for buybacks
- Every $0.01 request fuels deflationary pressure
- Supply continuously reduced over time

**⚡ Save on Requests**

- Token holders get discounted API requests
- Lower costs for high-volume users
- Utility beyond speculation

### Tokenomics

| Metric                  | Value        |
| ----------------------- | ------------ |
| API Request Fee         | $0.01        |
| Trading Transaction Fee | 0.25%        |
| Fees to Buybacks        | 100%         |
| Supply Model            | Deflationary |

### The Flywheel Effect

```
Revenue → Accumulate → Buyback → Burn → Higher Value → More Usage → Revenue...
```

Higher usage generates more fees, which fuel larger buybacks, reducing supply and increasing token value creating a self-reinforcing cycle.

## 🔧 Implementation Notes

- ✅ All endpoints use HTTP 402 Payment Required standard
- ✅ Payment verification on Solana blockchain
- ✅ Cryptographic proof of data authenticity
- ✅ No rate limits - pay per request model
- ✅ Failed requests are not charged
- ✅ Sub-second response times globally (~175ms)

## 🌐 Network Information

- **Network:** Solana Mainnet
- **Payment Currency:** SOL (More coming soon)
- **Average Response Time:** ~175ms

## 📊 Stats

| Metric                | Value  |
| --------------------- | ------ |
| Registration Required | 0      |
| Response Time         | ~175ms |
| Cost Per Request      | $0.01  |
| Available Endpoints   | 15+    |

## 🔗 Links

- **Website:** [https://solana402.xyz](https://solana402.xyz)
- **GitHub:** [https://github.com/Solana-x402](https://github.com/Solana-x402)
- **Twitter:** [@solana402xyz](https://twitter.com/solana402xyz)

## 🤝 Use Cases

### For Developers

- Build data-driven dApps without API key management
- Pay only for actual usage, no monthly subscriptions
- Instant access without registration friction

### For Autonomous Agents

- Discover and consume APIs independently
- No human intervention required
- Programmatic payment and data retrieval

### For Trading Bots

- Execute trades through aggregated DEX routing
- Access real-time price feeds and market data
- Monitor wallet activities and token movements

## 📝 License

MIT License - see [LICENSE](LICENSE) for details.

## 🚦 Status

- ✅ **Live on Solana Mainnet**
- ✅ **15+ Endpoints Available**
- ✅ **$0.01 Per Request**
- ✅ **Zero Registration Required**

---

Built with ⚡ for the future of autonomous systems.

**Ready to build? Start accessing Solana blockchain data in seconds. No registration required. Just pay and go.**

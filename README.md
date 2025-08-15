# On-Chain Orderbook - Native Solana Implementation

[![Rust](https://img.shields.io/badge/rust-1.70+-orange.svg)](https://www.rust-lang.org)
[![Solana](https://img.shields.io/badge/solana-2.2+-blue.svg)](https://solana.com)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

A **production-ready, high-performance on-chain orderbook** built in native Rust for Solana. This implementation features a sophisticated **deferred settlement architecture**, **zero-copy data structures**, and **institutional-grade security** - designed to rival traditional centralized exchanges while maintaining full decentralization.

## 🎯 Overview

This orderbook implements the same **deferred settlement architecture** used by production DEXs like Serum and OpenBook, providing:

- 🏦 **Real Token Custody** - Users deposit actual SPL tokens during order placement
- ⚡ **Virtual Settlement** - Authority-controlled batch processing for gas efficiency  
- 💰 **User-Controlled Withdrawal** - Flexible token settlement timing
- 🛡️ **Production-Grade Security** - Comprehensive validation and access controls
- 🚀 **Zero-Copy Performance** - Direct memory access using `bytemuck` for maximum speed
- 📊 **High Capacity** - 1024 orders and 512 events per market with optimal memory layout

## 🏗️ Architecture: 3-Phase Deferred Settlement

The orderbook follows a sophisticated **3-phase model** that separates order matching from token settlement:

```mermaid
graph LR
    A[User Places Order] --> B[Real Token Transfer]
    B --> C[Order Matching]
    C --> D[Event Logging]
    D --> E[Authority Processes Events]
    E --> F[Virtual Balance Update]
    F --> G[User Settles Balance]
    G --> H[Real Token Withdrawal]
```

### 🔄 Phase 1: `place_order` (Token Custody)
- Users transfer **real SPL tokens** to market vaults
- Orders matched using **price-time priority** algorithm
- Fill events logged for later settlement
- Unmatched quantities added to orderbook

### ⚙️ Phase 2: `consume_events` (Virtual Settlement)
- **Authority-controlled** batch processing (up to 7 events)
- Updates both maker and taker balances virtually
- Transfers: `locked_balance` → `pending_balance`
- Authority pays gas costs, not individual users

### 💸 Phase 3: `settle_balance` (Token Withdrawal)
- **User-initiated** real token withdrawals
- Market authority PDA signs transfers from vaults
- Transfers: Market vaults → User token accounts
- Resets `pending_balance` to zero

## ⚡ Performance Features

### Zero-Copy Data Structures
```rust
#[repr(C, packed)]
#[derive(Debug, Clone, Copy, Zeroable, Pod)]
pub struct Order {
    pub owner: Pubkey,
    pub market: Pubkey,
    pub timestamp: i64,
    pub order_id: u64,
    pub price: u64,
    pub quantity: u64,
    pub filled_quantity: u64,
    pub side: Side,
}
```

- **Direct Memory Access** - No serialization overhead using `bytemuck`
- **Optimal Memory Layout** - `#[repr(C, packed)]` for maximum efficiency
- **Large Capacity** - Handle 1024 orders (105KB) and 512 events (49KB) per market
- **Batch Processing** - Multiple events processed in single transaction

### Memory Efficiency
| Structure | Size | Capacity | Purpose |
|-----------|------|----------|---------|
| `OrderBook` | ~105KB | 1024 orders | Bid/Ask order storage |
| `MarketEvents` | ~49KB | 512 events | Fill event logging |
| `MarketState` | 364 bytes | 1 per market | Market configuration |
| `UserBalance` | 112 bytes | 1 per user | Balance tracking |

## 🔒 Security Features

### Comprehensive Validation
- **Mint Verification** - Prevents wrong token deposits/withdrawals
- **Vault Validation** - Ensures correct market vault usage
- **PDA Verification** - Authority-based access control
- **Account Ownership** - Comprehensive signer validation

### Attack Prevention
```rust
// Example: Mint verification
if user_token_account.mint != market_state.base_mint {
    return Err(OrderbookError::InvalidMint.into());
}

// Example: Vault validation  
if vault_key != market_state.base_vault {
    return Err(OrderbookError::InvalidVault.into());
}
```

## 📁 Project Structure

```
onchain-orderbook-rust/
├── program/                          # Solana Program (Native Rust)
│   ├── src/
│   │   ├── lib.rs                   # Program entrypoint & instruction dispatch
│   │   ├── state.rs                 # Zero-copy state definitions
│   │   └── instructions/
│   │       ├── initialize_market.rs  # Market creation & setup
│   │       ├── create_user_account.rs# User balance account creation
│   │       ├── place_order.rs       # Order placement & matching engine
│   │       ├── cancel_order.rs      # Order cancellation logic
│   │       ├── consume_events.rs    # Event processing (authority only)
│   │       └── settle_balance.rs    # Token withdrawal logic
│   └── Cargo.toml                   # Native Rust dependencies
├── client/                          # TypeScript Test Suite
│   ├── src/
│   │   ├── orderbook.test.ts        # Comprehensive test suite (2400+ lines)
│   │   └── states.ts                # TypeScript schemas for Rust structs
│   └── package.json                 # Test dependencies (Bun/Node.js)
├── Cargo.toml                       # Workspace configuration
└── README.md                        # This file
```

## 🚀 Getting Started

### Prerequisites

- **Rust** 1.70+ with `cargo`
- **Solana CLI** 2.0+ 
- **Bun** or **Node.js** 18+ (for testing)
- **Git**

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/your-username/onchain-orderbook-rust.git
cd onchain-orderbook-rust
```

2. **Build the Solana program**
```bash
cd program
cargo build-sbf
```

3. **Install client dependencies**
```bash
cd ../client
bun install  # or npm install
```

### Development Setup

1. **Start local Solana validator**
```bash
solana-test-validator
```

2. **Deploy program to localnet**
```bash
solana program deploy target/deploy/program.so --url localhost
```

3. **Run comprehensive tests**
```bash
cd client
bun test  # or npm test
```

## 🧪 Testing

The project includes **comprehensive test coverage** with 10+ test suites:

### Test Categories
- ✅ **Market Initialization** - Setup and configuration
- ✅ **User Account Management** - Balance account creation
- ✅ **Token Deposits** - Base and quote token handling  
- ✅ **Order Placement** - Buy/sell order mechanics
- ✅ **Order Matching** - Price-time priority logic
- ✅ **Event Processing** - Authority-driven settlement
- ✅ **Balance Settlement** - User token withdrawals
- ✅ **Order Cancellation** - Order removal and balance unlocking
- ✅ **Multi-User Trading** - Complex trading scenarios
- ✅ **Error Handling** - Edge cases and failure modes

### Running Tests
```bash
# Run all tests
cd client && bun test

# Run specific test file  
bun test orderbook.test.ts

# Run with verbose output
bun test --verbose
```

## 🔧 Core Instructions

### Market Operations
| Instruction | Description | Authority Required |
|-------------|-------------|-------------------|
| `initialize_market` | Create new trading pair | Market Creator |
| `create_user_account` | Setup user balance tracking | User |

### Trading Operations  
| Instruction | Description | Authority Required |
|-------------|-------------|-------------------|
| `place_order` | Submit buy/sell orders | User |
| `cancel_order` | Remove active orders | Order Owner |
| `consume_events` | Process fill events | Event Authority |
| `settle_balance` | Withdraw settled tokens | User |

## 💡 Usage Examples

### Basic Trading Flow

```typescript
// 1. Initialize market
await initializeMarket({
  baseMint: solMint,
  quoteMint: usdcMint,
  minOrderSize: 1000000, // 0.001 SOL
  tickSize: 100000,      // 0.0001 SOL price increments
  feeRateBps: 30         // 0.3% fee
});

// 2. Create user balance account
await createUserAccount(userKeypair);

// 3. Place buy order
await placeOrder({
  side: Side.Buy,
  price: 20000000000,    // 20 USDC (in lamports)
  quantity: 5000000000   // 5 SOL (in lamports)
});

// 4. Authority processes events (off-chain crank)
await consumeEvents({ maxEvents: 7 });

// 5. User withdraws settled tokens
await settleBalance({
  settleBase: true,
  settleQuote: true
});
```

## 🎯 Advanced Features

### Deferred Settlement Benefits
- **Gas Efficiency** - Authority batches event processing
- **User Flexibility** - Withdraw tokens when convenient  
- **High Performance** - Handles multiple trades efficiently
- **Capital Efficiency** - Optimal for high-frequency trading

### Zero-Copy Advantages
- **No Serialization** - Direct memory access
- **Large Capacity** - 1024+ orders per side
- **Memory Efficient** - Packed data structures  
- **High Throughput** - Minimal CPU overhead


## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

### Development Process
1. Fork the repository
2. Create a feature branch
3. Add comprehensive tests
4. Ensure all tests pass
5. Submit a pull request

### Code Standards
- Follow Rust best practices
- Add comprehensive documentation
- Include test coverage
- Use conventional commit messages

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

- **Issues**: [GitHub Issues](https://github.com/your-username/onchain-orderbook-rust/issues)
- **Discussions**: [GitHub Discussions](https://github.com/your-username/onchain-orderbook-rust/discussions)
- **Discord**: [Community Discord](https://discord.gg/your-server)

## 🏆 Acknowledgments

- **Serum/OpenBook** - Architecture inspiration
- **Solana Labs** - Blockchain infrastructure  
- **Rust Community** - Language and ecosystem
- **Contributors** - All project contributors

---

**Built with ❤️ for the Solana ecosystem**

> This orderbook demonstrates production-grade Solana development with native Rust, zero-copy optimization, and sophisticated financial logic. Ready for real-world trading!
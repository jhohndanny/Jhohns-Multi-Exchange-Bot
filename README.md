# Jhohn's Multi-Exchange Bot

A powerful, multi-exchange crypto trading bot that supports both **CEX (Centralized Exchanges)** and **DEX (Decentralized Exchanges)** with advanced trading strategies.

## 🚀 Features

- ✅ **Multi-Exchange Support**
  - Centralized: Coinbase
  - Decentralized: Uniswap, PancakeSwap, Curve, and more
  
- ✅ **Advanced Trading Strategies**
  - Grid Trading: Automated orders at multiple price levels
  - Technical Analysis: RSI, MACD, Moving Averages, Bollinger Bands
  - DCA (Dollar Cost Averaging): Periodic automatic purchases
  
- ✅ **Risk Management**
  - Stop-Loss Protection
  - Take-Profit Targets
  - Position Size Limits
  - Daily Loss Limits

- ✅ **Real-time Monitoring**
  - Price tracking across exchanges
  - Order status updates
  - Portfolio tracking
  - Performance analytics

- ✅ **Database Integration**
  - Trade history logging
  - Technical indicators storage
  - Grid order management
  - DCA purchase tracking

## 📋 Prerequisites

- Node.js 16+ and npm
- Coinbase API credentials
- Infura or Alchemy API key (for DEX operations)
- Ethereum wallet address (for DEX trades)

## 🛠️ Installation

```bash
# Clone the repository
git clone https://github.com/jhohndanny/Jhohns-Multi-Exchange-Bot.git
cd Jhohns-Multi-Exchange-Bot

# Install dependencies
npm install

# Copy environment file
cp .env.example .env

# Edit .env with your credentials
nano .env

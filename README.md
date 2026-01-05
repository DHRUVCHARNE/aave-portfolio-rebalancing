# Aave Portfolio Rebalancing Bot

A Python-based portfolio rebalancing system built on **Aave V3**, designed to automatically maintain a target asset allocation by depositing, withdrawing, and reallocating assets using Aave’s lending pool.

This project demonstrates how DeFi portfolios can be programmatically managed using on-chain interactions, forked mainnet testing, and precise balance tracking.

---

## 🚀 Features

- 📊 **Portfolio Allocation Tracking**
  - Monitors supplied assets (aTokens) on Aave
  - Normalizes balances across assets (e.g., USDC, WETH)

- ⚖️ **Automated Rebalancing Logic**
  - Detects deviation from target allocation
  - Withdraws excess assets
  - Re-supplies underweighted assets

- 🔗 **Aave V3 Integration**
  - Uses Aave Pool contract
  - Supports supply & withdraw operations
  - Handles ERC20 approvals safely

- 🧪 **Mainnet Fork Testing**
  - Runs against a forked Ethereum mainnet
  - No real funds required

---

## 🧠 How It Works

1. **Fetch Balances**
   - Reads wallet balances
   - Reads aToken balances from Aave

2. **Normalize Values**
   - Converts balances into comparable units
   - Accounts for token decimals

3. **Compare With Target Allocation**
   - Example:  
     ```python
     TARGET = {
       "USDC": 0.5,
       "WETH": 0.5
     }
     ```

4. **Rebalance**
   - Withdraws excess allocation
   - Deposits into under-allocated assets

---

## 🛠 Tech Stack

- **Python**
- **Boa / Moccasin**
- **Aave V3 Core Contracts**
- **ERC20 ABI**
- **Ethereum Mainnet Fork**

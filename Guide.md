# Quick Start: ArcheanVision API for Developers

This guide provides a concise overview of **ArcheanVision API** usage. Perfect for developers who want to integrate live and historical crypto market data, as well as trading signals powered by AI.

---

## 1. Overview

- **ArcheanVision** is a platform offering **crypto trading signals** and **market data**.  
- **Key Benefit**: Integrate precise **buy/sell signals**, historical data, and **real-time (SSE) streams**.

---

## 2. Requirements

1. **Sign up** on [ArcheanVision](https://www.archeanvision.com/).  
2. **Generate** an API key (Bearer Token) in your [profile](https://www.archeanvision.com/profil).  
3. **Install** our Python wrapper:
   ```bash
   pip install archeanvision-api

Python version: 3.6 or above recommended.

3. Usage
A. Initialization

`from archeanvision import ArcheanVisionAPI`

`API_KEY = "YOUR_BEARER_TOKEN"`
`api = ArcheanVisionAPI(api_key=API_KEY)`

B. Fetch Active Markets

`active_markets = api.get_active_markets()`
`print("Active:", active_markets)`

C. Get Market Info (e.g., BTC)

`btc_info = api.get_market_info("BTC")`
`print("BTC Info:", btc_info)`

D. Historical Signals and Real-Time

# All historical signals
`signals = api.get_all_signals()`

`# Live signals (SSE)`
`def listen_signals():`
    `for event in api.get_realtime_signals():`
        `print("New signal:", event)`

E. Market Data

# Fetch last 1,440 data points for BTC
`btc_data = api.get_market_data("BTC")`

`# Live market data (SSE)`
`def listen_data():`
    `for data_event in api.get_realtime_data():`
        `print("Real-time data:", data_event)`

4. Key Use Cases

    Automated Trading Bot: React to SSE signals instantly.
    Custom Dashboard: Visualize real-time markets and signals.
    Quant Analysis: Combine AI signals with your own ML/analytics pipelines.

5. Resources

    Official Docs
    GitHub: archeanvision-api
    Support

Enjoy building with ArcheanVision!

``` javascript
{
  entities: {
    users: {
      1559: {
        id: 1559,
        email: "kilativ@eth.org",
        buying_power: 1559000000,
        user_holdings: ["ETH", "UNI", "YFI"],
      }
    },
    coins: {
      1: {
        id: 1,
        name: "Ethereum",
        symbol: "ETH",
        current_price: 2029.32,
        market_cap: 23389223799,
        percent_change: 11.37,
      },
      2: {
        id: 2,
        name: "Uniswap",
        symbol: "UNI",
        current_price: 38.72,
        market_cap: 550223487,
        percent_change: 2.02,
      },
      3: {
        id: 3,
        name: "YearnFinance",
        symbol: "YFI",
        current_price: 39234,
        market_cap: 1987345988,
        percent_change: 3.12,
      },
      4: {
        id: 4,
        name: "Alchemix",
        symbol: "ALCX",
        current_price: 2978.34,
        market_cap: 987345928,
        percent_change: -4.03,
      },
      5: {
        id: 5,
        name: "Hegic",
        symbol: "HEGIC",
        current_price: 0.87,
        market_cap: 21023948756,
        percent_change: 12.42,
      },
      6: {
        id: 6,
        name: "SushiSwap",
        symbol: "SUSHI",
        current_price: 17.67,
        market_cap: 2234456234,
        percent_change: 1.22,
      }
    },
    holdings: {
      1: {
        id: 1,
        user_id: 1559,
        coin_id: 1,
        stack_size: 29872,
        value: 60619847
      },
      2: {
        id: 2,
        user_id: 1559,
        coin_id: 5,
        stack_size: 30234,
        value: 24791.88
      },
      3: {
        id: 1,
        user_id: 1559,
        coin_id: 3,
        stack_size: 102,
        value: 4001868
      }
    },
    watched_coins: {
      1: {
        id: 1,
        user_id: 1559,
        coin_id: 4,
      }
    },
  },
  ui: {
    darkmode: true/false
  },
  errors: {
    signin: ["Incorrect username/password combination"],
    tradeForm: ["Insufficient holdings to complete this trade"]
  },
  sesssion: { currentUserId: 1559 }
}

```
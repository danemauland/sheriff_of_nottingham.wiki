```
{
  entities: {
    displayed_assets: {
      1: {
        id: 1,
        ticker: "GOOG",
        current_price: 11258,
        num_shares: 100,
        graph_url: example.com,
        percent_day_change: 11.97,
        about: null,
      },
      2: {
        id: 2,
        ticker: "LNG",
        current_price: 110258,
        num_shares: null,
        graph_url: example.com,
        percent_day_change: -1.40,
        about: null,
      },
      3: {
        id: 3,
        ticker: "FB",
        current_price: 1258,
        num_shares: -105,
        graph_url: example.com,
        percent_day_change: 3.80,
        about: null,
      },
      4: {
        id: 4,
        ticker: "AAPL",
        current_price: 125658,
        num_shares: null,
        graph_url: example.com,
        percent_day_change: 0.80,
        about: "Apple is a technology company.",
      },
    },
    dashboard: {
      cash_bal: 25000,
      asset_position: [1, 3],
      asset_watchlist: [2]
      }
    },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username or password"],
    tradeForm: ["Trade quantity cannot be 0"],
  },
  session: { 
    currentUserId: 20
    currentUsername: jordanBelfort }
}
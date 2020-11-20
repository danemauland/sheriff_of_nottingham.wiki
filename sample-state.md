```
{
  entities: {
    displayed_assets: {
      GOOG: {
        ticker: "GOOG",
        current_price: 11258,
        num_shares: 100,
        graph_url: "example.com",
        basis_point_day_change: 11.97,
        about: null,
      },
      LNG: {
        ticker: "LNG",
        current_price: 110258,
        num_shares: null,
        graph_url: "example.com",
        basis_point_day_change: -1.40,
        about: null,
      },
      FB: {
        ticker: "FB",
        current_price: 1258,
        num_shares: -105,
        graph_url: "example.com",
        basis_point_day_change: 3.80,
        about: null,
      },
      AAPL: {
        ticker: "AAPL",
        current_price: 125658,
        num_shares: null,
        graph_url: "example.com",
        basis_point_day_change: 80,
        about: "Apple is a technology company.",
      },
    },
    trades: {
      3: { 
        id: 3,
        num_shares: 100,
        trade_price: 5000,
        ticker: "GOOG",
        created_at: 2020-11-20T17:54:20,
      }
    },
    cash_transactions: {
      2: {
        amount: 5000000,
        created_at: 2020-11-20T15:54:20,
      } 
    },
  },
  ui: {
    loading: true/false,
    modal: true/false,
  },
  errors: {
    session: ["Incorrect username or password"],
    tradeForm: ["Trade quantity cannot be 0"],
  },
  session: {
    username: "jordanBelfort",
    cash_bal: 25000,
    asset_position: ["GOOG", "FB"],
    asset_watchlist: ["LNG"],
  }
}
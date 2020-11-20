```
{
  entities: {
    displayedAssets: {
      GOOG: {
        ticker: "GOOG",
        currentPrice: 11258,
        numShares: 100,
        graph_url: "example.com",
        basisPointDayChange: 11.97,
        about: null,
      },
      LNG: {
        ticker: "LNG",
        currentPrice: 110258,
        numShares: null,
        graphURL: "example.com",
        basisPointDayChange: -1.40,
        about: null,
      },
      FB: {
        ticker: "FB",
        currentPrice: 1258,
        numShares: -105,
        graphURL: "example.com",
        basisPointDayChange: 3.80,
        about: null,
      },
      AAPL: {
        ticker: "AAPL",
        currentPrice: 125658,
        numShares: null,
        graphURL: "example.com",
        basisPointDayChange: 80,
        about: "Apple is a technology company.",
      },
    },
    trades: [
      { 
        id: 3,
        numShares: 100,
        tradePrice: 5000,
        ticker: "GOOG",
        createdAt: 2020-11-20T17:54:20,
      },
    ],
    cashTransactions: [
      {
        id: 2,
        amount: 5000000,
        createdAt: 2020-11-20T15:54:20,
      },
    ],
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
  }
}
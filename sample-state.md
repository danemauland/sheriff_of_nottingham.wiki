```
{
  entities: {
    displayedAssets: {
      GOOG: {
        ticker: "GOOG",
        currentPrice: 11258,
        numShares: 100,
        graphURL: "example.com",
        basisPointDayChange: 1197,
        about: undefined,
        candles: {
          oneDayCandle: {
            prices: [array containing current day prices],
            times:  [array containing the corresponding prices' time],
          },
          oneWeekCandle: {
            prices: [array containing prices from the last week],
            times:  [array containing the corresponding prices' time],
          },
          oneYearCandle: {
            prices: [array containing prices from the last year],
            times:  [array containing the corresponding prices' time],
          },
        },
        ownershipHistory: {
          times: [array of times when the number of shares owned changes],
          numShares: [array of the new number of shares owned with the index matching that of the time of the change],
        },  
      },
      LNG: {
        ticker: "LNG",
        currentPrice: 110258,
        numShares: undefined,
        graphURL: "example.com",
        oneDayCandle: [array containing current day prices],
        basisPointDayChange: -140,
        about: undefined,
        candles: {
          oneDayCandle: {
            prices: [array containing current day prices],
            times:  [array containing the corresponding prices' time],
          },
        },
        ownershipHistory: undefined,  
      },
      FB: {
        ticker: "FB",
        currentPrice: 1258,
        numShares: -105,
        graphURL: "example.com",
        oneDayCandle: [array containing current day prices],
        basisPointDayChange: 380,
        about: undefined,
        candles: {
          oneDayCandle: {
            prices: [array containing current day prices],
            times:  [array containing the corresponding prices' time],
          },
          oneWeekCandle: {
            prices: [array containing prices from the last week],
            times:  [array containing the corresponding prices' time],
          },
          oneYearCandle: {
            prices: [array containing prices from the last year],
            times:  [array containing the corresponding prices' time],
          },
        },
        ownershipHistory: {
          times: [array of times when the number of shares owned changes],
          numShares: [array of the new number of shares owned with the index matching that of the time of the change],
        },
      },
      AAPL: {
        ticker: "AAPL",
        currentPrice: 125658,
        numShares: undefined,
        graphURL: "example.com",
        basisPointDayChange: 80,
        about: "Apple is a technology company.",
        candles: {
          oneDayCandle: {
            prices: [array containing current day prices],
            times:  [array containing the corresponding prices' time],
          },
          oneWeekCandle: {
            prices: [array containing prices from the last week],
            times:  [array containing the corresponding prices' time],
          },
          oneYearCandle: {
            prices: [array containing prices from the last year],
            times:  [array containing the corresponding prices' time],
          },
        },
        ownershipHistory: {
          times: [array of times when the number of shares owned changes],
          numShares: [array of the new number of shares owned with the index matching that of the time of the change],
        },  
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
    summary: {
      cashHistory: {
        times: [array of times when the cash balance changed, either from cash transactions or trades],
        balances: [array of the new cash balances with the index matching that of the time of the change], 
      },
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
  }
}
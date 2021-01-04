```
{
  entities: {
    assetInformation {
      tickers: {"GOOG", "FB", "AAPL"}, //set
      ownershipHistories: {
        times: {
          GOOG: [array of times when the number of shares owned changes],
          FB: [array of times when the number of shares owned changes],
          AAPL: [array of times when the number of shares owned changes],
        },
        numShares: {
          GOOG: [array of the new number of shares owned with the index matching that of the time of the change],
          FB: [array of the new number of shares owned with the index matching that of the time of the change],
          AAPL: [array of the new number of shares owned with the index matching that of the time of the change],
        },
      },
      candlePrices: {
        oneDay: {
          GOOG: [array containing current day prices],
        },
        oneWeek: {
          GOOG: [array containing prices from the last seven days],
        },
        oneYear: {
          GOOG: [array containing prices from the last year],
        },
      },
      candleTimes: {
        oneDay: {
          GOOG: [an array containing the unix timevalues corresponding to the oneDay prices and valuations],
        },
        oneWeek: {
          GOOG: [an array containing the unix timevalues corresponding to the oneWeek prices and valuations],
        },
        oneYear: {
          GOOG: [an array containing the unix timevalues corresponding to the oneYear prices and valuations],
        },
      },
      valuations: {
        oneDay: {
          GOOG: [array containing current day valuations, calculated from the prices and numShares],
        },
        oneWeek: {
          GOOG: [array containing the last week's valuations, calculated from the prices and numShares],
        },
        oneYear: {
          GOOG: [array containing the last year's valuations, calculated from the prices and numShares],
        },
      },
      historicPrices: {
        oneDayHigh: {
          GOOG: 10285,
        },
        oneDayLow: {
          GOOG: 10115,
        },
        oneDayOpen: {
          GOOG: 10125,
        },
        oneYearHigh: {
          GOOG: 10813,
        },
        oneYearLow: {
          GOOG: 75146,
        },
      },
    },
    portfolioHistory: {
      cashHistory: {
        times: [array of times (milliseconds since epoch) when the cash balance changed],
        balances: [array of cash corresponding to the times when the cash balance changed],
      },
      cashTransactions: [{id: 1, amount: 10000, createdAt: 1604188800000}...],
      trades: [
        { 
          id: 3,
          numShares: 100,
          tradePrice: 5000,
          ticker: "GOOG",
          timestamp: 21606005112067.761,
        },
      ],
    },
    displayedAssets: {
      GOOG: {
        ticker: "GOOG",
        currentPrice: 11258,
        companyOverview: {
          Name: "Alphabet Inc",
          Description: "Description: "Alphabet Inc. provides online advertising services in the United States, Europe..."
        },
        tickerData: {similar to companyOverview but with slightly different info from another API Provider},
        times: {
          oneDay: [an array containing the unix timevalues corresponding to the oneDay prices and values],
          oneWeek: [an array containing the unix timevalues corresponding to the oneWeek prices and values],
          oneYear: [an array containing the unix timevalues corresponding to the oneYear prices and values],
        },
        prices: {
          oneDay: [array containing current day prices],
          oneWeek: [array containing prices from the last seven days],
          oneYear: [array containing prices from the last year],
        },
        valueHistory {
          oneDay: [array containing current day values, calculated from the prices and numShares],
          oneWeek: [array containing the previous week's values, calculated from the prices and numShares],
          oneYear: [array containing current day values, calculated from the prices and numShares],
        },
        ownershipHistory: {
          times: [array of times when the number of shares owned changes],
          numShares: [array of the new number of shares owned with the index matching that of the time of the change],
        },
      },
      LNG: {
        ticker: "LNG",
        currentPrice: 110258,
        companyOverview: {},
        tickerData: {similar to companyOverview but with slightly different info from another API Provider},
        times: {
          oneDay: [an array containing the unix timevalues corresponding to the oneDay prices and values],
          oneWeek: undefined,
          oneYear: undefined,
        },
        prices: {
          oneDay: [array containing current day prices],
          oneWeek: undefined,
          oneYear: undefined,
        },
        valueHistory: undefined,
        ownershipHistory: undefined,  
      },
      FB: {
        ticker: "FB",
        currentPrice: 1258,
        companyOverview: {},
        tickerData: {similar to companyOverview but with slightly different info from another API Provider},
        times: {
          oneDay: [an array containing the unix timevalues corresponding to the oneDay prices and values],
          oneWeek: [an array containing the unix timevalues corresponding to the oneWeek prices and values],
          oneYear: [an array containing the unix timevalues corresponding to the oneYear prices and values],
        },
        prices: {
          oneDay: [array containing current day prices],
          oneWeek: [array containing prices from the last seven days],
          oneYear: [array containing prices from the last year],
        },
        valueHistory {
          oneDay: [array containing current day values, calculated from the prices and numShares],
          oneWeek: [array containing the previous week's values, calculated from the prices and numShares],
          oneYear: [array containing current day values, calculated from the prices and numShares],
        },
        ownershipHistory: {
          times: [array of times when the number of shares owned changes],
          numShares: [array of the new number of shares owned with the index matching that of the time of the change],
        },
      },
      AAPL: {
        ticker: "AAPL",
        currentPrice: 125658,
        companyOverview: {},
        tickerData: {similar to companyOverview but with slightly different info from another API Provider},
        times: {
          oneDay: undefined,
          oneWeek: [an array containing the unix timevalues corresponding to the oneWeek prices and values],
          oneYear: undefined,
        },
        prices: {
          oneDay: [array containing current day prices],
          oneWeek: [array containing prices from the last seven days],
          oneYear: undefined,
        },
        valueHistory {
          oneDay: undefined,
          oneWeek: [array containing the previous week's values, calculated from the prices and numShares],
          oneYear: undefined,
        },
        ownershipHistory: {
          times: [array of times when the number of shares owned changes],
          numShares: [array of the new number of shares owned with the index matching that of the time of the change],
        },
      },
    },
    summary: {
      cashHistory: {
        times: [array of times when the cash balance changed, either from cash transactions or trades],
        balances: [array of the new cash balances with the index matching that of the time of the change], 
      },
      valueHistory: {
        times {
          oneDay: [an array containing the unix timevalues corresponding to the oneDay values],
          oneWeek: [an array containing the unix timevalues corresponding to the oneWeek values],
          oneYear: [an array containing the unix timevalues corresponding to the oneYear values],
        },
        values {
          oneDay: [array containing total current day values, calculated as the sum of each position's values],
          oneWeek: [array containing the previous week's values, calculated as the sum of each position's values],
          oneYear: [array containing current day values, calculated as the sum of each position's values],
        },
      },
    },
  },
  ui: {
    loading: true/false,
    apiDebounceStartTime: null/datetime object,
    valueIncreased: true/false,
    modal: true/false,
    selectedChart: "1D",
    updatesNeeded: {
      cashHistory: true/false,
      valueHistory: true/false,
      chart: true/false,
    },
  },
  errors: {
    session: ["Incorrect username or password"],
    tradeForm: ["Trade quantity cannot be 0"],
    cashTransaction: ["Amount must be a number"]
  },
  session: {
    username: "jordanBelfort",
  }
}
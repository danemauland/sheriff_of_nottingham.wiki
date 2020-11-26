```
{
  entities: {
    displayedAssets: {
      GOOG: {
        ticker: "GOOG",
        currentPrice: 11258,
        graphURL: "example.com",
        basisPointDayChange: 1197,
        about: undefined,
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
        MATERIAL_CHANGE: {Boolean indicating if the previous state change changed anything that would necessitate an update of the summary information},
      },
      LNG: {
        ticker: "LNG",
        currentPrice: 110258,
        graphURL: "example.com",
        basisPointDayChange: -140,
        about: undefined,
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
        MATERIAL_CHANGE: {Boolean indicating if the previous state change changed anything that would necessitate an update of the summary information},
      },
      FB: {
        ticker: "FB",
        currentPrice: 1258,
        graphURL: "example.com",
        basisPointDayChange: 380,
        about: undefined,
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
        MATERIAL_CHANGE: {Boolean indicating if the previous state change changed anything that would necessitate an update of the summary information},
      },
      AAPL: {
        ticker: "AAPL",
        currentPrice: 125658,
        graphURL: "example.com",
        basisPointDayChange: 80,
        about: "Apple is a technology company.",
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
        MATERIAL_CHANGE: {Boolean indicating if the previous state change changed anything that would necessitate an update of the summary information},
      },
    },
    trades: [
      { 
        id: 3,
        numShares: 100,
        tradePrice: 5000,
        ticker: "GOOG",
        timestamp: 21606005112067.761,
      },
    ],
    cashTransactions: [
      {
        id: 2,
        amount: 5000000,
        timestamp: 1606005112070.509,
      },
    ],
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
    valueIncreased: true/false,
    modal: true/false,
    selectedChart: "1D",
    updatesNeeded: {
      cashHistory: true/false,
      valueHistory: true/false,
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
     {
       entities: {
        users: {
         1: {
          id: 1,
          username: "kaiba",
          first_name: "Kai",
          last_name: "Ho",
          email: "ggez@gmail.com",
          watched_company_ids: [22, 99, 109],
          portfolio_value: 2223.94, 
      },
         2: {
          id: 2,
          username: "burnedlight",
          first_name: "steve",
          last_name: "boi",
          email: "burnedlight45@gmail.com",
          watched_company_ids: [6, 99, 109, 800],
          portfolio_value: 9999.13, 
      },
         3: {
          id: 3,
          username: "setakoon,
          first_name: "tai",
          last_name: "tia",
          email: "furguy3@yahoo.com",
          watched_company_ids: [1, 2, 3, 5],
          portfolio_value: 13.37, 
      },
    },
    companies: {
      "TWILO": {
        id: 22,
        ticker: "TWILO",
      },
      "SEEL": {
        id: 23,
        ticker: "SEEL",
      },
    },

    transactions: {
      2: {
        id: 2,
        user_id: 1,
        companyId: 22,
        date: "02-4-20",
        purchase_price: 131.15,
        buy: true,
      },
      89: {
        id: 16,
        user_id: 22,
        companyId: 7,
        date: "06-8-19",
        purchase_price: 1000.35,
        buy: false,
      },
      64: {
        id: 9,
        user_id: 7,
        companyId: 343,
        date: "08-22-19",
        purchase_price: 19.24,
        buy: true,
      },
    },
  },

  ui: {
    loading: true/false
  },
  errors: {
    login: [
      "Incorrect username/password combination"
    ],
    transactionForm: [
      "Insufficient amount of money"
    ],
  },
  session: { currentUserId: 22
  }
}
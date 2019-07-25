# Sample State

```
store.getState() = {
    entities: {
        users: {
            1: {
                id: 1,
                email: 'bob@gmail.com',
                portfolio: [ 1 ],
                watchlist: [ 1, 2 ], // correspond to indicies of cryptocurrencies
                transactions: [ 1 ],
                balance: 1000
            },
            5: {
                id: 5,
                email: 'max@gmail.com',
                portfolio: [ ],
                watchlist: [ 1, 2 ], 
                balance: 0
            }
        },
        cryptocurrencies: {
            1: {
                id: 1,
                symbol: 'BTC',
                name: 'BITCOIN',
                market_cap: 179920162901,
                price: 9812,
                circulating_supply: 17836800 
            },
            2: {
                id: 2,
                symbol: 'XRP',
                name: 'XRAPID',
                market_cap: 13655743268,
                price: 0.312,
                circulating_supply: 99999999999
            }
        }, 
        watchlist: {
            1: {
                id: 1,
                crypto_id: 1
            }, 
            2: {
                id: 2,
                crypto_id: 2
            }
        },
        transactions: {
            1: {
                id: 1,
                user_id: 5,
                symbol: 'BTC',
                purchase_date: 07/24/2019,
                purchase_quantity: 1,
                purchase_price: 9812
            },
            2: {
                id: 2,
                user_id: 5,
                symbol: 'XRP',
                purchase_date: 06/30/2019,
                purchase_quantity: 1,
                purchase_price: .296
            }
        }
    }, 
    errors: {
        login: ["Incorrect username and/or password"]
    },
    session: { currentUserId: 42 }
};
```
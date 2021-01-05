## Users
* POST /users - creates a new user
* POST /user/demo - demo user login route

## Transaction
* POST /transactions/:user_id - creates a new transaction
* GET /transactions/:user_id - returns all transactions for a given user
* PUT /transactions/:commodity_symbol - updates a transaction from purchased to sold ​

## Watchlist
* POST /watchlists/:user_id - adds a commodities to user's watchlist
* GET /watchlists/:user_id - returns all the commodities on a users's watchlist
* DELETE /watchlists/:stock_id - deletes a commodity from a user's watchlist

## Commodities
* GET /commodities/newslist - populates the financial news list
* GET /commodities/chartinfo/:commodity_symbol - returns 30 last days of historical commodity prices
* GET /commodities/commodityinfo/:commodity_symbol - returns most recent commodity price
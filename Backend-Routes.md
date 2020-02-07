HTML
  * `GET` / StaticPagesController#root
***
API Endpoints
***
Users
  * `POST create` /api/users - sign up

Session
  * `POST-create` /api/session - log in
  * `DELETE-destroy` /api/session - log out

Stocks
  * `GET-index` /api/stocks/ - shows all stocks

Transactions
  * `POST-create` /api/transactions/ - creates a new transaction, either buy or sell

WatchLists
  * `GET-index` /api/watchlists
  * `POST-create` /api/watchlist_stocks/ - user starts watching a stock
  * `DELETE-destroy` _/api/watched_stocks/:stock_watch_id -user stops watching a stock
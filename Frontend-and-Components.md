`Components`
 * Root
 * App
 * NavBar
 * SearchBar
 * Route-rendered components
 * Footer

`Home Page` (if not logged in)

`Profile` (logged in)
  * Equity
  * Graph(1D-ALL)

`WatchList`
  * WatchListItem(s)

`News`
 * Articles (with images/logo/thumbnail with link)

**ROUTES**

 `/`
   * Splash

 `/login`
   * SessionForm

 `/signup`
   * SessionForm

 `/profile`
   * watchlist
   * transactions
   * searchBar

 `/stocks`
   * /stocks/:stockId (profile page of stocks)
   * graphs (performance 1d-All)
   * transaction(position)
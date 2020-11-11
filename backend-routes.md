# Backend Routes
## HTML
* GET / StaticPagesController#root
## API Endpoints
### users
* POST /api/users - sign up
### session
* POST /api/session - log in
* DELETE /api/session - log out
### trades
* GET /api/trades - returns all past trades for the logged in user
* GET /api/trades/:id - returns the trade
* POST /api/trades - submits a trade
### watchlist
* GET /api/watchlist - returns all positions on the current user's watchlist
* POST /api/watchlist - adds a position to the watchlist
* DELETE /api/watchlist - removes a position from the watchlist
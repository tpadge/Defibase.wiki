# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
*  `POST /api/users` - sign up
*  `PATCH /api/users/:id` - update buying power upon trading

### `session`
*  `POST /api/session` - log in
*  `DELETE /api/session` - log out

###  `coins`
*  `GET /api/coins/search/:searchbar` - displays coins in response to user search input
*  `GET /api/assets/search/:symbol` - displays coins in response to user serach input via symbol

### `holdings`
*  `POST /api/holdings` - view current holdings
*  `PATCH /api/holdings/:id` - trade coins based on ownership or buying power

### `watched_coins`
*  `POST /api/watched_coins/:id` - add a coin to the current user's watchlist
*  `DELETE /api/watched_coins/:id` - remove a coin from the current user's watchlist





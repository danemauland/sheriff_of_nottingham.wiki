# Postgres Database Schema

## users
| column name     | data type | details               |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique                  |
| cash_bal | integer    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* index on username, unique: true
* index on session_token, unique: true
* cash balance is stored as cents
## trades
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| trader_id   | integer   | not null, foreign_key          |
| direction   | string    | not null, only "buy" or "sell" |
| num_shares  | integer   | not null                       |
| position_open_price | integer     | not null                       |
| ticker      | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* position_open_price is stored as hundredths of a cent
## watchlist
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| owner_id    | integer   | not null, foreign_key |
| ticker      | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
* index on [:owner_id, :user_id], unique: true
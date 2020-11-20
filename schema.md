# Postgres Database Schema

## users
| column name     | data type | details               |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* index on username, unique: true
* index on session_token, unique: true
## trades
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| trader_id   | integer   | not null, foreign_key          |
| num_shares  | integer   | not null                       |
| trade_price | integer     | not null                       |
| ticker      | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* index on trader_id
* trade_price is stored as hundredths of a cent
* negative num_shares represents a trade where shares were sold
## watchlist
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| owner_id    | integer   | not null, foreign_key |
| ticker      | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
* index on [:owner_id, :ticker], unique: true
## cash_transactions
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id    | integer   | not null, foreign_key |
| amount      | integer    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
* index on :user_id
* amount is stored as cents
* this table stores only cash deposits and withdrawals, NOT cash used for a trade
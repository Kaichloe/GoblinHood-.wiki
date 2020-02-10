#  Database Schema

##  _**Users**_

| **Column Name** | **Data Type** | **Details**           |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| first_name      | string    | not null, indexed, unique |
| last_name       | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| session_token   | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| buying_power    | float     | not null                  |
| portfolio_value | float     | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

1. index on first and last name, unique: true
2. index on email, unique: true
3. index on session_token, unique: true
4. users has many transactions
5. users has many companies through watchlists

***

## _**Companies**_

| **Column Name** | **Data Type** | **Details**        |
|---------------|-----------|---------------------------|
| id            | integer   | not null, indexed, primary key     |
| company_name  | string    | not null, indexed, unique |
| ticker_symbol | string    | not null, indexed, unique |
| created_at      | datetime  | not null                |
| updated_at      | datetime  | not null                |

1. index on id, unique: true
2. index on company_name, unique: true 
3. index on ticker_symbol, unique: true
4. company are on many watchlist and have many watchers through watchlist
5. company has many share holders through transactions

***

## _**WatchList**_

| **Column Name**   | **Data Type** | **Details**           |
|-------------------|-----------|---------------------------|
| id                | integer   | not null, indexed, primary key|
| user_id           | integer    | not null, indexed, unique |
| company_id      | integer    | not null, indexed, unique |
| created_at      | datetime  | not null                |
| updated_at      | datetime  | not null                |

1. index on id, unique: true
2. index on user_id, unique: true (points to the user whose watchlist is it)
3. index on company_id, unique: true (points to the user whose watchlist is it)
4. watchlist will be a joins tables of users and companies 

***

## _**Transactions**_
| **Column Name** | **Data Type** | **Details**           |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| user_id         | integer   | not null, indexed, foreign key|
| company_id      | integer| not null, indexed, foreign key|
| purchase_price  | float     | not null                  |
| quantity        | integer   | not null                  |
| averagePerShare | integer   | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

1. transaction belongs to a user
2. transaction belongs to a company 


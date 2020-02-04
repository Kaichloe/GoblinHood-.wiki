#  Database Schema

##  _**Users**_

| **Column Name** | **Data Type** | **Details**        |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| session_token   | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

1. index on username, unique: true
2. index on email, unique: true
3. index on session_token, unique: true

***

## _**Stocks**_

| **Column Name** | **Data Type** | **Details**        |
|---------------|-----------|---------------------------|
| id            | integer   | not null, indexed, primary key     |
| company_name  | string    | not null, indexed, unique |
| ticker_symbol | string    | not null, indexed, unique |
| user_id       | integer   | optional, foreign key     |
| watch_list_id | integer   | optional, foreign key     |
| about         | string    | not null                  |

1. index on id, unique: true
2. index on company_name, unique: true 
3. index on ticker_symbol, unique: true
4. optional user_id
5. optional watch_list_id

***

## _**WatchList**_

| **Column Name**   | **Data Type** | **Details**           |
|-------------------|-----------|---------------------------|
| id                | integer   | not null, indexed, primary key|
| watched_companies | array     | optional, foreign keys    |
| user_id           | string    | not null, indexed, unique |

1. index on id, unique: true
2. option watched_companies (array of companies watched) 
3. index on user_id, unqiue: true (points to the user whose watchlist is it)

***


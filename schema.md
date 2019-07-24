# Database Schema
**Users Table**

| column name     | data type | details                      |
|-----------------|-----------|------------------------------|
| id              | integer   | null: false, primary key     |
| firstname       | string    | null: false, indexed         |
| lastname        | string    | null: false, indexed         |
| email           | string    | null: false, indexed, unique |
| state           | string    | null: false                  |
| password_digest | string    | null: false, indexed, unique |
| session_token   | string    | null: false, indexed, unique |
| created_at      | datetime  | null: false                  |
| updated_at      | datetime  | null: false                  |

***

**Cryptocurrencies Table**

| column name        | data type | details                  |
|--------------------|-----------|--------------------------|
| id                 | integer   | null: false, primary key |
| symbol             | string    | null: false, indexed     |
| name               | string    | null: false, indexed     |
| market_cap         | float     | null: false, indexed     |
| circulating_supply | float     | null: false              |
| description        | string    | null: false, unique      |
| created_at         | datetime  | null: false              |
| updated_at         | datetime  | null: false              |

Prices and possibly other descriptive data will not be stored in the database- will make api request 

***

**Transactions Table**

| column name       | data type | details                  |
|-------------------|-----------|--------------------------|
| id                | integer   | null: false, primary key |
| user_id           | integer   | null: false, foreign key |
| cryptocurrency_id | integer   | null: false, foreign key |
| date              | date      | null: false              |
| purchase_price    | float     | null: false              |
| purchase_quantity | float     | null: false              |
| created_at        | datetime  | null: false              |
| updated_at        | datetime  | null: false              |

***

**Wathlist Table**

| column name       | data type | details                  |
|-------------------|-----------|--------------------------|
| id                | integer   | null: false, primary key |
| user_id           | integer   | null: false, foreign key |
| cryptocurrency_id | integer   | null: false, foreign key |
| created_at        | datetime  | null: false              |
| updated_at        | datetime  | null: false              |


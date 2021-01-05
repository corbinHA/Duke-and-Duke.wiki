## Users
|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`full_name`|string(50)|not null|
|`username`|string(50)|not null, unique, indexed|
|`hashed_password`|string.binary|not null|
|`email`|string(100)|not null, unique, indexed|
|`balance`|numeric(7, 2)|not null|

## Commodities
|column name|data type|details|
|---|---|---|
|`name`|string|not null|
|`symbol`|string|not null|
|`high`|numeric()|not null|
|`low`|numeric()|not null|
|`open_price`|numeric()|not null|
|`last_price`|numeric()|not null|


## Assets 

|column name|data type|details|
|---|---|---|
|`user_id`|integer|not null, references: user.id|
|`transaction_id`|integer|not null, references: transaction.id|

## Transaction

|column name|data type|details|
|---|---|---|
|`commodity_id`|integer|not null, references: commodity.id|
|`user_id`|integer|not null, references: user.id|
|`amount`|integer|not null|
|`price`|numeric|not null|
|`buy/sell`|boolean|not null|

## Watchlist

|column name|data type|details|
|---|---|---|
|`user_id`|integer|not null, references: user.id|
|`commodity_id`|integer|not null, references: commodity.id
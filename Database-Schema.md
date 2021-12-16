# Postgres Database Schema

## ```users```
|**column name**|**data type**|**details**|
|:---|---|:---|
|```id```|integer|not null, primary key|
|```email```|string|not null, indexed, unique|
|```phone_number```|string|indexed, unique, limit 11|
|```username```|string|not null, indexed, unique, length: {minimum: 2, maximum: 32}|
|```tag```|string|not null, limit: 5
|```password_digest```|string| not null, |
|```session_token```|string|not null, indexed, unique|
|```created_at```|datetime|not null|
|```updated_at```|datetime|not null|
* index on ```email, unique: true```
* index on ```username, unique: true```
* index on ```session_token, unique: true```

## ```servers```
|**column name**|**data type**|**details**|
|:---|---|:---|
|```id```|integer|not null, primary key|
|```server_name```|string|not null|
|```creator_id```|integer|not null, indexed, foreign key|
|```created_at```|datetime|not null|
|```updated_at```|datetime|not null|
* index on ```creator_id```
* ```creator_id``` references ```users```

## ```channels```
id
server_id
channel_name
created_at
updated_at


## ```memberships```
id
server_id
user_id
role_id
created_at
updated_at

## ```roles```
id
server_id
name
created_at
updated_at

## ```messages```
## ```reactions```
## ```friendships```

# Postgres Database Schema

## ```users```
|**column name**|**data type**|**details**|
|:---|:---|:---|
|```id```|integer|not null, primary key|
|```email```|string|not null, indexed, unique|
|```username```|string|not null, indexed, unique, length: {minimum: 2, maximum: 32}|
|```password_digest```|string| not null, |
|```session_token```|string|not null, indexed, unique|
|```created_at```|datetime|not null|
|```updated_at```|datetime|not null|

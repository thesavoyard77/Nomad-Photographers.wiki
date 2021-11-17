
## users

| Column Name | Data Type   |        details        |   
| ----------- | ----------- |-----------------------|
| id          | integer     |not null, primary key  |
| username    | text        |        not null       |
| email       | text        |        not null       |
| password    | text        |        not null       |
| created_at  | timestamp   |        not null       |
| updated_at  | timestamp   |        not null       |

**

## pictures

| Column Name | Data Type   |        details        |   
| ----------- | ----------- |-----------------------|
| id          | integer     |not null, primary key  |
| URL         | longtext    |        not null       |
| description | longtext    |        not null       |
| user_id     | integer     | references user (id)  |
| geo_location|   text      |        not null       |
| place_name  | text        |        not null       |
| created_at  | timestamp   |        not null       |
| updated_at  | timestamp   |        not null       |

**

## comments

| Column Name | Data Type   |        details          |   
| ----------- | ----------- |-------------------------|
| id          | integer     |not null, primary key    |
| body        | longtext    |        not null         |
| picture_id  | integer     | references pictures (id)|
| user_id     | integer     | references users  (id)  |
| created_at  | timestamp   |        not null         |
| updated_at  | timestamp   |        not null         |

**

## follows

| Column Name | Data Type   |        details          |   
| ----------- | ----------- |-------------------------|
| follower    | integer     | references user (id)    |
| followed    | integer     | references user (id)    |
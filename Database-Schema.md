
![schema](https://github.com/BrandonVang/BV-Capstone/assets/126208956/75e11d89-4518-4d5e-a3d1-ff3ba992eaa7)


## `users`---this would be changed cuz we will get real features from appAcademy
```
---------------------------------------------------------------------------|
| column name    | data type    | details                                  |
---------------------------------------------------------------------------|
| id             | integer      | not null, primary key                    |
| username       | string       | not null, unique                         |
| email          | string       | not null, unique                         |
| hashed_password| string       | not null (hashed)                        |
---------------------------------------------------------------------------|
```
* `Relationship`
| posts         | relationship | one-to-many with Post                     |
| comments      | relationship | one-to-many with Comment                  |
| likes         | relationship | one-to-many with Like                     |
| followers     | relationship | many-to-many with User (self-referential) |
| following     | relationship | many-to-many with User (self-referential) |

## `posts`
```
----------------------------------------------------------------------------------|
| column name   | data type    | details                                          |
----------------------------------------------------------------------------------|
| id            | integer      | not null,  primary key                           |
| content       | string       | not null                                         |
| user_id       | integer      | not null,  foreign key (references User)         |
| post_date     | integer      | not null,  foreign key (references User)         |
----------------------------------------------------------------------------------|
```
* `user_id ` references `users ` table

* `Relationship`
| comments      | relationship | one-to-many with Comment                         |
| likes         | relationship | one-to-many with Like                            |

## `comments`
```
----------------------------------------------------------------------------------|
| column name   | data type    | details                                          |
----------------------------------------------------------------------------------|
| id            | integer      | not null, primary key                            |
| content       | string       | not null                                         |
| user_id       | integer      | not null,  foreign key (references User)         |
| post_id       | integer      | not null,  foreign key (references Post)         |
----------------------------------------------------------------------------------|
```
* `user_id ` references `users ` table
* `post_id  ` references `posts  ` table

## `likes`
```
----------------------------------------------------------------------------------|
| column name   | data type    | details                                          |
----------------------------------------------------------------------------------|
| id            | integer      | not null, primary key                            |
| user_id       | integer      | not null, indexed, foreign key (references User) |
| post_id       | integer      | not null, indexed, foreign key (references Post) |
----------------------------------------------------------------------------------|
```
* `user_id ` references `users ` table
* `post_id  ` references `posts ` table


## `follows`
```
----------------------------------------------------------------------------------|
| column name   | data type    | details                                          |
----------------------------------------------------------------------------------|
| id            | integer      | not null, primary key                            |
| community_id  | integer      | not null, indexed, foreign key (references User) |
----------------------------------------------------------------------------------|
```
* `community_id ` references `users ` table



## `medias`
```
--------------------------------------------------------------------------------------|
| column name | data type | details                                                   |
--------------------------------------------------------------------------------------|
| id          | integer   | not null, primary key                                     |
| post_id     | integer   | not null, indexed, foreign key (references posts)         |
| media_type  | string    | not null (e.g., 'image', 'video')                         |
| media_url   | string    | not null (URL to where the media is stored)               |
--------------------------------------------------------------------------------------|
```
* `post_id  ` references `posts ` table


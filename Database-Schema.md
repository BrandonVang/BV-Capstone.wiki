![schema](https://github.com/BrandonVang/BV-Capstone/assets/126208956/1008f948-5846-43df-a8cb-f58e8c0b9fb0)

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
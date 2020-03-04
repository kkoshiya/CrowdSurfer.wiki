# `Users`
|  Column Name    | Data Type |                      Data |
|-----------------|:---------:|--------------------------:|
| `id`            |  integer  |     not null, primary key |
| `name `         |  string   | not null, indexed         |
| `email`         |  string   | not null, unique, indexed |
| password_digest |  string   |                  not null |
| `session_token` |  string   | not null, indexed, unique |
| `balance`       |  integer  | float                     |

* index on `name`
* index on `email, unique: true`
* index on `session_token, unique: true`

# `Product` 

|  Column Name  | Data Type |                           Data |
|---------------|:---------:|-------------------------------:|
| `id`          |  integer  |      not null, indexed, unique |
| `user_id `    |   string  | not null, indexed, foreign key |
| `title`       |  string   | not null, indexed, unique      |
| `category`    |  string   | not null, indexed              |
| `date`        |  date     | not null                       |
| `target`      |  integer  | not null                       |
| `current_total`|  integer | not null                       |

* `user_id` references `users`
* index on `title, unique: true`
* index on `category`

# `backing`

|  Column Name  | Data Type |                           Data |
|---------------|:---------:|-------------------------------:|
| `id`          |  integer  |not null, indexed, unique       |
| `product_id`  |  integer  |not null, indexed, foreign key  |
| `backer_id`   |  integer  | not null, indexed, foreign key |

* `backer_id` references `users`
* `product_id` references `products`

* index on `product_id`
* index on `backer_id`

****
CrowdSurfer is a crowd sourcing platform that allows inventors to fund their projects 


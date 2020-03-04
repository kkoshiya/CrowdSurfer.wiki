# `Users`
|  Column Name    | Data Type |                      Data |
|-----------------|:---------:|--------------------------:|
| `id`            |  integer  |     not null, primary key |
| `username `     |  string   | not null, unique          |
| `email`         |  string   | not null, unique          |
| password_digest |  string   |                  not null |
| `session_token` |  string   | not null, indexed, unique |
| `balance`       |  integer  | float                     |
| backed_projects |  integer  | not null                  |

* `Has many products`

# `Product` 

|  Column Name  | Data Type |                           Data |
|---------------|:---------:|-------------------------------:|
| `id           |  integer  |      not null, indexed, unique |
| `user_id `    |   string  | not null, indexed, foreign key |
| `title`       |  string   | not null, indexed, unique      |
| `category`    |  integer  | not null, indexed              |
| `date`        |  date     | not null                       |
| `target`      |  integer  | not null                       |
| current_total |  integer  | not null                       |
| `category_id `| integer   | not null, indexed, foreign key |

* `Belongs to author via user_id`

# `Project-joins`

|  Column Name  | Data Type |                           Data |
|---------------|:---------:|-------------------------------:|
| `id`          |  integer  |not null, indexed, unique       |
| `author_id`   |  integer  |not null, indexed, foreign key  |
| `backer_id`   |  integer  | not null, indexed, foreign key |

* `projects has many backers`
* `user has many projects`


****
CrowdSurfer is a crowd sourcing platform that allows inventors to fund their projects 


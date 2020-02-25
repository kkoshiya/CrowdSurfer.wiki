Welcome to the CrowdSurfer wiki!

Users
|  Column Name    | Data Type |                      Data |
|-----------------|:---------:|--------------------------:|
| id              |  integer  |     not null, primary key |
| username        |   string  | not null, indexed, unique |
| password_digest |   string  |                  not null |
| session_token   |  string   | not null, indexed, unique |
| balance         |  integer  | indexed                          |


Content/Post
|  Column Name | Data Type |                      Data |
|--------------|:---------:|--------------------------:|
| id           |  integer  |     not null, primary key |
| poster_id    |   string  | not null, indexed, unique |
| title        |  string   | not null, indexed, unique |
| catagory     |  integer  | not null, indexed         |
| date         | integer   | not null                  |

Product 

|  Column Name  | Data Type |                      Data |
|---------------|:---------:|--------------------------:|
| id            |  integer  | not null, indexed, unique |
| poster_id     |   string  | not null, indexed, unique |
| title         |  string   | not null, indexed, unique |
| catagory      |  integer  | not null, indexed         |
| date          |  integer  | not null                  |
| target        |  integer  | not null                  |
| current_total |  integer  |                           |

MVP:
* Projects
* Backing projects & rewards
* Search
* Categories / Discover feature
* Bonus: Likes
* Bonus: Credit card payments

****
CrowdSurfer is a crowd sourcing platform that allows inventors to fund their projects 


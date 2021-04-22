

# Users
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| username        | varchar       | not null, unique       |
| email           | email         | not null, unique      |
| password        | varchar       | not null       |
| is Host        | boolean       | not null       |
| image          | varchar       |        |

# Farms
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| name            | varchar       | not null, unique      |
| Type        | varchar       | not null       |
| description     | string        | not null      |
| Address          | varchar       | not null       |
| City          | varchar       | not null       |
| Image          | varchar       | not null       |
| Dates         | date       | not null       |
| OwnerId          | integer       |        |


# Reviews
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| review          | STRING       | not null      |
| rating         | integer       | not null       |
| userId          | int       | not null       |
| farmId          | int        | not null      |

        * userId references user table
        * farmId references farms table

# Reservations
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| userId          | integer       | not null, unique       |
| venueId          | integer       | not null, unique      |
| Dates          | date       | not null       |

        * userId references user table
        * farmId references farms table
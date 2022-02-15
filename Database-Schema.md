## `users`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | INTEGER   | primary key, not null |
| username       | VARCHAR(30)| not null, unique|
| email          | VARCHAR(255)| not null, unique|
| hashed_password | VARBINARY | not null |
| profile_picture_url | TEXT |                       |
| location| VARCHAR(50) |  |
| created_at      | TIMESTAMP      | not null              |
| updated_at      | TIMESTAMP      | not null              |

## `sightings`
| Column Name | Data Type   | Details               |
| ----------- | ----------- | ----------------------|
| id          | INTEGER     | primary key, not null |
| user_id      | INTEGER     | foreign key, not null |
| date| VARCHAR(15) | not null |
| title | VARCHAR(100) | not null |
| description | VARCHAR(2000) | |
| category| VARCHAR(50) | not null |
| created_at | TIMESTAMP       | not null              |
| updated_at | TIMESTAMP | not null |

## `comments`
| Column Name | Data Type   | Details               |
| ----------- | ----------- | ----------------------|
| id          | INTEGER     | primary key, not null |
| user_id      | INTEGER     | foreign key, not null |
| sighting_id| INTEGER | foreign key, not null |
| comment| VARCHAR(1000) | not null |
| description | VARCHAR(2000) | |
| created_at | TIMESTAMP       | not null              |
| updated_at | TIMESTAMP | not null |

## `sighting_images`
| Column Name | Data Type   | Details               |
| ----------- | ----------- | ----------------------|
| id          | INTEGER     | primary key, not null |
| sighting_id| INTEGER | foreign key, not null |
| image_url| text | not null |
| created_at | TIMESTAMP       | not null              |
| updated_at | TIMESTAMP | not null |

## `likes`
| Column Name | Data Type   | Details               |
| ----------- | ----------- | ----------------------|
| id          | INTEGER     | primary key, not null |
| user_id| INTEGER | foreign key, not null |
| sighting_id| INTEGER | foreign key, not null |
| created_at | TIMESTAMP       | not null              |
| updated_at | TIMESTAMP | not null |



![Database schema](https://i.imgur.com/41IqIqJ.png)
![Database Schema](https://i.ibb.co/9qwRk85/Screen-Shot-2021-07-26-at-12-06-57-PM.png)


[Database](https://dbdiagram.io/d/60fe709828da596eb54d233d)

## Users

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| full_name | string | not null |
| username | string | not null |
| website | text ||
| email | string | unique, not null, indexed |
| profile_image | string | |
| bio | text | |
| phone | string | |
| gender | string | |
| hashedPassword | string.binary | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

* index on `email, unique: true`

## Posts

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| user_id | int | not null, foreign key |
| description | text | not null |
| location_id | integer | not null, foreign key |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

* `userId` references `Users` table
* `location` references `Locations` table

## Locations
| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| post_id | int | not null, foreign key |
| address | string | not null |
| city | string | not null |
| state | string | not null |
| zip | string | not null |
| latitude | string | not null |
| longitude | string | not null |

* `post_id` references `Users` table

## Comments
| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| user_id | int | not null, foreign key |
| post_id | integer | not null, foreign key |
| body | text | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

* `userId` references `Users` table
* `post_id` references `Posts` table

## Media
| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key ||
| post_id | integer | not null, foreign key |
| media_url | string | not null |
| views | integer | |

* `post_id` references `Posts` table
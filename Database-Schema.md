# Database
## Users
| __column name__ | __data type__ | __details__ |
|-------------|------------|------------|
| id          | integer    | not null, primary key|
| first_name    | string |not null|
| last_name     | string |not null|
| email         | string |not null, unique| 
| password_digest| string|not null|
| img_url       | string |not null|
| session_token | string |not null, indexed, unique|
| created_at    | date   | not null|
|updated_at   | date| not null|

users have many projects, and have many likes and comments through projects

## Projects
| __column name__ | __data type__ | __details__ |
|-------------|------------|------------|
| id          | integer    | not null, primary key|
| user_id   | integer |not null, indexed, foreign key |
| title      | string | not null   |
| description         | string | not null | 
| created_at | string| not null   |
|updated_at   | date| not null |

projects belong to a user and have many pictures, likes, and comments

## Pictures

| __column name__ | __data type__ | __details__ |
|-------------|------------|------------|
| id          | integer    | not null, primary key|
| img_url   | string | not null, indexed          |
| project_id      | string |not null, indexed, foreign key |
| created_at    | date   |not null  |
|updated_at   | date|not null |

pictures belong to a project


## Comments
| __column name__ | __data type__ | __details__ |
|-------------|------------|------------|
| id          | integer    | not null, primary key|
| user_id   | integer | not null, indexed, foreign key |
| project_id      | integer | not null, indexed, foreign key|
|body|text|not null |
| created_at    | date   | not null |
|updated_at   | date|not null |

comments belong to a project

## likes
| __column name__ | __data type__ | __details__ |
|-------------|------------|------------|
| id          | integer    | not null, primary key|
| user_id   | integer | not null, indexed, foreign key           |
| project_id      | integer |  not null, indexed, foreign key          |
| created_at    | date   |  not null|
|updated_at   | date|not null |

likes belong to a project


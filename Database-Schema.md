# Database
## Users
| __column name__ | __data type__ | __details__ |
|-------------|------------|------------|
| id          | integer    | not null, primary key|
| first name    | string |not null|
| last name     | string |not null|
| email         | string |not null, unique| 
| password_digest| string|not null|
| img_url       | string |not null|
| session_token | string |not null, indexed, unique|
| created_at    | date   | not null|
|updated_at   | date| not null|

## Projects
| __column name__ | __data type__ | __details__ |
|-------------|------------|------------|
| id          | integer    | not null, primary key|
| owner_id   | string |not null, indexed, foreign key |
| title      | string | not null   |
| description         | string | not null | 
| created_at | string| not null   |
|updated_at   | date| not null |

## Pictures

| __column name__ | __data type__ | __details__ |
|-------------|------------|------------|
| id          | integer    | not null, primary key|
| img_url   | string | not null, indexed          |
| project_id      | string |not null, indexed, foreign key |
| created_at    | date   |not null  |
|updated_at   | date|not null |

## Comments
| __column name__ | __data type__ | __details__ |
|-------------|------------|------------|
| id          | integer    | not null, primary key|
| owner_id   | integer | not null, indexed, foreign key |
| project_id      | integer | not null, indexed, foreign key|
|body|text|not null |
| created_at    | date   | not null |
|updated_at   | date|not null |

## likes
| __column name__ | __data type__ | __details__ |
|-------------|------------|------------|
| id          | integer    | not null, primary key|
| owner_id   | integer | not null, indexed, foreign key           |
| project_id      | integer |  not null, indexed, foreign key          |
| created_at    | date   |  not null|
|updated_at   | date|not null |


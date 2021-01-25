![MediumAnalytic (1)](https://user-images.githubusercontent.com/16071042/105729117-e151c700-5efa-11eb-9b0b-984df6ed4afe.png)




Schema for PostgresQL using Sequelize ORM

## `Users`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, unique          |
| `email`           | string    | not null,  unique         |
| `firstName`       | string    | not null                  |
| `lastName`        | string    | not null                  |
| `hashedPassword`  | string    | not null                  |

- Sequelize `hasOne` `UserProjects` association
- Sequelize `hasMany` `Reviews` association
  
## `UserPage`

| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `user_id`            | integer   | not null,  foreign key |
| `article_id     `    | integer   | not null,  foreign key |
| `dateWritten`        | datetime  | not null                       |

- `user_id` references `Users` table
- `project_id` references `UserArticles` table
- Sequelize `belongsTo` `Users` association
- Sequelize `hasMany` `UserArticles` association
  
## `ArticleComments`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null,  foreign key         |
| `article_id`      | integer   | not null,  foreign key         |
| `content`         | string    | not null,  foreign key         |

- `user_id` references `Users` table
- `article_id` references `UserArticles` table
- Sequelize `belongsTo` `Users` association
- Sequelize `belongsTo` `UserProjects` association
- Sequelize `hasOne` `Projects` association

## `UserArticles`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `title`           | string    | not null                       |
| `tages`           | string    | not null                       |
| `content`         | text      | not null                       |
| `dateWritten`     | datetime  | not null                       |


- Sequelize `belongsTo` `UserPage` association
- Sequelize `belongsTo` `UserComments` association


# **Database Schema**
![new youtube schema](https://github.com/DomenikMoody/CapstoneProject/assets/120535217/d17bbf5d-3bab-4736-aac7-642cad884d4d)


## `users`

| column name | data type | details                   |
|------------------|-----------|---------------------------|
| id               | integer   | not null, primary key     |
| first_name       | string    | not null,                 |
| last_name        | string    | not null                  |
| username         | string    | not null, unique          |
| email            | string    | not null, unique          |
| hashed_password  | string    | not null,                 |
| bio              | string    | not null,                 |
| profile_image    | string    | not null,                 |

## `video`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| aws_song_url| string    | not null              |
| uploader_id | integer   | not null, foreign Key |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* `uploader_id` references `users` table

## `playlists`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | string    | not null, foreign Key |
| name          | integer   | not null              |
| playlist_image| integer   | not null              |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |
| Video_thumbnail  | integer  | not null              |

* `user_id` references `users` table

## `comments`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| comments       | string    | not null           |
| user_id| integer    | not null, foreign key      |
| video_id | integer   | not null, foreign Key |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* `user_id` references `users` table
* `video_id` references `video` table

## `playlist_videos`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| video_id       | integer   | not null, foreign key          |
| Playlist_id   | integer   | not null, foreign key          |

* `video_id` references `songs` table
* `playlist_id` references `playlists` table


## `video_likes`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| video_id       | integer   | not null, foreign key          |
| user_id       | integer   | not null, foreign key          |



* `user_id` references `users` table
* `video_id` references `songs` table
* `video_id` and `user_id` are unique combinations 


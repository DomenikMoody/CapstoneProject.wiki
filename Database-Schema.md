
# **Database Schema**
![youtube schema](https://github.com/DomenikMoody/CapstoneProject/assets/120535217/40998002-2c0a-48fb-8857-554d41565e6b)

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


User Stories


The CRUD’s available to the user would be songs and playlists, as for the partial CRUD’s that would be likes and a profile page. 

Sign Up
	1. When on /signup page
		a. Be able to enter my email, username, and password
		b. Upon successful signup automatically logs me in and sends me to my recommended musics
	2. When failing the signup form
		a. The website would inform me on anything incorrect that I would need to change
		b. Keep information on page when retrying to sign up again

Log In
	1. When on /login page
		a. I would like a modal to pop up have a login button which in turn redirects me to a login page
	2. When inputing invalid data on  the login form
		a. I would like to just reload the page with an invalid password or email error

Demo User
	1. Ask an unregistered user, I would like a button that skips the signup and allows people to access 	    the site.

Log Out
	1. When logged in I want to be able to find a log out button easily on the nav bar
		a. While on any page I want to be able to see the log out button whenever and wherever

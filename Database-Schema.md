![Database Diagram](https://i.imgur.com/ZVSTQ5M.png)

## `Users`

| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| username       | string    | not null, unique      |
| email          | string    | not null, unique      |
| image          | string    | not null, unique      |
| description    | string    | not null, unique      |
| hashedPassword | password  | not null              |


## `Albums`

| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| user_id        | integer   | not null, unique      |
| genre_id       | integer   | not null, unique      |
| album_name     | string    | not null              |
| image          | string    | not null              |

*user_id references `Users` table

*genre_id references `Genres` table

## `Songs`

| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| user_id        | integer   | not null, unique      |
| album_id       | integer   | not null              |
| genre_id       | integer   | not null              |
| name           | string    | not null              |

*user_id references `Users` table

*album_id references `Albums` table

*genre_id refrences `Genres` table

## `Genres`

| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| genre_name     | string    | not null, unique      |


## `Playlists`

| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| user_id        | integer   | not null, unique      |
| name           | string    | not null              |
| description    | string    | not null              |

*user_id references `Users` table

## `Playlist_Songs`

| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| song_id        | int       | not null              |
| playlist_id    | int       | not null              |

*playlist_id references `Playlists` table

## `Comments`

| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| user_id        | integer   | not null, unique      |
| song_id        | int       | not null              |
| comment        | string    | not null              |

*user_id references `Users` table

*song_id references `Songs` table

## `Follows`

| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| user_id        | int       | not null              |
| followed_id    | int       | not null              |

*user_id references `Users` table

*followed_id references `Users` table
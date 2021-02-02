Database Schema & Diagram
---

Users
---
column name | data type | details
------------|-----------|--------
id | integer | not null, pk
username | string | not null, indexed, unique
email | string | not null, indexed, unique
hashedPassword | string | not null
shelvesId | integer | not null, fk shelves.id
createdAt | datetime | not null
updatedAt | datetime | not null

- unique index on ```username```
- unique index on ```email```
- User ```hasMany``` Tags
- User ```hasMany``` Reviews
- User ```hasMany``` Shelves


Movies
---
column name | data type | details
------------|-----------|--------
id | integer | not null, pk
title | string | not null
director | string | not null
releaseDate | date | not null
synopsis | text |
watchLinks | text |
tagId | string | fk Tags.id
createdAt | datetime | not null
updatedAt | datetime | not null

- ```tagId``` references ```Tags``` table
- Movie ```hasMany``` Tags
- Movie ```hasMany``` Reviews

ShelvesJoinsMovies
---
column name | data type | details
------------|-----------|--------
id | integer | not null, pk
shelvesId | int | fk Shelves.id
moviesId | int | fk Movies.id

- ```moviesId``` references ```Movies``` Table
- ```shelvesId``` references ```Shelves``` Table

Tags
---
column name | data type | details
------------|-----------|--------
id | integer | not null, pk
name | string |
userId | int | fk Users.id

- ```userId``` references ```Users``` Table
- Tag ```hasMany``` Movies

Reviews
---
column name | data type | details
------------|-----------|--------
id | integer | not null, pk
userId | int | fk Users.id
movieId | int | fk Movies.id
review | text |

- ```userId``` references ```Users``` Table
- ```moviesId``` references ```Movies``` Table
- Review ```hasOne``` Movie

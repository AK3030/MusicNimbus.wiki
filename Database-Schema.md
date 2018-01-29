## `users(artists)`

column name | data type | details
--- | --- | ---
id | integer | not null, primary key
username | string | not null, indexed
email | string | not null, indexed, unique
image_url | string| not null
password_digest | string | not null
session_token | string | not null, indexed, unique
created_at | datetime | not null
updated_at | datetime | not null

## `tracks`
column name | data type | details
--- | --- | ---
id | integer | not null, primary key
track_name | string | not null
audio_url | string | not null
artist_id | integer | not null, indexed, foreign key
image_url | string | not null
created_at | datetime | not null
updated_at | datetime | not null

## `comments`
column name | data type | details
--- | --- | ---
id | integer | not null, primary key
author_id | integer | not null, indexed, foreign key
track_id | integer | not null, indexed, foreign key
body | text| not null
timestamp | integer | not null
created_at | datetime| not null
updated_at | datetime| not null

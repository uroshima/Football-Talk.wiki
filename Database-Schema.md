# **`Users`** 

| column_name     	| data_type 	| details               	|
|-----------------	|-----------	|---------------------------	|
| `id`              	| integer   	| not null, primary key     	|
| `username`        	| string    	| not null, indexed         	|
| `email`           	| string    	| not null, indexed, unique 	|
| `img_url`         	| string    	| not null                  	|
| `password_digest` 	| string    	| not null                  	|
| `session_token`   	| string    	| not null, indexed, unique 	|
| `created_at`    	| datetime  	| not null                  	|
| `updated_at`      	| datetime  	| not null                  	|


* index on username, unique: true

* index on session_token, unique: true

# **`Claps`**

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
|`id`          | integer   | not null, primary key          |
|`user_id`     | integer   | not null, indexed, foreign_key |
|`story_id`    | integer   | not null, indexed, foreign_key |
|`num_of_claps`| integer   |                                | 
|`created_at`  | datetime  | not null                       |
|`updated_at`  | datetime  | not null                       |


* user_id references users

* story_id references stories

* index on [:story_id, :user_id], unique: true

* index on :user_id, unique: true


# **`Stories`**

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
|`id`         | integer   | not null, primary key          |
|`title`      | string    | not null                       |
|`content`    | text      | not null                       |
|`author_id`  | integer   | not null, indexed, foreign_key |
|`created_at` | datetime  | not null                       |
|`updated_at` | datetime  | not null                       |


* author_id references users

* index on author_id


# **`Comments`**

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
|`id`         | integer   | not null, primary_key          |
|`body`       | text      | not null                       |
|`story_id`   | integer   | not null, indexed, foreign_key |
|`user_id`    | integer   | not null, indexed, foreign_key |
|`created_at` | datetime  | not null                       |
|`updated_at` | datetime  | not null                       |

* user_id references users

* story_id references stories

* index on [:story_id, :user_id], unique: true

* index on :user_id, unique: true


# **`Follows`**

| column name | data type | details           |
|-------------|-----------|-------------------|
|`follower_id`| integer   | not null, indexed |
|`followee_id`| integer   | not null, indexed |
|`created_at` | datetime  | not null          |
|`updated_at` | datetime  | not null          |

* index on [:follower_id, :followee_id], unique: true
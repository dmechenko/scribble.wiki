### ```users```
| column name     | data type | details                  |
|-----------------|:---------:|--------------------------|
| id              |  integer  | primary key, null: false |
| email           |   string  | unique, null: false      |
| u̶s̶e̶r̶n̶a̶m̶e̶        |   string  | unique, null: false      |
| password_digest |   string  | null: false              |
| session_token   |   string  | unique, null: false      |
| created_at      |  datetime | null: false              |
| updated_at      |  datetime | null: false              |
- indexed at:
    - ```id```
    - ```username, unique: true```
    - ```email, unique: true```
    - ```session_token, unique: true```

### ```notes```
| column name | data type | details                  |
|-------------|:---------:|--------------------------|
| id          |  integer  | primary key, null: false |
| title       |   string  | null: false              |
| body        |   text    |                          |
| author_id   |  integer  | foreign key, null: false |
| notebook_id |  integer  | foreign key              |
| created_at  |  datetime | null: false              |
| updated_at  |  datetime | null: false              |
- indexed at:
    - ```id```, ```author_id```, ```notebook_id```
- ```author_id``` references users
- ```notebook_id``` references notebook (note: a note doesn't necessarily need to belong to a notebook)
- ```title``` doesn't have to be unique, a (n) will be added to multiple notes of the same title

### ```notebooks```
| column name | data type | details                  |
|-------------|:---------:|--------------------------|
| id          |  integer  | primary key, null: false |
| title       |  string   | null: false              |
| author_id   |  integer  | foreign key, null: false |
| created_at  |  datetime | null: false              |
| updated_at  |  datetime | null: false              |
- indexed at:
    - ```id```, ```author_id```
- ```author_id``` references users
- ```title``` doesn't have to be unique, a (n) will be added to multiple notebooks of the same title

### ```tags```
| column name | data type | details                  |
|-------------|:---------:|--------------------------|
| id          |  integer  | primary key, null: false |
| author_id   |  integer  | foreign key, null: false |
| name        |   string  | null: false              |
| created_at  |  datetime | null: false              |
| updated_at  |  datetime | null: false              |
- indexed at:
    - ```id```, ```author_id```
    - ```[author_id, name], unique: true``` (a tag name is associated with one user(author))
- ```author_id``` references users

### ```note_tags``` (Join table)
| column name | data type | details                  |
|-------------|:---------:|--------------------------|
| id          |  integer  | primary key, null: false |
| tag_id      |  integer  | foreign key, null: false |
| note_id     |  integer  | foreign key, null: false |
| created_at  |  datetime | null: false              |
| updated_at  |  datetime | null: false              |
- indexed at:
    - ```id```, ```tag_id```, ```note_id```
    - ```[note_id, tag_id], unique: true``` (a note shouldn't have more than one unique tag)
- ```tag_id``` references tags
- ```note_id``` references notes

## Joins Tables - Likely to not be used, but I'll leave them here just in case and remove later.

### ```notebook_notes``` (Join table)
| column name | data type | details                  |
|-------------|:---------:|--------------------------|
| id          |  integer  | primary key, null: false |
| note_id     |  integer  | foreign key, null: false |
| notebook_id |  integer  | foreign key, null: false |
| created_at  |  datetime | null: false              |
| updated_at  |  datetime | null: false              |
- indexed at:
    - ```id```
    - ```[notebook_id, note_id], unique: true``` (a notebook is associated with one notebook_id)

### ```user_notebooks``` (Join table)
| column name | data type | details                  |
|-------------|:---------:|--------------------------|
| id          |  integer  | primary key, null: false |
| user_id     |  integer  | foreign key, null: false |
| notebook_id |  integer  | foreign key, null: false |
| created_at  |  datetime | null: false              |
| updated_at  |  datetime | null: false              |
- indexed at:
    - ```id```
    - ```[user_id, notebook_id], unique: true``` (a notebook is associated with one user)

### ```user_notes``` (Join table)
| column name | data type | details                  |
|-------------|:---------:|--------------------------|
| id          |  integer  | primary key, null: false |
| user_id     |  integer  | foreign key, null: false |
| note_id     |  integer  | foreign key, null: false |
| created_at  |  datetime | null: false              |
| updated_at  |  datetime | null: false              |
- indexed at:
    - ```id```
    - ```[user_id, note_id], unique: true``` (a note is associated with one user)
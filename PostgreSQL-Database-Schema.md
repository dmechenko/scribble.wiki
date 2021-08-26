### ```users```
| column name     | data type | details                  |
|-----------------|:---------:|--------------------------|
| id              |  integer  | primary key, null: false |
| email           |   string  | unique, null: false      |
| username        |   string  | unique, null: false      |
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
| body        |   string  |                          |
| created_at  |  datetime | null: false              |
| updated_at  |  datetime | null: false              |
- indexed at:
    - ```id```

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

### ```notebooks```
| column name | data type | details                  |
|-------------|:---------:|--------------------------|
| id          |  integer  | primary key, null: false |
| title       |   string  | null: false              |
| created_at  |  datetime | null: false              |
| updated_at  |  datetime | null: false              |
- indexed at:
    - ```id```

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

### ```tags```
| column name | data type | details                  |
|-------------|:---------:|--------------------------|
| id          |  integer  | primary key, null: false |
| author_id   |  integer  | foreign key, null: false |
| name        |   string  | null: false              |
| created_at  |  datetime | null: false              |
| updated_at  |  datetime | null: false              |
- indexed at:
    - ```id```
    - ```[author_id, name], unique: true``` (a tag name is associated with one user(author))

### ```note_tags``` (Join table)
| column name | data type | details                  |
|-------------|:---------:|--------------------------|
| id          |  integer  | primary key, null: false |
| tag_id      |  integer  | foreign key, null: false |
| note_id     |  integer  | foreign key, null: false |
| created_at  |  datetime | null: false              |
| updated_at  |  datetime | null: false              |
- indexed at:
    - ```id```
    - ```[note_id, tag_id], unique: true``` (a note shouldn't have more than one unique tag)

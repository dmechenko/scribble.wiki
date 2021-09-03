## HTML
- ```GET```
    - ```/StaticPagesController#root```

## API Endpoints:

## session
- ```POST```
    - ```/api/session``` - log in.
- ```DELETE```
    - ```/api/session``` - log out.
## users
- ```GET```
    - ```/api/users``` - returns details of a user (id, email, username).
- ```POST```
    - ```/api/users``` - lets a user sign up.

## notes
- ```GET```
    - ```/api/notes``` - returns all of a user's notes.
    - ```/api/notes/:id``` - returns a particular note from a user based on id.
    - ```/api/notes/:tag_id``` - returns all notes from a user based on a filtered search by tags.
- ```POST```
    - ```/api/notes``` - lets a user create a new note.
- ```PATCH```
    - ```/api/notes/:id``` - lets a user update a note.
- ```DELETE```
    - ```/api/notes/:id``` - lets a user delete a note.

## notebooks
- ```GET```
    - ```/api/notebooks``` - returns all of a user's notebooks.
    - ```/api/notesbooks/:id``` - returns a particular notebook from a user based on id.
- ```POST```
    - ```/api/notebooks``` - lets a user create a new notebook.
- ```PATCH```
    - ```/api/notebooks/:id``` - lets a user update a notebook.
- ```DELETE```
    - ```/api/notebooks/:id``` - lets a user delete a notebook.

## tags
- ```GET```
    - ```/api/tags``` - returns all of a user's tags.
- ```POST```
    - ```/api/tags``` - lets a user create a new tag.
- ```PATCH```
    - ```/api/tags/:id``` - lets a user update a tag.
- ```DELETE```
    - ```/api/tags/:id``` - lets a user delete a tag.

## note_tags //not sure if join table needed???
- ```GET```
    - ```/api/note_tags``` - returns all note/tag relationships.
- ```POST```
    - ```/api/note_tags``` - lets a user create a note/tag relationship.

## user_notes //not sure if join table needed???

## user_notebooks //not sure if join table needed???

## notebook_notes //not sure if join table needed???
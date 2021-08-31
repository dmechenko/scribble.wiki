## Main Organization
- Root
    - App
        - ```NavSidebar``` (will persist if logged in)
            - ```Links```
            - ```CurrentUserContainer``` (holds current user's name, account info)
        - [Main Component]

## Logged Out
- /
    - ```Splash Page```
        - ```LogIn```
            - ```LogInForm```
            - ```SignUpForm```

## Logged In (I KNOW ITS THE SAME THING 5 TIMES BUT IT MAKES SENSE????)
- ```/notebooks```
    - ```NotebookForm``` - create/edit notebook
    - ```NotebookIndex``` - shows all notebooks

- ```/notebooks/:notebookId```
    - ```NotebookShow``` 
    - ```NotesIndexContainer```
        - ```NoteIndex``` - shows all notes within notebook
            - ```NoteList```
                - ```NoteListItem``` - single interactable note

- ```/notes``` - shows most recent note
    - ```NotesIndexContainer```
        - ```NoteIndex``` - shows all notes within notebook
            - ```NoteList```
                - ```NoteListItem``` - single interactable note
    - ```NoteEditorContainer```
        - ```NoteEditor```

- ```/notebooks/:notebookId/:noteId```
    - ```NotesIndexContainer```
        - ```NoteIndex``` - shows all notes within notebook
            - ```NoteList```
                - ```NoteListItem``` - single interactable note
    - ```NoteEditorContainer```
        - ```NoteEditor```

- ```/notes/:tagId``` - all notes with tag of tagId
    - ```NotesIndexContainer```
        - ```NoteIndex``` - shows all notes within notebook
            - ```NoteList```
                - ```NoteListItem``` - single interactable note
    - ```NoteEditorContainer```
        - ```NoteEditor```

- ```/notebooks/:notebookId/notes/:tagId``` - all notes within a notebook that have a tag of tagId
    - ```NotesIndexContainer```
        - ```NoteIndex``` - shows all notes within notebook
            - ```NoteList```
                - ```NoteListItem``` - single interactable note
    - ```NoteEditorContainer```
        - ```NoteEditor```

```js
{
    entities: {
        users: {
            // current user
            1: {
                id: 1,
                email: 'scribble@scribble.com',
                username: 'coolguy123'
            }
        },
        notes: {
            // only the current user will have access to their notes
            1: {
                id: 1,
                title: 'my first note!',
                body: 'wow this is so exciting',
                authorId: 1,
                notebookId: 1,
                // a note doesn't necessarily have to belong to a notebook
                lastUpdate: '8-29-21 9:05AM'
            },
            2: {
                id: 2,
                title: 'shakshuka recipe',
                body: 'just a load of garlic',
                authorId: 1,
                notebookId: 2,
                lastUpdate: '8-29-21 9:06AM'
            },
            3: {
                id: 3,
                title: 'React Study Guide',
                body: '...study notes...',
                authorId: 1,
                notebookId: 1,
                lastUpdate: '8-30-21 6:15PM'
            },
            4: {
                id: 4,
                title: 'FSP Ideas',
                body: '...link to docs, vids, etc...',
                authorId: 1,
                notebookId: 1,
                lastUpdate: '9-3-21 8:22PM'
            }
        },
        notebooks: {
            1: {
                id: 1,
                title: 'app-academy',
                authorId: 1
            },
            2: {
                id: 2,
                title: 'recipe ideas',
                authorId: 1
            },
            3: {
                id: 3,
                title: 'ideas for an app',
                authorId: 1
            }
        },
        tags: {
            1: {
                id: 1,
                name: 'important!',
                authorId: 1
            },
            2: {
                id: 2,
                name: 'gift ideas',
                authorId: 1
            }, 
            3: {
                id: 3,
                name: 'study',
                authorId: 1
            }
        },
        noteTags: {
            1: {
                id: 1,
                tagId: 1,
                noteId: 1
            },
            2: {
                id: 2,
                tagId: 1,
                noteId: 2
            },
            3: {
                id: 3,
                tagId: 3,
                noteId: 3
            },
            4: {
                id: 4,
                tagId: 3,
                noteId: 4
            }
        }
    },
    ui: {
        loading: true/false
    },
    session: {
        userId: 1
    },
    errors: {
        login: ['Incorrect username/password'],
        createNote: ['Note must have a title'],
        createNotebook: ['Notebook must have a name']
    }
}
```
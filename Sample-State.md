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
                // a note doesn't necessarily have to belong to a notebook
                last_update: '8-29-21 9:05AM'
            },
            2: {
                id: 2,
                title: 'shakshuka recipe',
                body: 'just a load of garlic',
                notebook_id: 2,
                last_update: '8-29-21 9:06AM'
            },
            3: {
                id: 3,
                title: 'React Study Guide',
                body: '...study notes...',
                notebook_id: 1,
                last_update: '8-30-21 6:15PM'
            },
            4: {
                id: 4,
                title: 'FSP Ideas',
                body: '...link to docs, vids, etc...',
                notebook_id: 1,
                last_update: '9-3-21 8:22PM'
            }
        },
        notebooks: {
            1: {
                id: 1,
                title: 'app-academy',
                author_id: 1
            },
            2: {
                id: 2,
                title: 'recipe ideas',
                author_id: 1
            },
            3: {
                id: 3,
                title: 'ideas for an app',
                author_id: 1
            }
        },
        tags: {
            1: {
                id: 1,
                name: 'important!',
                author_id: 1
            },
            2: {
                id: 2,
                name: 'gift ideas',
                author_id: 1
            }, 
            3: {
                id: 3,
                name: 'study',
                author_id: 1
            }
        },
        note_tags: {
            1: {
                id: 1,
                tag_id: 1,
                note_id: 1
            },
            2: {
                id: 2,
                tag_id: 1,
                note_id: 2
            },
            3: {
                id: 3,
                tag_id: 3,
                note_id: 3
            },
            4: {
                id: 4,
                tag_id: 3,
                note_id: 4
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
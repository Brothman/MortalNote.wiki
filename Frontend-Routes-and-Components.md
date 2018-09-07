# Frontend Routes and Components

### `/`
The default homepage that offers a login form. There is a Link to the signup form. This will redirect to `/notes` if logged in.
***
### `/login`
The login page will `REDIRECT` to the default homepage, `/`.
***
### `/signup`
The signup page will display the signup form.
***
### `/notes`
The note page will `REDIRECT` to `/notes/:id`
***
### `/notes/:id`
The main page of Evernote. It displays scrollable `NoteIndexItem(s)` on the left side of the screen. It also displays `NoteShowItem` for the current note. There is a `Link` to `/notebooks` as well as a `Link` to `/tags`. These are contained in the `Sidebar` component.
***
### `/notebooks`
The notebooks page displays the `NotebookIndex` component which renders all the `NotebookIndexItems`. By clicking on a specific note in a notebook, there is a `Link` to `/notes/:id`
***
### `/tags`
The tags page displays the `TagIndex` component which renders all the `TagIndexItems`. Clicking on a `TagIndexItem` `Links` to `/notes/:id` for the first matching note and displays all matching notes as `NoteIndexItems` on the left side of the screen.



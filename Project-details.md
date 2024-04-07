## Project structure

```
..                                      # Parent directory aka repository root
├── instance/                           # Created by flask
│   ├── uploads/                        # Created during init to save `.csv` files
│   │   └── ...                         # `.csv` files
│   └── nlp-table-questioning.sqlite    # sqlite database file
│
├── nlp-table-questioning/              # Project directory
│   ├── ai_model/                       # Contains AI models
│   │   └── tapas_model.py              # Functions to access pre-trained table questioning model using transformers
│   │
│   ├── sqlite/                         # Contains sqlite related code
│   │   ├── sqlite_db.py                # Contains functions for db init, and handling db connection
│   │   ├── sqlite_db_func.py           # Contains sql interface layer for functions that execute on sqlite db
│   │   └── sqlite_schema.sql           # Schema for sqlite db
│   │
│   ├── static/                         # Contains static css or image files
│   │   ├── home/                       # Contains individual css for each of the pages
│   │   │   ├── general-home.css        # Styling for home page when user is not signed in
│   │   │   ├── history.css             # Styling for user history page
│   │   │   └── user-home.css           # Styling for user home page for when user is signed in
│   │   │
│   │   ├── auth.css                    # Styling for all the pages under `auth` template (signup, login, signedin)
│   │   └── base-style.css              # Styling for the template `base.html` which includes navbar
│   │
│   ├── templates/                      # Contains html template files
│   │   ├── auth/                       # Contains individual css for each of the pages
│   │   │   ├── login.html              # Login page html
│   │   │   ├── signedin.html           # For when the user tries to login or signup when already logged in
│   │   │   └── signup.html             # Signup page html
│   │   │
│   │   ├── home/                       # Contains individual css for each of the pages
│   │   │   ├── general-home.html       # Home page when user is not signed in
│   │   │   ├── history.html            # User history page displays all user file and question activity
│   │   │   └── user-home.html          # User home page for when user is signed in
│   │   │
│   │   └── base.html                   # Base html template which includes navbar commonly used
│   │
│   ├── __init__.py                     # inits db, instance dir, registers blueprints for home and auth paths
│   ├── auth.py                         # Contains routes for signup, login, logout and auth functions
│   ├── home.py                         # Contains routes for user home, general home, user history, file and questions handlers.
│   └── README.md                       # Contains setup and running info for the project.
└── ...
```


## Configurations

The path for the upload directory is set in [`home.py#L20`](https://github.com/orangatun/nlp-table-questioning/blob/main/home.py#L20).

The default value is set to `../uploads` which makes `uploads/` dir have the same parent as the project directory.
To deal with multiple users having access to the family tree, the app offers the possibility to manage them in a separate SQL database. Thanks to [SQLAlchemy](https://www.sqlalchemy.org/), this can be a simple SQLite database file or any other supported engine.

The command line interface provides convenient functions to create the database, add, delete, or modify users.

## Defining the path to the database

Using database authentication (the default), the SQLAlchemy user database URI can be defined via the environment variable `GRAMPS_USER_DB_URI`, e.g.:

```bash
export GRAMPS_USER_DB_URI=sqlite:////home/myuser/gramps_users.sqlite
```

## Adding a user

To add a user `new_username` with password `new_password` and create the database if it doesn't exist yet, use
```bash
python3 -m gramps_webapp user ${GRAMPS_USER_DB_URI} \
  add new_username new_password
```
The password will only be stored in salted and hashed form in the database. The options `--fullname` and `--email` can be used to optionally store the user's full name and e-mail address.

## Delete a user

To delete the existing user `new_username`, user 
```bash
python3 -m gramps_webapp user ${GRAMPS_USER_DB_URI} \
  delete new_username
```

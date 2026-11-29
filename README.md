# Store

## PostgreSQL

Start a local PostgreSQL server and ensure your PostgreSQL user can create databases.
By default, the app uses the current system user and the local PostgreSQL socket.
Set `PGHOST`, `PGPORT`, `PGUSER`, and `PGPASSWORD` if your server requires different connection details.

```sh
bundle install
bin/rails db:prepare
bin/rails test
bin/rails server
```

Development and test use separate databases named `store_development` and `store_test`.
Production also uses separate databases for the application, cache, queue, and Action Cable.
Configure PostgreSQL connection credentials securely in the production environment before deploying.

Existing SQLite databases remain in `storage/` and are not automatically imported into PostgreSQL.

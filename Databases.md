# Postgres

## Mac

Ref: [Setting up a PostgreSQL Database on Mac](https://www.sqlshack.com/setting-up-a-postgresql-database-on-mac/)

Ref: [How to install PostgreSQL on a Mac with Homebrew](https://www.moncefbelyamani.com/how-to-install-postgresql-on-a-mac-with-homebrew-and-lunchy/)

```sh
brew install postgresql@17
brew services start postgresql@17
brew services list
```

It shows

```sh
Name          Status  User     File
postgresql@17 started <> ~/Library/LaunchAgents/homebrew.mxcl.postgresql@17.plist
```

To stop:

```sh
$ brew services stop postgresql@17
```

Install pg client:

```sh
brew install libpq

# if using Apple Silicon (M1 or later)
echo 'export PATH="/opt/homebrew/opt/libpq/bin:$PATH"' >> ~/.zshrc

# if using Intel x64
echo 'export PATH="/usr/local/opt/libpq/bin:$PATH"' >> ~/.zshrc
```

Connect to local postgres

```sh
psql postgres
```
```sql
CREATE ROLE newuser WITH LOGIN PASSWORD 'password';
ALTER ROLE newUser CREATEDB;
```

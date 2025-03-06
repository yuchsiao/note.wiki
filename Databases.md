# Postgres

## Mac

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
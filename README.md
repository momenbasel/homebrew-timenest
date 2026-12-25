# TimeNest Homebrew tap

The formula pins a [TimeNest source snapshot](https://github.com/momenbasel/timenest/commit/549e7739fd5a9ccedd13e678e66d9b2cdc6caeef) from December 25, 2026. Its version identifies the snapshot. Docker Compose still uses the upstream `latest` images.

## Set up the CLI

```sh
brew install momenbasel/timenest/timenest
timenest help
timenest version
timenest init
timenest path
```

The first four CLI commands work without Docker. `init` creates a private `.env` file and refuses to overwrite an existing one. Set `BACKUP_PATH` to an absolute, mounted directory and choose a unique `ADMIN_PASSWORD` in that file before starting the server.

Configuration and service state live in `~/.timenest/.env` and `~/.timenest/data/`, outside the versioned Homebrew directory. Backups stay at `BACKUP_PATH`. To use another state directory, export `TIMENEST_HOME` as an absolute path before setup and keep it set for subsequent commands.

## Manage services

Install Docker with the Compose plugin and review [upstream networking requirements](https://github.com/momenbasel/timenest#running-on-a-mac-mini-read-this-first) before starting. The stack uses host networking for Samba and Avahi and mounts the Docker socket in the web service. Use a trusted server and restrict access to the admin interface.

```sh
timenest up
timenest status
timenest logs web
timenest down
```

Use `brew upgrade momenbasel/timenest/timenest` to upgrade the CLI. `timenest update` pulls the service images and recreates the containers.

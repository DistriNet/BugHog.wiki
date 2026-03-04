<<<<<<< HEAD
# `./config/.env`

You can adjust various BugHog configuration settings by creating this file.
Simply copy `./config/.env.example` to `./config/.env` and fill in your desired configuration.

Be sure to:
- comment all unused configuration variables.
- restart BugHog (`./scripts/start.sh`) after every change.


## Using your own MongoDB

By default, BugHog uses a MongoDB container to store data.
This data is persisted in the `./database` folder.

If you prefer storing data in your own MongoDB instance, fill in the following environment variables:
- `BCI_MONGO_HOST`
- `BCI_MONGO_USERNAME`
- `BCI_MONGO_DATABASE`
- `BCI_MONGO_PASSWORD`


## Using binary caching

Caching binaries in between evaluations can save you some bandwidth, since a binary is downloaded at the start of each experiment.
By default, BugHog doesn't cache any binaries.

However, this can be activated by setting `BCI_BINARY_CACHE_LIMIT`.
This variable indicates how many binaries are allowed to be cached in MongoDB.

> [!NOTE]
> Version release binaries are given priority and are never evicted, as they are the most likely to be reused for evaluation.
> Commit or revision binaries, on the other hand, are evicted based on their usage frequency, with the least frequently used binaries being evicted first.


# Using a previous BugHog release

You can run previous release versions of BugHog.


## Pulling pre-built images

Simply run `docker compose up` with the `BUGHOG_VERSION` variable.

For example, for `v2.1.1`:
```bash
BUGHOG_VERSION=v2.1.1 docker compose up
```


## Building images from source

Simply checkout the tagged source code and build BugHog again before running.

For example, checkout version `v2.1.1` like so:

```bash
# Checkout the appropriate tag
git checkout v2.1.1

# Build images
docker compose build
docker compose up -d --force-recreate core nginx
```

> [!NOTE]
> We don't make use of the convenience scripts in `./scripts/` because you might want to checkout a version where these scripts were not yet part of the repository.
=======
# Configuration options

BugHog can be configured using environment variables.
The easiest way is to copy [`config/.env.example`](https://github.com/DistriNet/BugHog/blob/main/config/.env.example) to `config/.env` and edit it there — this file is loaded automatically on startup.


## MongoDB

By default, BugHog spins up its own MongoDB container, which persists data in the [`database/`](https://github.com/DistriNet/BugHog/tree/main/database) folder.
To use an external MongoDB instance instead, set all four of the following variables:

| Variable | Description |
|---|---|
| `BUGHOG_MONGO_HOST` | Hostname or IP address of the MongoDB server |
| `BUGHOG_MONGO_USERNAME` | MongoDB username |
| `BUGHOG_MONGO_PASSWORD` | MongoDB password |
| `BUGHOG_MONGO_DATABASE` | MongoDB database name |

If any of these variables is missing or empty, BugHog falls back to its built-in MongoDB container.


## Other options

| Variable | Default | Description |
|---|---|---|
| `BUGHOG_EXECUTABLE_CACHE_LIMIT` | `0` | Maximum number of executables to keep cached. `0` disables caching. |
| `BUGHOG_EXPERIMENT_TRIES` | `3` | Number of times each experiment is repeated to reduce flakiness. |
| `BUGHOG_GITHUB_TOKEN` | — | GitHub API token (only needs access to public repositories). Used for looking up commit numbers, commit IDs, and release tags. |
| `BUGHOG_SERVICE_API` | `https://api.bughog.distrinet-research.be/` | BugHog service URL for commit number ↔ commit ID conversion and executable search. |


## sudo usage

If your Docker installation requires `sudo`, you may need to pass `HOST_PWD` explicitly:

```bash
sudo HOST_PWD=$PWD ./scripts/start.sh
```
>>>>>>> dev

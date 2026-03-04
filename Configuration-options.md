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

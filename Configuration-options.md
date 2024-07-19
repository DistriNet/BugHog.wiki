# Using your own MongoDB

By default, BugHog uses a MongoDB container to store data.
This data is persisted in the `./database` folder.

If you prefer storing data in your own MongoDB instance, follow these steps:

1. Create a `./config/.env` file from `./config/.env.example` and fill in the missing database values.

2. (Re)start BugHog:

    ```bash
    ./scripts/start.sh
    ```


# Using a previous BugHog release

You can run previous release versions of BugHog.

## Pulling pre-built images

Simply modify the `BUGHOG_VERSION` variable in the `./.env` file accordingly and execute the pull command again before running.

For example, for `v2.1.1` modify the `./.env` file:
```bash
BUGHOG_VERSION=v2.1.1
```

And execute:
```bash
./scripts/pull.sh
./scripts/start.sh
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
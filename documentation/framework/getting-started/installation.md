---
layout: doc
description: Check Windwalker requirements, install the starter project with Composer, run the built-in development server, and understand the project layout.
---

# Requirements and Installation

## Requirements

- PHP 8.4.6 or above, with the `json` extension
- [Composer](https://getcomposer.org/)
- A web server, or the built-in development server

The `windwalker/core` package itself only requires PHP and `ext-json`. Other extensions depend on the packages you use, for example a `pdo_*` extension for the database.

The starter project also builds CSS and JavaScript with Vite, so the following are needed when you use it:

- Node.js 20 or above
- Yarn 4 (via Corepack)

## Install the Starter

The recommended way to begin is the [Windwalker Starter](https://github.com/windwalker-io/starter). It provides a ready-to-run application skeleton with the core package, configuration, routes and a Vite asset build.

```shell
composer create-project windwalker/starter {folder} ^4.0 --remove-vcs
```

Replace `{folder}` with your project directory. After the dependencies are installed, an interactive installer asks for the application name, a secret, and the database settings, then installs the frontend dependencies.

::: tip
Settings are stored in `.env`. To regenerate it later, run `composer env`.
:::

### Non-interactive Install

For CI or scripts, set the installer's answers as environment variables.
The installer skips the question for each variable that has a value. An
empty variable counts as unset.

```shell
STARTER_APP_NAME="My App" \
STARTER_APP_SECRET="change-me" \
STARTER_USE_DATABASE=true \
STARTER_DATABASE_DRIVER=pdo_mysql \
STARTER_DATABASE_HOST=localhost \
STARTER_DATABASE_NAME=my_app \
STARTER_DATABASE_USER=root \
STARTER_DATABASE_PASSWORD="secret" \
composer create-project windwalker/starter my-app ^4.0 \
    --remove-vcs --no-interaction
```

- `STARTER_APP_NAME`: the application name.
- `STARTER_APP_SECRET`: the app secret. A random secret is generated when
  it is empty.
- `STARTER_USE_DATABASE`: a boolean such as `true` or `false`.
- `STARTER_DATABASE_DRIVER`: `pdo_mysql` by default when the install is
  not interactive.
- `STARTER_DATABASE_HOST`, `STARTER_DATABASE_NAME`,
  `STARTER_DATABASE_USER`, and `STARTER_DATABASE_PASSWORD`: the connection
  settings.

::: tip
Pass the secret and the password from your CI secret store instead of
typing them in the shell, so they do not stay in the shell history.
:::

## Run the Application

Start the built-in PHP server from the project root:

```shell
php windwalker server:start
```

Then open `http://localhost:8000`. If the default port is taken, pass `--port`:

```shell
php windwalker server:start --port 8080
```

When deploying to a production server, point the document root to the `www` directory.

## Project Layout

| Directory   | Purpose                                              |
|-------------|------------------------------------------------------|
| `etc`       | Configuration: `app/`, `conf/`, `packages/`, `di/`   |
| `resources` | Assets, languages, migrations and seeders            |
| `routes`    | Route definitions                                    |
| `src`       | Application code                                     |
| `views`     | Templates                                            |
| `www`       | Public web root                                      |

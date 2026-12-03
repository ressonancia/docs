---
sidebar_position: 4
slug: /self-hosted/provision
title: Provision
---

# Provisioning Ressonance with Docker Compose

Provisioning lets you declare, in your `docker-compose.yml`, the admin user and the apps a self-hosted Ressonance should have. Every time the container starts, Ressonance creates them for you if you dont persist the database. No clicking through the dashboard, no copying keys by hand.

This page covers:

- choosing the admin email, name and password;
- declaring your apps in the compose file;
- running Ressonance without a database volume.

# Provision the admin user

On its first start, Ressonance creates(if dont exists) an admin user. By default it is `admin@ressonance.com`, named `Admin User`, with a random password printed in the container logs.

Set these environment variables to choose your own. If not provided the default values will be used:

| Variable | Description | Default |
|----------|-------------|---------|
| `RESSONANCE_PROVISION_USER_NAME` | Admin name | `Admin User` |
| `RESSONANCE_PROVISION_USER_EMAIL` | Admin email, used to log in to the dashboard | `admin@ressonance.com` |
| `RESSONANCE_PROVISION_USER_PASSWORD` | Admin password | A random password, printed in the logs |

```yaml
services:
  ressonance:
    image: ressonancia/ressonance
    restart: always
    ports:
      - "80:80"
      - "8000:8000"
      - "8080:8080"
    environment:
      RESSONANCE_PROVISION_USER_NAME: "Jane Operator"
      RESSONANCE_PROVISION_USER_EMAIL: "jane@example.com"
      RESSONANCE_PROVISION_USER_PASSWORD: "${RESSONANCE_ADMIN_PASSWORD}"
```

Keep the password out of the compose file: `${RESSONANCE_ADMIN_PASSWORD}` is read from your shell or from a `.env` file next to `docker-compose.yml`.

The password follows the same rules as the dashboard sign-up: at least 8 characters, with upper and lower case letters and a number.

When you provide the password, the logs never show it:

```
User: jane@example.com
Password: provided by RESSONANCE_PROVISION_USER_PASSWORD
```

Values from Docker Compose take precedence over the `.env` file inside the image. An empty value is treated as not set, so the default is used.

# Provision apps

Apps are declared in a PHP file that Ressonance reads from `/var/www/app/config/ressonance_default_apps.php`. Each entry is one app:

| Field | Required | Description |
|-------|----------|-------------|
| `app_name` | Yes | Name shown in the dashboard |
| `app_id` | Yes | App ID. Must be unique |
| `app_key` | Yes | App key your clients connect with. Must be unique |
| `app_secret` | Yes | App secret your backend signs requests with |
| `app_language_choice` | No | Language shown in the dashboard, for example `Laravel` |

On every start, Ressonance matches each app by `app_id` and creates it, or updates it to match the file. An app deleted from the dashboard comes back on the next start.

## Defining the apps inside the compose file

With Docker Compose 2.23.1 or newer, you can write the file inline with a `configs` entry. Your whole setup then lives in one file:

```yaml
services:
  ressonance:
    image: ressonancia/ressonance
    restart: always
    ports:
      - "80:80"
      - "8000:8000"
      - "8080:8080"
    environment:
      RESSONANCE_PROVISION_USER_NAME: "Jane Operator"
      RESSONANCE_PROVISION_USER_EMAIL: "jane@example.com"
      RESSONANCE_PROVISION_USER_PASSWORD: "${RESSONANCE_ADMIN_PASSWORD}"
      BILLING_APP_KEY: "${BILLING_APP_KEY}"
      BILLING_APP_SECRET: "${BILLING_APP_SECRET}"
      CHAT_APP_KEY: "${CHAT_APP_KEY}"
      CHAT_APP_SECRET: "${CHAT_APP_SECRET}"
    configs:
      - source: ressonance_apps
        target: /var/www/app/config/ressonance_default_apps.php

configs:
  ressonance_apps:
    content: |
      <?php

      return [
          [
              'app_name' => 'Billing',
              'app_language_choice' => 'Laravel',
              'app_id' => '1000000001',
              'app_key' => env('BILLING_APP_KEY'),
              'app_secret' => env('BILLING_APP_SECRET'),
          ],
          [
              'app_name' => 'Chat',
              'app_id' => '1000000002',
              'app_key' => env('CHAT_APP_KEY'),
              'app_secret' => env('CHAT_APP_SECRET'),
          ],
      ];
```

The keys and secrets are read from environment variables with `env()`, so they can come from a `.env` file or a secrets manager instead of being written in the compose file.

**Note:** Docker Compose replaces `$` inside `content`. If your PHP needs a literal `$`, write `$$`.

## Mounting the apps from a file

If you prefer to keep the apps in their own file, create `ressonance_default_apps.php` next to your `docker-compose.yml`:

```php
<?php

return [
    [
        'app_name' => 'Billing',
        'app_language_choice' => 'Laravel',
        'app_id' => '1000000001',
        'app_key' => env('BILLING_APP_KEY'),
        'app_secret' => env('BILLING_APP_SECRET'),
    ],
];
```

And mount it:

```yaml
services:
  ressonance:
    image: ressonancia/ressonance
    restart: always
    ports:
      - "80:80"
      - "8000:8000"
      - "8080:8080"
    environment:
      RESSONANCE_PROVISION_USER_EMAIL: "jane@example.com"
      RESSONANCE_PROVISION_USER_PASSWORD: "${RESSONANCE_ADMIN_PASSWORD}"
      BILLING_APP_KEY: "${BILLING_APP_KEY}"
      BILLING_APP_SECRET: "${BILLING_APP_SECRET}"
    volumes:
      - ./ressonance_default_apps.php:/var/www/app/config/ressonance_default_apps.php:ro
```

The apps are installed into the admin user's organization. The logs confirm how many were installed:

```
Default apps installed: 2.
```

# Running without a database volume

The [Perssist Configuration](./perssist-configurations.md) page shows how to keep the SQLite database in a volume, so data survives a restart.

When you provision both the admin user and the apps, you can skip that volume. Each new container builds the same database from the same compose file:

- the admin user has the same email and password;
- every app has the same ID, key and secret;
- your backends and clients keep connecting with the credentials they already have.

The container becomes disposable: `docker compose down && docker compose up -d` brings back the same Ressonance, ready to accept connections.

Be aware of what a fresh database does not keep:

- anything created in the dashboard, such as other users or apps not listed in your file;
- dashboard sessions, so you log in again after the container is recreated;
- history such as metrics.

If you need those, keep the [database volume](./perssist-configurations.md) or [store data on MySQL](./storing-data-on-mysql.md). Provisioning works with both: the apps are re-applied on every start, and the admin user is only created when its email does not exist yet.

**Set a password.** Without `RESSONANCE_PROVISION_USER_PASSWORD`, a new random password is generated every time the database is created.

# Troubleshooting

**`Invalid provision user configuration:`** in the logs means the email is not valid or the password is too weak. Nothing is created and the WebSocket server does not start, even though the dashboard may load. The next lines tell you which value to change. Fix it and recreate the container.

**`Invalid default apps configuration:`** means an app is missing a required field, or two apps share an `app_id` or `app_key`. A common cause is an environment variable used by `env()` that is not set. No app is installed until the file is valid, but the rest of Ressonance starts normally.

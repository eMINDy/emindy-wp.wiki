# Environment & Local Setup

This page explains how to run the eMINDy WordPress environment locally and how we interact with it during development.

---

## Overview

The project runs on a local WordPress stack (Docker) and uses **WP-CLI** via an alias called `wpdc`.  
The main goal is to:

- Keep local setup reproducible
- Avoid committing WordPress core files
- Track only the **child theme** and **core plugin** in git

---

## Prerequisites

You should have:

- Docker and Docker Compose installed
- Git
- A code editor (VS Code recommended)
- PHP tooling only if you want to run `php -l` locally (optional)

---

## Starting the local environment

1. Clone the repository:

   ```bash
   git clone <your-remote-url> emindy-wp
   cd emindy-wp

Start the Docker stack (example):

docker compose up -d


Once the containers are running, the site should be available at:

Frontend: http://127.0.0.1:8080

(Adjust the host/port if your Docker setup uses different values.)

WP-CLI alias: wpdc

We use an alias called wpdc for WP-CLI commands inside the Docker container.
Examples:

wpdc plugin list
wpdc theme list
wpdc post list --post_type=em_exercise


Under the hood, wpdc should map to something like:

docker compose run --rm wp-cli wp --path=/var/www/html "$@"


Note: The exact definition of wpdc may live in a local shell script or alias file.
Make sure your local environment has wpdc configured before running commands.

WordPress login

After the first bootstrap (depending on your Docker images/scripts), you will have a local WordPress admin user.
Check the project’s root README or your Docker configuration for the default credentials (e.g. admin / password).

File paths that matter

Inside this repository we only care about:

wp-content/themes/emindy/ – the child theme

wp-content/plugins/emindy-core/ – the core plugin

Everything else is considered environment or vendor code and should not be committed.

Common commands

Flush rewrite rules (after CPT or route changes):

wpdc rewrite flush --hard


Check PHP syntax:

php -l wp-content/plugins/emindy-core/emindy-core.php
php -l wp-content/themes/emindy/style.css


Reset opcache (if enabled):

wpdc --skip-plugins eval "if ( function_exists('opcache_reset') ) { opcache_reset(); echo 'OK'; }"

Next steps

Learn how content is structured:
→ Architecture & Data Model

Learn what the plugin and theme do:
→ eMINDy Core Plugin

→ eMINDy Child Theme
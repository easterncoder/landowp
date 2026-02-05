# LandoWP

Bootstrap and manage a Lando-based WordPress development environment for plugin work in the current directory.

## Requirements
- Lando (WordPress recipe includes WP-CLI).
- Docker (required by Lando and must be running).
- Bash (script uses `set -euo pipefail`).
- Internet access (WordPress is downloaded during `build`).

## Installation
- Make the script executable and run it directly from this repo.
- Optional: place `landowp` somewhere on your `PATH` to run it globally.

Example:
```bash
chmod +x landowp
./landowp build
```

## Usage
```bash
landowp build [app-name]
landowp purge
landowp [lando-args]
landowp --help
landowp --version
```

### Commands
- `build [app-name]`: Creates `.landowp/`, writes Lando + WP-CLI configs if missing, starts Lando, force-downloads WordPress core, and installs WordPress only if not already installed.
- `purge`: Destroys the Lando app (if present) and removes `.landowp/` after confirmation.
- `[lando-args]`: If `.landowp/.lando.yml` exists, forwards arguments to `lando`. With no args, runs `lando start`.

## What `build` Creates
- `.landowp/.lando.yml` using the WordPress recipe (only if missing).
- `.landowp/wp-cli.yml` with site defaults (only if missing).
  
`build` will not overwrite `wp-config.php` or reset the database. It will re-download WordPress core files with `--force`.

Key defaults:
- PHP `8.4`, MariaDB `11.4`, Xdebug enabled.
- App URL: `https://{app-name}.lndo.site`.
- Admin user: `admin` / `password` (change immediately for real use).
- Plugin is mounted read-only at `/app/wp/wp-content/plugins/{app-name}`.

## App Name Rules
If `app-name` is omitted, it is inferred from the current directory name and sanitized to lowercase with dashes. Explicit app names are also sanitized; the script will note if the name changes.

## Notes
- This is intended for local development only.
- `purge` will remove the `.landowp/` directory and destroy the Lando app.

## Disclaimer
Provided "as is" without warranty of any kind. Use at your own risk. Not intended for production hosting.

## Author
[Mike Lopez](https://mikelopez.com/) | <e@mikelopez.com>


## License
GPL-2.0. See `LICENSE`.

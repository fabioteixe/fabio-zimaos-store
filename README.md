# Fabio ZimaOS Store

Personal ZimaOS v2 app store.

## Apps

- **Plekt** — packaged at upstream release 2.5.0.

## Build and publish

GitHub Actions builds the ZimaOS v2 store into `dist/` and publishes it to the `gh-pages` branch after pushes to `main`. Pull requests run the build without publishing.

## Data safety

Plekt uses the persistent bind mount `/DATA/plekt:/data`. Do not delete or replace the host data directory when updating or reinstalling the app.

Credentials are deliberately not committed to this repository. Configure the administrator password securely in the app's supported configuration.

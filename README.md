# Fabio ZimaOS Store

Personal ZimaOS v2 app store.

## Apps

- **Plekt** — packaged at upstream release 2.5.0.
- **Jellyfin** — isolated starter instance.
- **Seerr** — isolated starter instance.
- **Sonarr** — isolated starter instance.
- **Radarr** — isolated starter instance.
- **Prowlarr** — isolated starter instance.
- **Bazarr** — isolated starter instance.
- **Uptime Kuma** — isolated Uptime Kuma 2 starter instance.

## First-phase safety model

The seven new packages are deliberately standalone templates. They do not reuse, mount, stop, rename, or connect to any existing containers, networks, configuration directories, media folders, or download folders on the host.

- Container names use the `fabio-store-` prefix to avoid colliding with existing service names.
- Host ports are intentionally different from the applications' usual defaults: Jellyfin 18096, Seerr 15055, Sonarr 18989, Radarr 17878, Prowlarr 19696, Bazarr 16767, and Uptime Kuma 13001.
- Persistent configuration is stored under `/DATA/AppData/FabioStore/<App>/`, separate from existing app data.
- No media or downloads paths are mounted. The apps are not pre-wired to one another or to the existing media stack.
- These are installable parallel instances. Do not install them on a host where you do not want duplicate instances. Adding them to this catalogue does not change any running container.
- Host-port availability has not been probed on the target ZimaOS machine; check before installing any package.
- The package version `1.0.0` tracks this store recipe, not the upstream application's release number. Images use stable upstream tags where provided.

Jellyfin's optional hardware transcoding and media mounts must be configured separately after installation. Seerr's config directory is initialized with UID/GID 1000 to match its official container user.

## Build and publish

GitHub Actions builds the ZimaOS v2 store into `dist/` and publishes it to the `gh-pages` branch after pushes to `main`. Pull requests run the build without publishing.

## Data safety

Plekt uses the persistent bind mount `/DATA/plekt:/data`. Do not delete or replace the host data directory when updating or reinstalling the app.

Credentials are deliberately not committed to this repository. Configure administrator passwords securely in each app's supported configuration.

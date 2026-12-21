# docker

Docker for [flint](https://flint-editor.github.io/flint): containers, images, volumes, Docker
contexts and Colima, and Docker Hub's official images, from a view in the panel bar, with a log of
every command it runs.

## Features

- **Sidebar** (the Docker icon in the panel bar, under Git): the current Docker context and its
  Colima profile (start and stop it), then rows that open each page in one editor tab.
- **Containers**: running and stopped containers, grouped by Compose project; start, stop,
  restart, delete, a shell inside (`docker exec`) and its logs in a terminal tab; a container's
  environment, ports, mounts, logs and `docker inspect`; a Compose project's containers started,
  stopped, restarted or taken down together. Deleting asks first.
- **Images**: each image's architecture, age and size; delete; prune.
- **Volumes**: list, inspect and delete (asks first: the data goes for good).
- **Docker Hub**: the official images, search, a repository's tags, and **pull** in a terminal tab.
- **Docker contexts and Colima**: switch the Docker context (**Docker: Switch Context**), start and
  stop Colima profiles.
- **Command log**: every `docker` and `colima` command the extension causes, with its status and
  time, in the **Docker Log** panel and in a file (**Docker: Show Command Log**, **Docker: Open
  Command Log File**).

Commands (command palette): Docker: Containers, Images, Volumes, Refresh, Switch Context, Search
Docker Hub, Show Command Log, Open Command Log File.

## Requirements

- flint with extension views (picture views in the panel bar and editor tabs; extension protocol
  1.1 and later).
- The `docker` CLI on your `PATH`, talking to a running engine (Docker Desktop, Colima, or a Linux
  Docker engine). `colima` and `limactl` are used when present.
- macOS on Apple silicon or Linux x86-64 (the targets the manifest names).

What it asks for (`[needs]`): read access to your home folder (the Docker and Colima config),
network (Docker Hub's API), terminal tabs (exec, logs, pull, Colima start and stop run there, as
you), and running `docker`, `colima` and `limactl`.

## Install in flint

1. Click the **extensions button** in flint's title bar (or open the Extensions page from the command
   palette).
2. Choose **Install from GitHub…** and enter `flint-editor/docker` (the repository URL
   `https://github.com/flint-editor/docker` works too; `flint-editor/docker@vX.Y.Z` pins a version).
3. flint downloads the latest release's archive for your system, checks it against the release's
   `sha256sums.txt`, shows the version and what the extension asks to do, and asks. Click
   **Add extension**.

Or find it under **Browse** on the Extensions page: it is listed in the
[flint-editor/extensions](https://github.com/flint-editor/extensions) index. Without network access,
download `docker-TARGET.tar.gz` for your system (`linux-x86_64`, `macos-arm64` or `windows-x64`) from
the [latest release](https://github.com/flint-editor/docker/releases/latest) and use **Install from
archive…**.

It is installed into `~/.config/flint/extensions/flint-editor/docker/` (`%APPDATA%\flint\extensions\flint-editor\docker\`
on Windows). **Remove** on its page uninstalls it.

## Updates

flint checks for extension updates once a day. A version listed in the
[flint-editor/extensions](https://github.com/flint-editor/extensions) index is installed by itself
when it asks for no more access than the installed one; otherwise its page offers **Update**.
Releasing a new version here is enough: the index picks it up within the hour (see Releasing).

## Build from source

Needs Go 1.25.

```sh
go vet ./... && go test ./...
go build -o bin/docker-macos-arm64 .     # or bin/docker-linux-x86_64 on Linux
tests/check.sh                           # the protocol's conformance checker
```

To try a local build, lay it out as flint installs it (`sh tests/layout.sh DIR`, then put the
program in `DIR/bin/`) and use **Install from folder…** on the Extensions page, or **Link a folder…**
for development (rebuild, then Restart the extension).

## License

MIT, see [LICENSE](LICENSE).

## Releasing

1. Raise `version` in `extension.ini` (for example `version = 1.2.3`) and commit it to `main`.
2. Tag that commit with the same version and push the tag:

   ```sh
   git tag v1.2.3
   git push origin v1.2.3
   ```

The release workflow (`.github/workflows/release.yml`) runs the tests, cross-compiles the program
(`CGO_ENABLED=0`, `GOOS/GOARCH` linux/amd64, darwin/arm64, windows/amd64) for each target the
manifest's `run.TARGET` names, puts it at that path, packs each target's folder as
`docker-TARGET.tar.gz` (the extension's files at the top level, no links) and publishes them with
`sha256sums.txt` and a build attestation. The workflow fails when the tag is not `v` + the manifest's `version`.

Within the hour the [flint-editor/extensions](https://github.com/flint-editor/extensions) index's
`bump` workflow pins the new release (its tag, commit and archive digests) and publishes a new
index, and every flint that has the extension installed updates to it on its next daily check.

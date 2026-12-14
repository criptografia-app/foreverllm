# Alpine package mirror (subset)

Signed official `APKINDEX.tar.gz` for Alpine v3.24 main + community (aarch64), plus a curated
subset of packages and all their dependencies (including install_if), copied unchanged from
dl-cdn.alpinelinux.org. apk verifies the index signature and each package checksum as usual.

The in-browser Linux reaches this folder through unkernel's `fetchRoutes`: plain HTTP to
`dl-cdn.alpinelinux.org` is answered with `fetch()` from here, so no proxy server is needed.

Top-level packages: python3, nodejs, git, jq, curl, sqlite, lua5.4, bash, vim, nano, htop, tree,
file, figlet, bc, make, ncdu, fastfetch, tcc (+ tcc-libs-static, musl-dev).
Packages keep their own licenses (see each package's metadata in APKINDEX).

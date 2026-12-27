# crawl-flake

Builds [Dungeon Crawl Stone Soup](https://crawl.develz.org/) from upstream
trunk (`crawl/crawl` `master`) with Nix. The source is a pinned flake
input (`inputs.crawl`), not vendored here. `nix/package.nix` is
adapted from nixpkgs' `crawl` package (`pkgs/by-name/cr/crawl`):
same patches and build, for trunk instead of a pinned release.

## Build and run

```sh
nix build            # tiles build (default)
nix build .#crawl    # console build
nix run              # tiles
nix run .#crawl      # console
```

Outputs: `.#crawl`, `.#crawl-tiles` (also `.#default`).

## Update upstream

```sh
nix flake update crawl
nix build
```

Bump `base` in `flake.nix` when the latest
`git describe --abbrev=0` tag on upstream `master` moves; the rest of
the version string is the locked upstream rev from `flake.lock`.

## Notes

- System libraries only: the build removes `contrib/` and links
  nixpkgs lua/sqlite/SDL2/etc., so upstream's contrib git submodules
  are not needed.
- Builds go through ccache when a writable cache dir is available
  (`/var/cache/ccache` bind-mounted into the sandbox, else
  `~/.cache/ccache`); otherwise they compile without it.
- Linux on `x86_64` and `aarch64`.

# vaw Wiki

This repository contains the Markdown guides from the `docs/` directory of [vaw](https://github.com/aancw/vaw), plus `vaw.yaml` for site settings. It is the source for the vaw documentation site. Cloudflare Pages builds the site; generated files such as `dist/` are not committed here.

## Cloudflare Pages settings

Use these values in the Pages setup form:

| Setting | Value |
| --- | --- |
| Project name | `vaw-wiki` |
| Production branch | `main` |
| Framework preset | `None` |
| Build command | `go run github.com/aancw/vaw@latest` |
| Build output directory | `dist` |
| Root directory | Leave blank or `/` |

Set the Pages build system to v3 or set `GO_VERSION` to `1.24.3`. The build uses Go 1.24 or newer. Add `GOPROXY=direct` in the Pages build environment so `@latest` resolves directly from the vaw GitHub repository. When vaw publishes a stable release, the command can be pinned to a release such as `go run github.com/aancw/vaw@v0.1.0`.

The content under `content/` is copied from vaw's Markdown guides. Each page has `publish: true` frontmatter so vaw's explicit publishing mode includes it. The bare command builds from the vault, output, and site settings in `vaw.yaml`. Review the output and build logs after connecting the repository. This setup has not yet been deployed from Cloudflare Pages.

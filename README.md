# vaw Wiki

The vaw documentation is live at [vaw.petruknisme.com](https://vaw.petruknisme.com/). This repository contains its Markdown source and `vaw.yaml`; Cloudflare Pages builds the site. Generated files such as `dist/` are not committed here.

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

Use a Pages build image with Go 1.24 or newer. The command reads the site title, content directory, and output directory from `vaw.yaml`; no extra environment variables are needed. Go module metadata can take a little time to reflect a newly pushed vaw commit. If a build downloads an older pseudo-version immediately after an update, retry after the metadata refreshes. When vaw publishes a stable release, the command can be pinned to a release such as `go run github.com/aancw/vaw@v0.1.0`.

The content under `content/` is the site source. Each page has `publish: true` frontmatter so vaw's explicit publishing mode includes it. The bare command builds from the vault, output, and site settings in `vaw.yaml`. This configuration has been deployed and verified on Cloudflare Pages.

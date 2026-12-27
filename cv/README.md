# CV

Static CV landing, generated using [hugo][hugo] and deployed to Cloudflare Pages.

## Requirements

- Linux (`amd64` or `arm64`)
- `make`, `curl`, `tar`, `unzip`

Hugo and headless Chrome binaries are downloaded automatically into `./bin` on first run.

## Usage

```bash
make start # local server with live-reload at http://127.0.0.1:1313/
make build # production build into ./public (use RELATIVEURLS=false for prod)
make clean # remove ./bin, ./public, ./tmp and other
```

## Notes

- Content lives in `content/` (`.md` + `.ru.md`), structured data in `data/*.yaml`, translations in `i18n/*.yaml`.
- Project star counts are fetched from the GitHub API at build time; set `GITHUB_TOKEN` to avoid rate limits.

[hugo]:https://gohugo.io/

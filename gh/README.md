# `gh.tarampamp.am` - short links + Go vanity import paths

Turns short names under `gh.tarampamp.am/<repo>` into GitHub repos owned by `<owner>` (owner is pinned via `BASE_URL`).
Does two jobs at once:

- Short links you can actually share - `https://gh.tarampamp.am/<repo>` instead of the long
  `https://github.com/<owner>/<repo>`, and it unfurls with a nice preview card
- Go vanity import paths, so `go get gh.tarampamp.am/<repo>` just works

Runs on Cloudflare Pages (advanced mode, one `_worker.js`). No build step, no deps.

## How it works

Whatever you ask for, it answers `200` with an HTML page carrying:

- `go-import` / `go-source` meta so `go get` knows which GitHub repo to pull
- `og:` / `twitter:` meta with a socialify.git.ci cover, so links look good when pasted
- `http-equiv=refresh` + the GitHub logo, so a human in a browser gets bounced to the repo

Net result - `https://gh.tarampamp.am/<repo>` opens the repo (with a preview card), and
`go get gh.tarampamp.am/<repo>/vN` pulls the module. Same URL, both worlds.

## Link pattern

Repo URL is always `BASE_URL + /<first-segment>`. What ends up in the import prefix depends on the shape of the path
(`<repo>` = first segment, `vN` = major version, `<subdir>` / `<pkg>` = anything deeper):

| request path          | go-import prefix              | repo root                                      |
|-----------------------|-------------------------------|------------------------------------------------|
| `/<repo>`             | `gh.tarampamp.am/<repo>`      | `<BASE_URL>/<repo>`                            |
| `/<repo>/vN`          | `gh.tarampamp.am/<repo>/vN`   | `<BASE_URL>/<repo>` (vN stripped from the URL) |
| `/<repo>/<subdir>...` | `gh.tarampamp.am/<repo>`      | `<BASE_URL>/<repo>` (go digs out the subdir)  |
| `/<repo>/vN/<pkg>...` | `gh.tarampamp.am/<repo>`      | `<BASE_URL>/<repo>`                            |

The rule in `redirect()` (`_worker.js`) - keep the whole path for a single segment or `<repo>/vN`, otherwise just take
the first segment as the repo root. `vN` gets cut from the repo URL but stays in the import prefix.

## Cloudflare setup (none of this lives in git)

Workers & Pages project `gh-tarampamp-am`:

- Variables: `BASE_URL=https://github.com/tarampampam`, `BRANCH_NAME=master`
- Compatibility date `2023-01-31`, placement default
- Custom domain `gh.tarampamp.am`

Cache Rule (Domain -> Caching -> Cache Rules), matching `http.host eq "gh.tarampamp.am"`:

- Eligible for cache, edge TTL = 1 day, ignore the origin `Cache-Control`
- Ignore query string + sort query string, so `?go-get=1` and the bare URL hit the same cache key

The `Cache-Control: max-age=14400` (4h) you see is just the zone default for browsers; the worker sets no cache
headers of its own.

> [!WARNING]
> **Heads up**: after you touch the worker or the variables, the edge cache still serves the old shit for up to a day.
> Purge the cache (or the specific URLs) if you want it live now.

## Publishing modules (don't trip here)

- Major version v2+ - the `module` line in `go.mod` on the tagged commit MUST end with `/vN`
  (e.g. `module gh.tarampamp.am/<repo>/vN`). Skip it and `go get .../vN` blows up with
  `go.mod has non-.../vN module path`.
- Module sitting in a subdirectory - tag it `<subdir>/vX.Y.Z`. The worker points go at the repo root and go figures
  out the subdir from the tag prefix.

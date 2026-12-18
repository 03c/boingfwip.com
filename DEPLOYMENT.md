# Deployment — boingfwip.com

How to verify that merged work is live. The site is a static one-pager —
`index.html`, no build step — published to GitHub Pages by
`.github/workflows/deploy.yml`. There are no write flows anywhere: every check
in this document is read-only.

## Where this runs

**Live target: `http://boingfwip.com/`** (the apex domain). The repo's GitHub
Pages settings serve the site on the custom domain `boingfwip.com` (Pages API:
`cname: boingfwip.com`, `html_url: http://boingfwip.com/`,
`build_type: workflow`, `https_enforced: false`).

Verified by actual request from the fleet dev host on **2026-12-18** (that host
has no `boingfwip.com` entry in `/etc/hosts`, so the requests below reached the
public site, not a local resolver):

| URL | Observed result |
| --- | --- |
| `http://boingfwip.com/` | HTTP 200; body byte-identical to the repo's `index.html` on `main` at check time (commit `7d4c564caeb7c3d11a9e2c010900b6ad6c0d5d97`) |
| `https://boingfwip.com/` | HTTP 200 — TLS works at the edge even though HTTPS is not enforced in Pages settings |
| `https://03c.github.io/boingfwip.com/` | HTTP 301 → `http://boingfwip.com/`; the canonical GitHub Pages URL redirects to the custom domain |

DNS facts (also verified by request on 2026-12-18, including via Cloudflare's
public resolver at `1.1.1.1` to rule out local split-DNS):

- The apex `boingfwip.com` resolves to Cloudflare edge IPs
  (`104.21.95.100`, `172.67.144.70`) — traffic passes through a CDN/proxy in
  front of the GitHub Pages origin.
- **Any subdomain** `*.boingfwip.com` is a public wildcard DNS record pointing
  at `127.0.0.1` (confirmed with an external resolver for a random probe
  subdomain). That is the local-dev mechanism the page itself describes: a
  wildcard subdomain resolves to *whichever machine resolves it*, **not** to
  the site. The deployed site is the apex only.

Caveats:

- Do **not** smoke-test a `*.boingfwip.com` subdomain: by design it hits your
  own loopback and will fail to connect. That is not a deploy failure.
- Because the apex sits behind a CDN edge, a just-deployed change may take a
  moment to appear. See *Propagation* below.

## Confirming a deploy for a given merge SHA

The **Deploy to GitHub Pages** workflow (`.github/workflows/deploy.yml`) runs
on every push to `main` and on manual `workflow_dispatch`. It uploads the repo
root (`path: .`) as the Pages artifact; the workflow authenticates with GitHub
OIDC (`id-token: write`) and there are no repository secrets.

Find the run for merge SHA `<sha>`:

```sh
# The -c filter matches the run's head_sha exactly — it needs the FULL
# 40-character SHA. A short SHA (e.g. 7d4c564) silently returns [].
sha=$(git rev-parse <merge-commit>)
# (for a merged PR instead: gh pr view <n> --json mergeCommit --jq .mergeCommit.oid)

gh run list -R 03c/boingfwip.com --workflow deploy.yml -c "$sha" \
  --json databaseId,headSha,conclusion,displayTitle
```

**Short-SHA caveat:** `gh run list -c` does *no* prefix matching, so passing a
short SHA returns an empty list even when a deploy ran — never conclude "no
deploy ran" from `-c <short-sha>`; expand to the full 40 characters first.
`--workflow deploy.yml` restricts the query to the deploy workflow, so
unrelated workflows that happen to run on the same SHA cannot pollute the
result.

Or list recent deploy runs and match the `headSha`:

```sh
gh run list -R 03c/boingfwip.com --workflow deploy.yml --limit 20 \
  --json databaseId,headSha,conclusion,displayTitle
```

- `conclusion: "success"` → the Pages artifact for that SHA is live.
- `queued` / `in_progress` → not deployed yet; wait for completion before
  smoke-testing.
- Concurrency: all runs share the group `pages` with
  `cancel-in-progress: false`, so concurrent pushes queue — a newer push never
  cancels an in-flight deploy.

These `gh` queries need an authenticated GitHub account with read access to the
repo (see *Authentication*).

### Propagation

After the run succeeds, poll the live URL until the change is visible, e.g.:

```sh
curl -sS http://boingfwip.com/ | grep -o '<title>[^<]*</title>'
# repeat every ~10–30 s until the expected content shows up
```

If the run succeeded but old content persists for more than a few minutes, the
CDN edge is likely caching the response; keep polling. The edge TTL is not
documented in this repo — if it never clears, ask @03c.

## Smoke checks (all read-only)

Every step below is an unauthenticated GET against the public site. The site
has no write flow, no login, no API — **nothing in this section mutates
state**.

1. **Reachability** — expect `200` *(read-only)*:

   ```sh
   curl -sS -o /dev/null -w '%{http_code}\n' http://boingfwip.com/
   ```

2. **Correct page served** — expect
   `<title>boingfwip.com — Local Dev Domain</title>` *(read-only)*:

   ```sh
   curl -sS http://boingfwip.com/ | grep -o '<title>[^<]*</title>'
   ```

3. **Key content sections present** *(read-only)*:

   ```sh
   live=$(mktemp)
   curl -sS http://boingfwip.com/ -o "$live"
   grep -q 'class="dns-table"' "$live" && echo 'DNS table: present'
   grep -q 'Quick example' "$live"     && echo 'Quick start: present'
   grep -q '127.0.0.1' "$live"         && echo 'Wildcard explanation: present'
   rm -f "$live"
   ```

   Expected: all three lines print.

4. **Byte-level freshness (strongest check)** — from a checkout of the merged
   commit, the live page should be identical to the repo's `index.html`
   *(read-only)*:

   ```sh
   diff <(curl -sS http://boingfwip.com/) index.html && echo IDENTICAL
   ```

5. **Third-party embeds are not a smoke failure.** The page loads Tinylytics
   analytics and a YouTube embed from third-party hosts. If those fail
   (blocked, slow, removed upstream), the smoke check still **passes** — only
   checks 1–4 above are deploy verification.

## Authentication

- **Verifying the live site: no credentials needed.** The site is public and
  every smoke check is an unauthenticated GET.
- **Deploy-run queries (SHA confirmation)** use the GitHub CLI and need an
  authenticated account with read access to the repo — provided by the
  operator's own environment (`gh auth login`, or a `GH_TOKEN` environment
  variable). Never committed, never hardcoded.
- **The deploy itself** authenticates with GitHub OIDC (the workflow requests
  `id-token: write`); credentials are short-lived and issued by GitHub. **No
  secrets are committed to this repo, and none should ever be added.**

## What gets deployed

`.github/workflows/deploy.yml` uploads the **entire repo root** (`path: .`) as
the Pages artifact via `actions/upload-pages-artifact@v3`, which excludes
`.git/` and `.github/` from the artifact. Everything else at the root is
published as-is (currently `index.html`, `README.md`, and this file). There is
no build step; `index.html` is served unchanged.

Verified by request on 2026-12-18: `/README.md` and `/index.html` → HTTP 200;
`/.github/workflows/deploy.yml` → HTTP 404 — the `.github/` directory is
**not** published.
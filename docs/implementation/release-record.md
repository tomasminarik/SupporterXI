# Release record — 11 December 2026

**Result:** The MVP-01 to MVP-15 release checks pass on supporterxi.com. Launch is complete. The user waived the alternate-account OAuth drill on 10 October 2026, so it is not recorded as passed. The automated identity rejection tests still run and pass.

Checks ran from a GitHub Actions cloud runner between 12:02 and 12:15 UTC on 11 December 2026. Nothing was signed in, and no content, settings or credentials changed. The runner has no access to Vercel or to the administrator's GitHub account. Those checks rely on GitHub deployment status, the content history and the earlier records listed under "Not repeated in this run".

## What was live

- `main` was `939afec` (the npm audit bump, #52). GitHub Actions "Local MVP checks" passed on it (run `48568012582`). The Production deployment for `939afec` reported `success` at `2026-12-10T14:28:45Z` (`supporterxi-gs8clacd3-tomo-57ca.vercel.app`).
- `GET https://supporterxi.com/api/featured-fixture` returned 200 with `no-store`. Its `contentRevision` was `c02fff06eb175d1deefd7b72cd95f32145e3a7ec33f95aabb96c7a3223a6889a`, the same as `content/shared.json` on `main` hashed the way the server hashes it. All 36 public player IDs and names matched `main`. Three players were marked unavailable.
- Featured fixture: Crystal Palace FC away, Premier League Matchday 15, kickoff `2026-12-13T19:00:00Z`, provider ID 560683, no overrides, `locked: false`. `nextRefreshAt` was `19:15:00Z`, which is kickoff plus 15 minutes, matching the lock rule. This is an observation at check time, not a fixed expectation.
- Content history: daily imports at 06:09 UTC created commits on 16, 20 and 24 November and 1 December. A backoffice availability publication (`a3af3de`) followed at 12:39 UTC on 1 December. No-change imports correctly create no commit. This shows the scheduled import and the content token both worked after the 7 November renewal date.

## Domain and HTTP

| Check | Result |
| --- | --- |
| `https://supporterxi.com/` | 200, served by Vercel, HSTS `max-age=63072000` |
| `https://www.supporterxi.com/` | 308 → `https://supporterxi.com/` |
| `http://supporterxi.com/` | 308 → `https://supporterxi.com/` |
| Home page metadata | `robots: index, follow`, canonical `https://supporterxi.com`, builder description |
| `/robots.txt` | Allows `/`. Disallows `/api/`, `/dev/` and `/sxi/`. Host and sitemap are on supporterxi.com. `/gaffer` and `/gameplan` are reachable but send `X-Robots-Tag: noindex, nofollow`, as `src/app/robots.ts` intends. |
| `/sitemap.xml` | Lists only `https://supporterxi.com` |
| `supporterxi.vercel.app` | 200 with `X-Robots-Tag: noindex, nofollow` |
| `/privacy` | 200 |

## Contract results

| ID | Evidence in this run | Result |
| --- | --- | --- |
| MVP-01 | `catalogues:check`, `content:check` and `tests/unit/catalogues.test.ts` in the local run | Pass |
| MVP-02 | Live (no mocks), at 320, 390, 768 and 1440 px: the builder opened on the real fixture with 11 empty positions and no pill. Eleven available players were placed by click and tap. The local browser suite also passed. | Pass |
| MVP-03, 04, 05 | Unit tests and the workbench browser suite (move, swap, replace, clear, formation change, roles) | Pass |
| MVP-06 | Live: the XI was restored after a reload ("Restored from this browser."). The only storage key was `starting-xi:working:v1`. The local memory specs (corrupt, version and quota cases) also passed. | Pass |
| MVP-07 | Live `nextRefreshAt` is kickoff plus 15 minutes. `fixtures`/`lock` unit and browser tests also passed. | Pass |
| MVP-08 | Live at all four widths: Square 1080×1080, Portrait 1080×1920 and Landscape 1920×1080, valid PNGs, named `supporter-xi-v-crystal-palace-fc-<size>.png`. The portrait image was inspected: no roles, crests, kits or photographs. The user's phone checks on 9 October 2026 stand. | Pass |
| MVP-09 | Live anonymous requests: `GET`/`POST /api/admin/content`, `POST /api/admin/import` and `GET /api/admin/publish` returned 401 "Sign in as the administrator." `/api/cron/fixtures` with no token and with a wrong bearer returned 401. Login redirects to GitHub with PKCE (`S256`), `allow_signup=false` and the supporterxi.com callback. 20 live JS chunks from `/` and `/gaffer` contained no GitHub token, cron secret, provider token or client secret. Admin unit and security tests passed locally. | Pass (alternate-account drill waived) |
| MVP-10 | Admin unit/integration and `admin-preview` browser tests passed. Real backoffice publication on 1 December 2026 (`a3af3de`). | Pass |
| MVP-11 | `fixture-import` tests with recorded provider data passed. The live fixture keeps a stable provider mapping. | Pass |
| MVP-12 | The `publication` tests passed. Live digest = `main` digest on a successful Production deployment. The live rollback and failure drills from 9 October stand. | Pass |
| MVP-13 | Live axe (WCAG 2.0/2.1/2.2 A and AA) on the builder and the share dialog found no violations at four widths, with no horizontal overflow and no page errors. The local keyboard, focus and axe checks passed. The manual screen-reader pass is optional (user decision, 9 October 2026). | Pass |
| MVP-14 | Live: `/login`, `/community`, `/archive`, `/fixtures`, `/lineups/example`, `/admin`, `/dev/workbench`, `/dev/admin` and `/dev/error` return 404. The whole journey made requests to supporterxi.com only, with no POST outside analytics, no cookies and no player name in any URL or body. | Pass |
| MVP-14, usage tracking | See the analytics review below. | Pass |
| MVP-15 | Import and cron tests passed locally. Live cron rejects missing and invalid credentials. Scheduled imports keep committing at 06:09 UTC (history above). | Pass |

## Analytics review (live)

PostHog drops events from a headless browser's user agent. The first run therefore sent nothing except the web-vitals script fetch. To see real traffic, the review ran three times in a desktop Chromium that presented an ordinary Chrome user agent. The runs placed players and downloaded the square image. **These three runs sent real events to project 301323**, about 12 events around 12:10 UTC on 11 December 2026.

- Every request went to `https://supporterxi.com/sxi/` (gzip batches to `/sxi/e/`) with no `Cookie` or `Authorization` header.
- Events sent: `$pageview`, `$web_vitals`, `lineup_started`, `lineup_completed`, `share_opened` (`fixture`) and `share_image_saved` (`fixture`, `size: square`, `method: download`), each with `site: supporterxi` and the cookieless `distinct_id`.
- The decompressed bodies held no player name, shirt number, formation, role or slot.
- No cookies, and no local or session storage besides the lineup key.
- Opening `/gaffer` afterwards sent nothing.

Checking that the events arrived in project 301323 and not in `Portfolio` needs the PostHog dashboard and was not done here.

## Local suite on the same commit

`npm ci`, then `npm run check` on Node 22.23.5: lint, TypeScript, catalogue and content parity, 153 unit/integration tests in 13 files, production build, 120 production browser checks, and 49 workbench/admin browser checks (7 skipped by viewport design: touch-only or desktop-only cases). Exit code 0. `npm audit` reported 0 vulnerabilities.

## Not repeated in this run

These need the administrator's account, the Vercel dashboard or the PostHog dashboard:

- Sign-in at `/gaffer` and a no-change save on supporterxi.com. Verified on 10 October 2026 ([domain launch](domain-launch.md)). Real backoffice publication on 1 December 2026 shows it still works.
- Vercel cron request logs and the deployment ID behind the alias. GitHub deployment status and the import history above stand in for them.
- The new expiry date of the repository content token. The token still worked on 1 December 2026, but its next expiry should go on the operational checklist.
- PostHog project attribution (see above).

# STATUS — where we are, where to pick up

**Last updated:** 27 November 2026
**This file is identical in both repos** (`api` and `leo-react`) — the work is cross-repo.
**Read this first**, then `AGENTS.md`, then `docs/TASKS.md`.

---

## 1. Headline

**Every security finding from the August 2026 audit is closed and deployed.** So is the safety-net
work that was scheduled for "Week 2": backups, a tested restore, a staging database, and CI.

Three problems found along the way were never in the audit at all — a production build that would
have failed on DigitalOcean's next unattended redeploy, a service worker that had been pinning
returning visitors to old builds for years, and local development silently writing to the
production database.

---

## 2. Current state

Both repos: all work merged and deployed. No open branches. `leo-react` `master` and `development` are both at `d487000` (27 Nov 2026).

| | api | leo-react |
|---|---|---|
| Host | DigitalOcean App Platform (`api-crix`) | Render (static site `leo-react`) |
| Deploys from | `master`, autodeploy **on** | `master`, autodeploy **on** |
| Live URL | https://api.leo-leo-hessen.com | https://www.leo-leo-hessen.com |
| Other domains | `goldfish-app-cjwxt.ondigitalocean.app` (App Platform fallback) | `leo-leo-hessen.com`, `leo-react.onrender.com` |
| Node | pinned `22.x` (`.nvmrc` + `engines`) | pinned `22.x` (`.nvmrc` + `engines`) |
| CI | ✅ build on push to development/master | ✅ build on push/PR to development/master (`.github/workflows/ci.yml`); lint and tests deliberately excluded |

**Databases (MongoDB Atlas, org `CriX`):**

| | Project | Cluster | Used by |
|---|---|---|---|
| Production | `api_production` | `api` (M0 free) | DigitalOcean, via `MONGODB_URI` |
| Staging | `api_development` | `api-staging` (M0 free, Frankfurt) | local dev, via `MONGODB_DEV` |

⚠️ **Pushing `master` in either repo deploys immediately.** Workflow: work on a branch → merge to
`development` → push → **wait for the green CI tick** → merge to `master` → push (this deploys).

---

## 2b. Incident 16 Oct 2026 — `leo-leo-hessen.com` expired (resolved same day)

Downtime Monkey reported web **and** API down. Cause: the domain itself expired at
**18:49 UTC (15:49 Santiago)**, its 8th anniversary; ten minutes later Namecheap moved it to its
parking nameservers (`dns101`/`dns102.registrar-servers.com`). `www`, `api` and invented
subdomains all resolved to the same parking IPs (`104.219.250.37`, `2.59.170.20`) — lesson 8 again.
Render and DigitalOcean were never at fault. Carles renewed it in Namecheap (grace period) about an
hour later; `api` CNAME → `goldfish-app-cjwxt.ondigitalocean.app` confirmed resolving again.

**This contradicts the docs**, which called the domain "auto-renewing". Either auto-renew was off or
the payment failed — see "Pick up here".

---

## 2c. 27 Nov 2026 — registration closed, admin PDF fixed

**Registration closed at 70 schools** (Celia's call, three days before the 30 Nov deadline).
Runbook step 6, commit `7414868`: `FORM_INPUTS_DISABLED = true` in `Register.jsx` and the
`FORM_WARNING` banner switched on. Its text now reads *"…PLAZO DE INSCRIPCIÓN PARA LA EDICIÓN 2027
HA FINALIZADO."* (it still said 2026), and `FORM_CANCELLATION` stays commented out — see lesson 11.
Verified on the live site. The close is **client-side only**: the API still accepts `POST /schools`.

**The admin "Descargar .pdf / Imprimir" prints every school expanded again.** Freeze exception,
authorised by Carles: admin UI, not content or security. Cause: `5cbd2e7` (9 Sep) removed the `show`
class from the rows in `Item.jsx` so they start collapsed, and the print iframe inherited that, so
the PDF listed names only (5 pages). Fix, commit `d487000`: an `@media print` block at the end of
`List.css` (rows `display: block`, text Arial/black). The on-screen list is unchanged. Verified in the
production admin: 18 pages, every field legible. See lesson 12.

Both are on `master` and live (Render deployed `7414868`, then `d487000`).

---

## 3. Completed and verified in production

### Security — all closed

| Task | What it fixed |
|---|---|
| **A-1** | **Teachers' PII on a public endpoint.** `GET /schools` now `.select('name address year')`; new `GET /schools/all` behind auth serves the admin panel. The public `POST /schools` response was leaking the full list too — also fixed. |
| **A-2** | **Authentication bypass** (CVE-2020-15084). `express-jwt` 5.3.3 → 8, explicit `algorithms: ['HS256']`, `req.user` → `req.auth`. |
| **A-3** | `POST`/`PUT` on `/api/leo/images` now require auth. |
| **A-4** | **CORS allowlist activated** — the permissive `cors()` was shadowing it. All three domains listed, and `access-token` added to `allowedHeaders` (without it the admin panel would have broken everywhere). |
| **A-5** | Removed four `console.log` calls printing school records and `req.body` into logs. |
| **A-6** | Rate limiting: auth 10 failures/15 min (successes skipped), registration 20/hour, keyed on `cf-connecting-ip`. |
| **A-0c** | Removed hardcoded Google OAuth credentials and the dead `setMail`. Credentials independently confirmed already revoked. |

### Infrastructure

| Task | What it fixed |
|---|---|
| **A-17** | **Build was a time bomb** — unpinned `yarn add @babel/preset-env` pulled Babel 8 (needs Node ≥22.18) and mutated `package.json`. Babel moved to `dependencies`, `yarn add` removed. |
| **A-18** | `yarn eslint` crashed on untouched code (`eslint-plugin-flowtype` vs eslint 8 exports). Plugin removed, script split. |
| **A-20** | **Local dev connected to production.** `mongoose.js` read `MONGODB_URI` unconditionally and nothing read `MONGODB_DEV`. Now environment-aware, and logs which variable it used. |
| **A-12** | **Backups.** M0 free tier has none. `yarn backup` dumps all four leo collections to JSON; `yarn restore <folder> --confirm` restores them, with four safety guards including a hard refusal to target production. Verified end to end: 337/7/169/3 restored with `year` and `items[].audio` intact. |
| **A-9** | **Staging exists.** `api-staging` cluster in `api_development`, populated from a real backup. Local dev points at it. |
| **A-10** | **CI.** Build on every push to `development`/`master`. Node pinned to `22.x` via `.nvmrc` + `engines`. Travis config deleted. |
| **S-9** | **The service worker. See below.** |
| **Q-9** | `Colegios.jsx` empty state — the length check tested the unfiltered array, so past-year schools with none upcoming rendered an empty list with no message. Now filters first, shows a loader. |
| — | `Item.jsx` guard: `(item.category \|\| []).join(', ')`. A missing field no longer white-screens the admin panel. |
| **Domain** | **Two outages, four days apart, both about the API's hostname** (17–21 Sep 2026). First `api-crix.com` expired at Namecheap and was not renewed, which took registration down for a day. The app then ran on App Platform's own `*.ondigitalocean.app` hostname — until AVG began blocking that shared domain as a scam site and locked out every school running AVG or Avast. Now on **`api.leo-leo-hessen.com`**, a subdomain of the site's own auto-renewing domain, with the certificate managed by DO. The dead domain's App Platform binding, DNS zone and a leftover 301 redirect rule are all deleted. See `api/docs/DEPLOYMENT.md` → “Hostname”. |

**Also:** DigitalOcean alert policies (Failed Deployment, Failed Domain, CPU >80%, RAM >85%, all
email); GitHub↔DigitalOcean connection repaired; `api/docs/DEPLOYMENT.md` rewritten from verified
dashboard facts.

### S-9 — the years-old mystery, solved

`public/service-worker.js` cached `index.html` under a cache name that never changed, served it
**cache-first**, and — being a static file — never triggered a worker update. Returning visitors
were **permanently frozen on the build they first loaded**.

That is why deploys were historically invisible to the organisers until they cleared their cache,
and why the API grew a `Cache-Control: no-store` middleware trying to fight the symptom from the
backend. It also caused a live white-screen: after A-1, a stale bundle called the old `/schools`
endpoint, got records without `category`, and `Item.jsx` threw on `undefined.join`.

Fixed with a self-destructing worker that clears all caches and unregisters itself. Verified on a
pinned browser (Edge: worker gone, caches empty) and a clean one.

**Deploys now reach returning users automatically.** Without this, next month's content update
would not have reached returning teachers at all.

---

## 4. Pick up here

| Task | Agent | Note |
|---|---|---|
| **Staging DB unreachable** ⚠️ | you | `api-staging.hmmymgh.mongodb.net` does not resolve (`nslookup -type=SRV _mongodb._tcp.…` says *Non-existent domain*, on the local DNS and on 8.8.8.8), so `yarn dev:start` in `api` crashes. Cause not checked yet: look in Atlas → `api_development` for a paused or deleted `api-staging` cluster, and whether `MONGODB_DEV` still points at it. Until it is fixed there is no staging data to test the admin against. |
| **Deadline copy** | you | Bases and the landing page still say *"fecha máxima de inscripción: 30 de noviembre de 2026"* (`CONCURSO_EDICION_FINAL_INSCRIPTION_DUE`). Ask Celia whether to leave it now that registration closed early. |
| **Fix runbook step 6** | Claude | `docs/ANNUAL-CONTENT-UPDATE.md` step 6 says to switch to `FORM_CANCELLATION` when closing; that is the 2020 cancellation text. Make it say `FORM_WARNING`, and make step 3 check both strings. |
| **Domain auto-renew** ⚠️ | you | Namecheap → Domain List → `leo-leo-hessen.com`: confirm **Auto-Renew is ON**, the payment card is valid past Oct 2027, and the account email is one you read. Put a calendar reminder for **1 Oct 2027** (two weeks before the 16 Oct expiry). Then fix the "auto-renewing" wording in `api/docs/DEPLOYMENT.md` → “Hostname” to state what was verified. |
| **A-11 / S-10** Sentry | OpenCode | Still zero visibility into runtime errors. Exact `beforeSend` PII scrubber is in the task. |
| **A-19** `config/production.js` | OpenCode | Has never loaded — two undeclared Babel 6 requires throw and a `catch` swallows it. |
| **A-13 / S-11** READMEs | OpenCode | Both still boilerplate. |
| **Access review** | you | `txiverke` (the original developer) still has an Atlas database user on `api_development`. Check whether he also has one on `api_production`, and whether he should. |
| **Check prod IP list** | you | `api_development` allows `0.0.0.0/0`. Look at `api_production` too — but **read only**: App Platform has no stable egress IP, so it may be a genuine constraint rather than an oversight. Document it either way. |

Everything else in the queue waits for the off-season (May 2027): the freeze (October → April/May) allows only content and security fixes. **Q-1** is half-done — `AdminList.jsx` now has `year: 2027` as a literal — but it still has to be rolled by hand each year.

---

## 5. Next: the annual content update

The 2027 edition's content went live in September (`d923f91`); registration opened on 2 Sep and
closed on 27 Nov (section 2c). The next run is **September 2027**: follow
`leo-react/docs/ANNUAL-CONTENT-UPDATE.md`, read lesson 11 before the "close registration" step, and
run `yarn backup` first.

---

## 6. Hard-won lessons — details in `AGENTS.md`

1. **OpenCode runs in Linux; these repos are developed on Windows.** Never let it run
   `yarn install` / `yarn add` — POSIX symlinks with no `.cmd` shims, and Linux binaries for native
   modules (`bcrypt` → *"not a valid Win32 application"*). Recovery:
   `rmdir /s /q node_modules && yarn install` from Windows. If a dependency is needed, install it
   **yourself first**, then let the agent write the code.
2. **OpenCode's environment runs Node 20**, and `engines` is now pinned to `22.x`, so yarn refuses
   its commands without `YARN_IGNORE_ENGINES=1`. That is the pin working, not a fault.
3. **Agents do not reliably commit.** Check `git status --short` (empty) and `git log --oneline -1`
   (your commit) before switching branches.
4. **Say "apply immediately, do not stop at a plan"** unless you want a plan.
5. **Verify the diff, then test.** In that order. On 16 Aug a write test ran before the fix that
   would have blocked it, and put a junk record into live data.
6. **CORS and service-worker failures are browser-side only.** curl will not see them — use a real
   browser with the console open, and for cache issues one that already has the old state.
7. **We do not use pull requests.** CI triggers on `push`. The green tick on `development` is the
   gate before merging to `master`.
8. **An expired domain is indistinguishable from an API outage.** On 17 Sep 2026 registration
   failed with a generic *“inténtelo más tarde”* and `/colegios-inscritos` rendered empty, while
   MongoDB held every record and localhost worked perfectly. The tell was in DNS, not the code:
   the API host still resolved, but *every* subdomain — including invented ones — resolved to the
   same unrelated IP, which is a registrar parking wildcard. Check DNS before reading code.
9. **A vendor's shared hostname carries other people's reputation.** Running the API on
   `*.ondigitalocean.app` was free and had valid HTTPS, and it still failed — AVG blocklists
   that shared domain wholesale, so schools got a full-screen *scam site* warning instead of
   a registration form. A hostname is part of the product's trust surface, not plumbing. Put
   a name we control in front of anything a browser talks to, and prefer a subdomain of a
   domain we already auto-renew over a new registration nobody will remember to pay for.
10. **"Auto-renewing" is a claim, not a fact, until you have looked at the registrar.** On 16 Oct
    2026 the domain that lesson 9 relied on expired on its anniversary and took down web *and* API
    at once, during open registration. Putting everything under one domain removes many renewals
    but makes the one remaining renewal a single point of failure. When web and API fail together,
    check the shared domain first (RDAP expiry date + whether invented subdomains resolve), and
    keep an independent calendar reminder two weeks before every expiry.

11. **A runbook step is only as true as the strings it points at.** Step 6 says to switch to
    `FORM_CANCELLATION` when registration closes. In `dictionary.js` that string is *"la edición de
    este año 2020 ha sido cancelada"* (COVID), and `FORM_WARNING` still named edition 2026. Following
    the step literally would have published a false cancellation notice. Read the text a toggle will
    show before flipping it.
12. **Print/PDF is a separate rendering context.** `react-to-print` renders the list in an iframe.
    A row collapsed with `display: none` prints collapsed, and after expanding it the text was still
    invisible in the print preview (web fonts with `font-display: block`); Arial in black fixed it.
    Test in the real print preview with real data. A CSS-only fix can be proven before any deploy by
    pasting it into the live page's console as a `<style>` element.
13. **Local development depends on the staging cluster.** With the API down, `yarn start` still
    serves the site, but the landing page throws CRA's red error overlay (`ImageGallery.getPhotos`
    has no `catch`); press Esc. On 27 Nov the staging cluster's hostname no longer resolved at all
    (see "Pick up here").

---

## 7. Known pre-existing bugs — logged, not fixed

- **Q-1** — `AdminList.jsx` has `year: 2026 || 2025`; the `||` does nothing.
- **Q-6** — Excel export "Categorías" column always empty. `ExcelExport.jsx` uses
  `value="categories"`; the schema field is `category`.
- **Q-7** — `utils/API.js` detects 401 via `promise.statusText === 'Unauthorized'`, often an empty
  string behind Cloudflare/HTTP2.
- **Q-8** — "Enviar correo a todos" puts every school's address in `To:`, so every recipient sees
  all the others. `mailto:?bcc=...` would fix it. **Ask Celia first** — she may want it that way.
- 87 eslint errors on untouched code, mostly Flow parse failures (no Flow-aware parser configured).
  This is why CI does not lint. Resolved by A-15 (retire Flow) or by configuring a parser.
- `created` timestamps on old MongoDB documents show today's date — Mongoose applies the schema
  default at read time for documents that never stored the field. Cosmetic.

- `ImageGallery.getPhotos` has no `.catch`: with the API unreachable, dev shows CRA's red overlay
  (production: a silent unhandled rejection).
- Closing registration is client-side only (`FORM_INPUTS_DISABLED`); the API has no flag and still
  accepts `POST /schools`.
- The comment above `FORM_INPUTS_DISABLED` in `Register.jsx` is inverted: `true` disables the form.

---

## 8. Season calendar — the rule that governs everything

| Window | Status |
|---|---|
| **Now → end September** | 🟢 off-season — breaking changes allowed |
| **October → April/May** | 🔴 **FROZEN** — security fixes and content only |
| **May → September 2027** | 🟢 off-season — Phase 2 (Vite, React 19) |

Registration opened on 2 Sep 2026 and **closed on 27 Nov 2026** at 70 schools, three days before the 30 Nov deadline. The next opening is October 2027.

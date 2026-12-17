# Known Issues

Last reconciled: 2026-12-17

## Platform operations

- No first System Admin has been provisioned (`platform_admins` is empty by design). The control center remains inaccessible until the owner explicitly approves an existing active Auth identity.

## Critical

No unresolved application-critical defect was reproduced in the latest documented production verification. Historical Supabase credential rotation remains an operational action because repository history cannot prove whether prior example values were revoked.

## High

### Production Google Drive OAuth requires renewal

The 2026-08-13 Phase 4.1 regression check verified four attendance attachments as durably synced with Drive IDs, but all four live readability checks stopped at OAuth token acquisition. Production logs report the redacted `drive-oauth` authentication category; no file request or deletion occurred. On 2026-08-20, local least-privilege `drive.file` authorization preserved the existing Selfies folder and verified all four stored files, downloads, upload/readback, and cleanup. Production still uses the prior full-scope credential; its grant, Vercel token, and deployment remain untouched pending explicit cutover approval. Do not delete or recreate the existing Drive files.

### Authenticated browser and lower-level coverage are incomplete

Pull requests run install, lint, typecheck, build, and database-independent Chromium smoke coverage. The release workflow additionally runs database connection validation, migration parity, database lint, and production HTTP verification. Full authenticated mutation coverage remains a protected manual job until the isolated Supabase project, synthetic accounts, mutation opt-in, and cleanup monitoring are configured. No committed unit/service integration runner exists.

### Dependency advisories require compatibility-tested maintenance

Re-checked 2026-12-17 against the committed `package-lock.json` (lockfile
version 3, app version 0.4.0) using the npm registry bulk advisory endpoint
for every locked package name/version. This is an advisory-record count, not
the `npm audit` vulnerability count, which deduplicates by dependency path;
reproduce locally with `npm audit` and `npm audit --omit=dev` before acting.
Audit totals are time-sensitive.

- All dependencies: 21 affected packages, 115 unique advisories
  (5 critical, 61 high, 42 moderate, 7 low).
- Production dependencies only: 7 affected packages, 21 unique advisories
  (3 critical, 10 high, 8 moderate). This is worse than the 2026-08-13
  production-only result (five high-severity packages/paths) mainly because
  new Next.js advisories have been published against the locked version.

Production findings, worst first:

- `next` 15.5.22: 3 critical (unauthenticated RCE on Windows-hosted servers,
  and in the Image Optimization API with AVIF and with SVG), 1 high
  (App Router / Server Actions DoS), 5 moderate (SSG/ISR cache poisoning,
  SVG rejection bypass, HttpOnly cookie exposure on Edge routes, and
  cross-client response injection in self-hosted setups). The advisories
  cover up to 15.5.28, so the first remediation step is a patch-line upgrade
  within 15.5.x (15.5.31 was the latest 15.5.x on the registry at check
  time), not a forced major upgrade. Verify image optimization and Server
  Actions after upgrading.
- `xlsx` 0.18.5: 2 high (prototype pollution, ReDoS), still no fixed release
  on npm (0.18.5 remains the latest published version). The Employee Import
  route lazy-loads it after file selection, reducing initial exposure but
  not eliminating untrusted-workbook parsing risk. Reassess replacement and
  bound workbook size/rows.
- `sharp` 0.34.5 (Next.js optional dependency): 3 high, inherited from
  libvips/libheif/librsvg; fixed in 0.35.5+. Current Next.js 15.5.x accepts
  `sharp` `^0.34.3 || ^0.35.5`, so this can move without a Next.js major.
- `postcss` 8.4.31 (bundled by Next.js): 2 high and 2 moderate around
  attacker-controlled `sourceMappingURL`. Next.js 15.5.31 still pins
  `postcss` 8.4.31, so this one cannot be cleared by the patch upgrade
  alone; track it until Next.js updates its pin or an override is
  compatibility-tested.
- `nanoid` 3.3.16: 1 high (custom generators can loop indefinitely at size
  zero); fixed in 3.3.18, a non-breaking lockfile update.
- `source-map-js` 1.2.1: 1 high (event-loop DoS via indexed source-map
  offsets); fixed in 1.2.2.
- `semver` 7.8.5: 1 moderate (ReDoS in range parsing); fixed in 7.8.6.

The remaining affected packages are development-only (`tar`, `undici`,
`cross-spawn`, `brace-expansion`, `minimatch`, `js-yaml`, `path-to-regexp`,
`@fastify/busboy`, `smol-toml`, `ws`, `zod`, `ajv`, `glob`,
`@tootallnate/once`), mostly through the Supabase/Vercel/Playwright tooling
chains. They still matter for developer machines and CI, so update them in
the same reviewed maintenance change, but they do not ship to production.

Do not run `npm audit fix --force`. Suggested order: (1) Next.js 15.5.x
patch upgrade plus `sharp`, `nanoid`, `source-map-js`, and `semver`
lockfile updates, with lint/typecheck/build and the public smoke suite;
(2) dev-dependency updates; (3) a separate decision on `xlsx` replacement
and the Next.js-bundled `postcss` pin.

## Medium

### Historical migrations do not fully reproduce the linked schema

`supabase db diff --linked` completes but emits a broad destructive diff across historical foreign keys, policies, views, functions, indexes, and the `pg_net` extension. Migration history and database lint pass through `0043`; this is a pre-existing canonical-history reproducibility gap, not an `0043` runtime failure. Never apply the generated destructive diff. Reconcile the historical baseline in an isolated project first.

### Additional Google Sheets datasets are not approved

Durable Holidays synchronization is active and production-verified. Employees, Leave, and Attendance remain excluded until separate privacy allowlists, row contracts, consumer access, and retention rules are approved.

### Integration governance remains incomplete

Formal owners are still required for Google account recovery, credential rotation, workbook editors/viewers, protected ranges, field allowlists, reporting freshness, failure notifications, facial-image retention/consent, deletion, legal hold, and incident response. Production resources must remain restricted.

### Isolated production authorization event requires monitoring

One `POST /login` returned 500 immediately after the 2026-07-26 deployment, with the bundled stack originating at `requireCompanyAdmin`. The event was not reproduced: subsequent Company Admin and Employee authentication, routing, profile, authorization, and logout checks passed, followed by an empty error-log check. Preserve request/action identifiers if it recurs; do not weaken the guard speculatively.

### Security Advisor retains reviewed warnings

Authenticated `SECURITY DEFINER` helpers remain executable because middleware, Storage/RLS, notification visibility, and caller-derived telemetry require them. Their predicates derive identity from `auth.uid()` and expose no service-role inputs, but each requires continued review. Supabase leaked-password protection is disabled. It cannot be enabled from this repository: there is no `supabase/config.toml` key for it, and the hosted setting (`password_hibp_enabled`) is dashboard/Management-API only and requires the Pro plan or above. Owner action: Supabase Dashboard -> Authentication -> Sign In / Providers -> Email -> enable "Prevent use of leaked passwords", save, then rerun the Security Advisor and confirm the warning clears. Until then this stays an open item, not a silent pass.

### Repository-wide formatting baseline is incomplete

The last documented repository-wide Prettier check reported 353 differing files. Complete formatting as a scoped change; do not mix it with product behavior work.

### Local Supabase stack requires Docker Desktop

Schema dump/local-stack commands requiring Docker cannot run until Docker Desktop is available. Linked remote migration, lint, and type-generation commands remain usable.

## Low

### Windows Playwright teardown can hang

Portable Chromium smoke assertions pass, but the Playwright process can remain alive after its managed Next server stops on this Windows workstation. Validate the Ubuntu workflow separately before relying on the Windows teardown result.

### Isolated QA accounts block complete attendance mutation verification

Full check-in, checkout, GPS, selfie, duplicate, provider-outage, retry, and error-path verification requires the isolated QA contract. Production identities and records must not be used as substitutes.

### Edge coverage is optional

Bundled Chromium is the baseline. Set `PLAYWRIGHT_INCLUDE_EDGE=true` only where Edge is installed or `EDGE_EXECUTABLE_PATH` is provided.

### PowerShell npm shim

The workstation execution policy blocks `npm.ps1`. Use `npm.cmd` or an approved workstation policy change.

### Offline attendance queue is browser-local

Queued attendance actions use browser storage and can be lost if storage is cleared. Failed items have limited inspect/retry/discard controls, and selfie-required attendance still needs a network connection for evidence upload.

### Generated artifacts require routine cleanup

`.next/`, `tsconfig.tsbuildinfo`, Playwright output, Supabase CLI state, logs, exports, and disposable verification data are not product source and must not be committed.

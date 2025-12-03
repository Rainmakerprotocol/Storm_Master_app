---
title: Storm Master Laravel Snapshot
audience:
  - Copilot
owners:
  - Storm Master AI Ops
status: in-progress
version: 0.3
updated_at: 2025-12-03
tags:
  - laravel
  - backend
  - api
  - integrations
related_files:
  - alignment.md
  - docs/copilot-brief.md
---

# Storm Master Laravel Snapshot — extracted/laravel

## Goals

- Capture the structure and dependencies of the read-only Laravel drop in `extracted/laravel/` for Copilot agents.
- Highlight API, auth, and integration seams the Angular client and RainClock workers currently depend on.
- Flag knowledge gaps and follow-ups so the next sweep can focus on queues, jobs, and additional repositories.

## System Context

- This tarball is the authoritative ERP/CRM backend that feeds the Angular SPA and RainClock field services; we never edit files inside `extracted/laravel/`.
- Laravel 10 (PHP 8.1) stacks with Sanctum + JWT, Spatie Google Calendar, Google API client, Webklex IMAP, OwenIt Auditing, DOMPDF, Yajra DataTables, Maatwebsite Excel, and Flysystem S3 (see `extracted/laravel/composer.json`).
- Frontend assets are built with Vite (`extracted/laravel/package.json`) but the runtime is skewed toward JSON APIs, schedulers, and integrators rather than Blade.

## Details / Instructions

### Runtime Stack & Tooling

- Google service-account material is embedded under `extracted/laravel/app/google/service-account.json`, and configs such as `config/google-calendar.php`, `config/services.php`, and `config/imap.php` rely on env keys for Google Admin, Pub/Sub, OpenPhone, IMAP, and AWS.
- DOMPDF, Excel, and DataTables packages back the document/export flows referenced by controllers like `ExportExcelController`, Job/Payroll modules, and HR forms.
- Queues default to `sync` in `env.example`, but the dependency set (Pub/Sub, mail, auditing) signals that a queued driver will be mandatory outside local dev.
- `config/google-calendar.php` ships both OAuth and service-account auth profiles with impersonation support, while `config/imap.php` exposes a fully parameterized Webklex account list so IMAP ingestion can pivot between vendors without code edits.

#### Toolchain Matrix (2025-12 snapshot)

| Layer | Entry points | Primary tooling | Notes |
| --- | --- | --- | --- |
| Angular SPA (`extracted/angular`) | `package.json` scripts (`ng serve`, `ng build`, `rtl`, `ng test`, `ng lint`) | Angular CLI 15.1, RxJS 7.8, DataTables + jQuery bridge, NgSelect, TinyMCE, Syncfusion image editor, RTL build powered by webpack (`rtl.config.js`) | `angular.json` defaults builds to production, whitelists specific CommonJS deps (object-path, apexcharts, clipboard.js, prismjs) to keep bundle warnings quiet, and injects DataTables/HLS scripts globally. Karma test target rehydrates TinyMCE assets so modals render inside CI. |
| Laravel backend (`extracted/laravel`) | `composer.json`, `package.json` | PHP 8.1 + Laravel 10, Sanctum + JWT dual auth, Vite 4 via `laravel-vite-plugin`, AWS S3 filesystem, OwenIt Auditing, Webklex IMAP, Spatie Google Calendar, Yajra DataTables | `npm run dev` only drives Vite for asset compilation because Angular hosts itself; composer scripts still publish vendor assets + run `artisan package:discover` after installs. |
| RainClock firmware (`extracted/rainclock`) | `requirements.txt`, `config/app.txt`, `check_for_updates.py` | Python 3 (Adafruit Blinka + PN532 stack, requests 2.31, playsound), system utilities granted via `sudoersetup` (systemctl, wpa_cli, uhubctl) | Dependency pins show the Pi image targets Debian Bookworm; repeated entries (`board~=1.0` and `board==1.0`) explain why `pip install -r requirements.txt` occasionally logs duplicates. `config/app.txt` seeds device audio cues and `base_url=https://stormmaster.online` until OTA refresh overwrites it. |

```mermaid
flowchart LR
    subgraph Frontend
      A[Angular CLI 15 build]
      B[Webpack RTL task]
      C[Karma/Jasmine]
    end
    subgraph Backend
      D[Laravel 10 API]
      E[Vite 4 asset bridge]
      F[Composer stack<br/>Sanctum + JWT + Spatie]
    end
    subgraph Device Fleet
      G[RainClock Python services]
      H[PN532 keyfob driver]
    end
    A -->|`ng build` artifacts| E
    B -->|`rtl.config.js` CSS| E
    C -->|Smoke tests| A
    E -->|`npm run dev/build`| D
    F --> D
    D -->|REST endpoints| G
    G -->|/api/rm-check, /api/check-wifi| D
    H -->|Keyfob scans| G
```

#### Angular build/test specifics

- `extracted/angular/angular.json` sets `defaultConfiguration: production`, so even local `ng serve` hits the optimized target unless developers override `--configuration development`. Production builds apply bundle budgets (5 MB warning / 15 MB error) and replace `environment.ts` with `environment.prod.ts` so RainClock/SPA calls point at `https://smeapp.hiero.dev/api`.
- The same config injects a long tail of global scripts (jQuery, Bootstrap bundle, DataTables core + buttons + fixed header, HLS.js, JSZip) to satisfy legacy jQuery plugins that power the DataTables-heavy admin experience.
- RTL support bypasses Angular’s CLI: `package.json` exposes an `rtl` script that invokes `webpack --config=rtl.config.js`. That config (MiniCssExtractPlugin + `rtlcss-webpack-plugin`) compiles `src/assets/sass/style.scss` to `assets/css/style.rtl.css`, deletes intermediate JS, and keeps parity with Metronic’s dual-direction themes.
- Karma (`ng test`) is wired through `karma.conf.js` to pull TinyMCE assets from `node_modules/tinymce`, ensuring UI components relying on the WYSIWYG editor can mount inside headless Chrome without mocking script tags.
- Linting uses the Angular ESLint builders with `@angular-eslint` 15.2 configs; `package.json` keeps `lint` as `ng lint` so the same CLI rules run in CI or locally.

##### Angular compiler + Karma harness

- `tsconfig.json` keeps `strict` mode on while relaxing `strictPropertyInitialization` and `noImplicitReturns`, matching the Metronic starter defaults. Target/output remain ES2022/ES2020 modules, so Jest/Node scripts that import compiled bundles must support native class fields.
- `tsconfig.spec.json` adds `jasmine` types, confines specs to `src/**/*.spec.ts`, and emits to `out-tsc/spec`, which keeps spec artifacts out of the main `dist` tree—handy when comparing prod vs. test builds.
- Karma is locked to the legacy Chrome launcher in `karma.conf.js`; CI runners therefore need a full Chrome install (the config does not flip to `ChromeHeadless`). Coverage reports land under `coverage/demo1` with both HTML and text-summary reporters, so Sonar-style tooling can parse the summary without opening artifacts.
- `karma.conf.js` already mounts the Angular DevKit builder plugin plus `karma-jasmine-html-reporter`, which is why local devs see the spec runner UI even when running `ng test` via CLI. Disable `clearContext` only if DevTools memory pressure surfaces, because the current `false` value keeps the last failing DOM visible for debugging.

##### Environment toggle matrix (Angular `environment*.ts`)

| Setting | `environment.ts` (dev) | `environment.prod.ts` (prod) | Notes |
| --- | --- | --- | --- |
| `apiUrl` / `mainUrl` | `http://localhost/sm-laravel/public` (+ `/api`) | `https://smeapp.hiero.dev` (+ `/api`) | Dev config still references the legacy Laravel-on-Apache path; scripts that assume Vite’s `/api` proxy will fail unless they load the same base URL. |
| `USERDATA_KEY` | `smef649fc9a5f55` | `authf649fc9a5f55` | Token prefix changes between envs, so clearing localStorage during environment switches is mandatory. |
| `isMockEnabled` | `true` | `false` | Several Metronic widgets still look at this flag before seeding demo cards; leave it `false` in prod to avoid mock requests. |
| `appPreview*` URLs | All point to `stormmasterexteriors.com` | Same | Marketing URLs are identical, so only API hosts differ. |
| Comments | Remote host left commented out | Alternate `stormmaster.online` host stays commented but documented | Engineers swap these comments when targeting staging without touching versioned code. |

#### Laravel asset/runtime tooling

- `extracted/laravel/composer.json` couples Sanctum and `tymon/jwt-auth`, mirroring the dual-token approach we see in Angular’s interceptors (JWT for SPA APIs, Sanctum for first-party flows like RainClock dashboards). Supporting packages include `maatwebsite/excel` for timecard exports, `owen-it/laravel-auditing` for undo, and `webklex/laravel-imap` + `google/apiclient` for Gmail/OpenPhone ingestion.
- `extracted/laravel/package.json` is lightweight on purpose: Vite 4 and Axios exist solely to build the minimal Blade shell served at `/`. Asset compilation runs through `npm run dev` / `npm run build`, but the Angular SPA remains an independent bundle deployed elsewhere; Vite mostly backfills login/reset pages and PDF/Excel download helpers.
- Composer scripts illustrate post-install expectations: publishing Laravel’s assets (`post-update-cmd`), copying `.env` automatically, and forcing `artisan key:generate` on new clones. Any automated environment needs PHP 8.1, Node 18+ (for Vite 4), and npm 9 to satisfy these tasks.

##### Laravel QA profile (`phpunit.xml`)

- Unit vs. feature suites are split across `tests/Unit` and `tests/Feature`, with autoloading handled via `vendor/autoload.php`; no Pest wrappers here, so the standard PHPUnit CLI applies.
- The `<php>` block locks `APP_ENV=testing`, drops bcrypt rounds to 4, forces in-memory `array` cache/session drivers, and swaps `MAIL_MAILER` to `array`, mirroring how local smoke tests avoid external side effects.
- Database settings default to the normal `.env` connection because the sqlite config is commented out. CI either relies on a MySQL service or overrides `DB_CONNECTION` at runtime—worth confirming before adding headless tests.
- Telescope is disabled (`TELESCOPE_ENABLED=false`) to keep watcher overhead out of the test harness; queue driver stays `sync` so repository tests don’t need to fake Redis.

#### RainClock firmware dependencies & config surface

- `extracted/rainclock/requirements.txt` pins both Blinka (`Adafruit-Blinka 8.34.0`) and PN532-specific drivers (`adafruit-circuitpython-pn532 2.4.1`) so the Pi can continue programming Mifare keyfobs even when Debian repositories rev. The duplicate `board`/`playsound` entries mean `pip` logs a warning but still converges.
- OTA pulls (`check_for_updates.py`) depend on these modules plus `requests 2.31.0` and `playsound 1.3.0` to fetch `/api/mw-keyfobs`, replay audio cues, and restart `sme-*.service` units. If we upgrade Python, we need to retest PN532 compatibility with the pinned Adafruit stack.
- `extracted/rainclock/config/app.txt` makes it obvious the firmware starts in a zeroed-out state (`jobclock_id=0`, blank maintenance/write lists) and relies on Laravel to hydrate everything post-registration. Documenting these defaults helps ops diagnose why a kiosk sits in maintenance mode after imaging.

##### RainClock sudo + maintenance hooks

- `extracted/rainclock/sudoersetup` shows every password-less command RainClock units expect once ops runs `sudo visudo -f /etc/sudoers.d/rainmaker`. The `rainmaker` user receives NOPASSWD rights for `uhubctl` (USB hub power-cycling), `systemctl` (start/stop/reload the rainmaker service stack), and the entire Wi-Fi toolchain (`wpa_cli`, `wpa_supplicant@wlan0`, `dhclient`).
- OTA scripts (`wifi2.py`, `check_for_updates.py`) call exactly those binaries when toggling maintenance/low-power modes or reprovisioning SSIDs, so parity between the `sudoersetup` file and actual sudoers entries is critical. Missing one alias leaves devices stuck in low power after an update because the scripts run as the unprivileged `rainmaker` user.
- Keep this file in sync with any future service renames (e.g., if `rainmaker.service` splits into multiple units) so OTA pulls don’t require manual SSH sessions just to restart daemons.

These observations anchor the rest of the doc: any future tooling updates (Angular CLI major bump, Vite plugin swap, PN532 driver revisions) should be reflected here first so downstream workflow sections inherit the right assumptions.

### Domain Controller Footprint

- `extracted/laravel/app/Http/Controllers` contains 100+ controllers spanning CRM (Lead*, Client*, Association*, Vendor*), production (Job*, Crew*, JobClock*, JobPayment*), HR/payroll (EmployeeForm*, Attendance, Bonus, Injury), and infrastructure (WiFiCredentialController, RainClockController, Gmail*, GoogleCalendar*, OpenPhoneController).
- `AngularRouteController` keeps the SPA bootstrap simple by returning the `welcome` view with meta tags used by Angular routing, reinforcing that Laravel only serves the shell.
- Message automation endpoints (Gmail/OpenPhone) coexist with scheduling blocks (Calendar/Workday) and compliance flows (Contracts, Change Orders, Payment Matrices).

### Repository & Trait Patterns

- Controllers generally defer to repositories under `extracted/laravel/app/Repositories`, e.g., `JobRepository`, `LeadRepository`, `GmailRepository`, `PaymentMatrixSettingsRepository`. This consolidates DB queries and allows the Angular SPA to stay thin.
- Traits such as `GoogleCalendarTrait`, `EmailTrait`, `ExportExcelTrait`, `ImageTrait`, and `Scrambler` provide glue logic for third-party calls and repeatable formatting.
- The `App\Repositories\UserAuth\UserAuthRepository` illustrates the pattern: it validates login credentials, supports username fallback, issues JWTs via `tymon/jwt-auth`, and exposes `/me`, `logout`, and token refresh flows consumed by the SPA.

### Data Model Signals

- `extracted/laravel/db.txt` documents the baseline HR schema (designations, countries, users, employee_forms, comments, attendances, bonuses, injury reports) that matches early migrations; types and status enums are spelled out for each table.
- `extracted/laravel/STORM-MASTER.txt` and migrations through late 2025 add layers for Gmail threading, OpenPhone interactions, RainClock job logs, payment/deposit matrices, crew change logs, Wi-Fi audits, and audit trails, confirming this backend is the primary system of record.
- When drafting ERDs, start with the 2024–2025 migration batches to capture the current shape, then map older tables via `db.txt` for backwards compatibility language.

### API Surface & Routing Insights

- `extracted/laravel/API.txt` lists the legacy but still-working JWT-protected endpoints powering the employee form workflow (employee list, dashboard, form CRUD, comments, signature acceptance/denial, witness signatures, cloning, logging).
- Routes are grouped under `Route::middleware(['api', 'jwt.auth', 'cors'])`, so every request from the SPA must attach the JWT token header described at the top of the file; pagination parameters follow DataTables conventions (`draw`, `start`, `length`).
- Injury escalation (`escalated-to-injury/{formId}/{flag}`) and mail resend/clone helpers show how managers interact with active cases without hitting the Angular front end.
- The document closes by reminding integrators to POST login/register on the open `/api/login` and `/api/register` endpoints before hitting any JWT-only routes.
- The routes directory is missing from this tarball even though `RouteServiceProvider.php` expects `routes/api.php` and `routes/web.php`; request that the next drop includes both files so we can confirm middleware stacks beyond the legacy employee-form listing.

### Auth & Middleware Behavior

- `extracted/laravel/app/Http/Middleware/VerifyPubSubOidc.php` guards Google Pub/Sub webhooks: it enforces the configured audience, issuer, and service-account email, caching Google OIDC certs for one hour to reduce latency.
- `extracted/laravel/app/Http/Middleware/CorsMiddleware.php` overrides standard headers with permissive `*` origin/methods while still requiring `Authorization`, enabling the Angular SPA and external cron jobs to reuse the same backend host.
- JWT issuance lives in the `UserAuthRepository`; credentials default to email but fall back to username lookup before calling `JWTAuth::attempt`. Successful logins return a trimmed user profile and the token the SPA stores client-side.

### Configuration & Secrets Handling

- `extracted/laravel/env.example` ships with placeholder but realistic secrets (AWS key pair, JWT secret, MailTrap username/password). Treat these as hints for required env variables rather than safe defaults.
- Core services expect MySQL on `stormmaster`, AWS S3 bucket `ptacs`, MailTrap SMTP, and a Pub/Sub-specific audience/service account defined under `config/services.php` to satisfy the middleware noted above.
- The Google calendar config references both OAuth credentials and service-account impersonation, so deployments need both to satisfy calendar sync plus Gmail watch lifecycle.
- `config/services.php` only exposes `admin_email` and `pubsub_topic` for Google, yet `VerifyPubSubOidc` expects `pubsub_audience` and `pubsub_service_account`; ensure future deployments extend that config to avoid runtime config() misses.
- IMAP ingestion leans on the `default` account defined in `config/imap.php`; production should override host/port/encryption to point at the actual lead mailbox instead of `localhost`.

### Angular Front-End Consumption

- Environment switches live under `extracted/angular/src/environments/environment*.ts`; dev builds point to `http://localhost/sm-laravel/public/api` while prod targets `https://smeapp.hiero.dev/api`. Both define `USERDATA_KEY` prefixes that the SPA uses when storing tokens in `localStorage` (`v8.1.7-smef649fc9a5f55` in dev, `v8.1.7-authf649fc9a5f55` in prod).
- `app-routing.module.ts` funnels everything other than `/auth` and `/error` through `AuthGuard`, which in turn depends on `modules/auth/services/auth.service.ts` for state. Once authenticated, the `_metronic` layout module drives all feature modules.
- HTTP calls share a consistent pattern: each service (e.g., `services/time-card.service.ts`, `services/deposit-queue.service.ts`, `services/wifi.service.ts`) sets `baseURL = environment.apiUrl` and appends Laravel route fragments (`/time-card`, `/get-pending-deposit-queue`, `/assign-credentials-to-rain-clock`). This makes it trivial to trace which backend controller powers any screen—search for the Angular endpoint string and match it to Laravel routes.
- `TokenInterceptorService` (`interceptors/token-interceptor.service.ts`) automatically injects `Authorization: Bearer <JWT>` headers on every request using the stored auth blob, and it clears localStorage on 401 to force a new login. Every downstream service therefore assumes the JWT middleware described earlier is active.
- `AuthHTTPService` hits `/login`, `/class-login`, and `/me` (see `modules/auth/services/auth-http/auth-http.service.ts`); `AuthService` wraps that logic with BehaviorSubjects, settings hydration (`services/settings.service.ts`), and logout routing. Reviewing these files alongside Laravel’s `AuthController` and `UserAuthRepository` shows exactly which fields the SPA expects in the login response.
- For RainClock-adjacent flows, `WifiService` calls `/get-all-wifi-credentials` and `/assign-credentials-to-rain-clock`, while `TimeCardService` and `DepositQueueService` exercise every payroll/deposit API documented earlier—use these service files to discover optional query params (`last_two_week`, `filter`, `job_id`, etc.) before touching backend code.

#### RainClock Admin SPA

- `pages/rain-clock/rain-clock.module.ts` bundles the entire hardware admin surface (list, add/edit, assign/reassign, history, logs) and imports modal, NgSelect, Dragula, TinyMCE, and NgxDropzone so schedulers can flash docs, drag crew lists, and upload RMA photos without leaving the Angular shell.
- `RainClockComponent` (DataTables grid, `/pages/rain-clock/rain-clock/rain-clock.component.ts`) wires button actions to `JobClocksService`, which in turn calls Laravel endpoints such as `/job-clock`, `/job-clock-grid`, `/update-assign-location`, `/add-multiple-service`, `/un-assign-job-clock`, and `/get-job-clock-history-by-job-clock`. Each modal simply toggles CSS state and reloads the DataTable once the corresponding POST/PUT call succeeds.
- Log review lives in `logs/rain-clock-log/rain-clock-log.component.ts`: it fetches active device IDs via `JobClocksService.getAllJobClocksForList()` and streams punch data from `/get-job-clock-logs-by-id?dT=true`, passing date ranges, punch types, and RainClock IDs back to Laravel in JSON so `JobClockLogRepository::getPunchLogsByJobClockId()` can group by clock/date.
- Modal breakdown: `add-rain-clock` wraps `/job-clock` POST with a single `number` control; `location-assign` uses an NgSelect-backed typeahead (`jobsInput$` → `JobsService.getAllFormattedJobForTerms`) so schedulers can search thousands of jobs while streaming just the matching `job_items`; `add-services` posts a multi-select payload to `/add-multiple-service` to pin extra services to a deployed clock; `rain-clock-history` calls `/get-job-clock-history-by-job-clock` and renders the `JobClockHistoryRepository::show()` payload (formatted timestamps + service arrays) directly in the modal.

#### Time Card Workbench

- `time-card.module.ts` (`extracted/angular/src/app/pages/time-card/time-card.module.ts`) wires every payroll surface (time-card grids, disputes, pay-period drawers) with DataTables, NgSelect, NgxDropzone, TinyMCE, Dragula, `NgxMaskDirective`, and the shared `TutopiaModal` so schedulers can stay inside one Angular feature module while navigating approvals and corrections.
- `TimeCardMainComponent` orchestrates the employee vs. job tabs and emits payroll-cycle selections downstream; `TimeCardFilterComponent` turns date pickers into `{start_date,end_date,payroll_id}` payloads that `TimeCardEmployeeComponent`/`TimeCardLocationComponent` feed into `TimeCardService.getAllEmployeeNormal()` and `.getAllJobNormal()` for typeahead searches with optional `last_two_week` filters.
- `TimeCardDetailsComponent` renders weekly cards with nested punch rows, bulk-select checkboxes, and quick actions for adding/editing shifts. It opens Metronic drawers (`show_dispute_drawer`, `show_dispute_employee_drawer`, `show_dispute_result_drawer`) to manage disputes inline, then calls `TimeCardService` helpers for approvals, dispute status flips, and start/end-time edits.
- Dispute UX splits responsibilities across `TimeCardDisputeComponent`, `TimeCardDisputeCommentComponent`, and `TimeCardDisputeCommentMgmtComponent`: the form captures claimed vs. actual timestamps, while the paired comment components filter threaded conversations by `is_management` before invoking `/add-time-card-dispute-comment` and `/get-all-dispute-comment-by-time-card`.
- `ApproveHistoryComponent` (DataTables-backed) calls `/approve-history-grid?dT=true&type={employee|job}&id=…&stDate=…&endDate=…` so payroll staff can audit who approved what—a reminder that Laravel already exposes an approval timeline API even though the `routes/` directory is missing in this drop.
- Pay-period pickers live in `pages/time-card/pay-period/pay-period.component.ts` and `pay-period-job/pay-period-job.component.ts`: both watch the selected payroll cycle, call `TimeCardService.getPayDates(employee_or_job_id)` to hydrate dropdowns, and then deep-link to `/payroll/payroll-print` or `/payroll/payroll-print-job` with `payroll_id` + `emp_id/job_id` query params. That flow assumes `PayrollDateController::getPayRollDateById` and the print routes are already wired even though we cannot confirm middleware without `routes/api.php`.

#### Dispute Drawer UX & Services

- `pages/time-card/show-dispute/show-dispute.component.ts` builds the employee-facing drawer with a reactive form (`claimed_start_time`, `claimed_end_time`, `claimed_cost_code`, `comment`). It clones the selected `TimeCard` row, pre-fills the form with clock values, and uses `calculateTimeDifference()` to surface duration deltas before posting.
- Submission runs through `TimeCardDisputeService.store()` (`services/time-card-dispute.service.ts`), which hits `/time-card-dispute` with the form payload plus `time_card_id` and the current payroll period. Success handlers flip `show_dispute_drawer` flags and trigger parent refreshes, so supervisors always see disputes inline.
- Managers resolve items with `show-dispute-action.component.ts`. That drawer lets reviewers either adopt the employee’s claim (status 2) or enter `custom_start_time`/`custom_end_time` plus a replacement cost code (status 4) before calling `TimeCardDisputeService.changeDisputeStatus()` (`/time-card-dispute-status-change`). The component color-codes each path to match payroll outcomes.
- Both drawers coordinate with `TimeCardDisputeCommentComponent`/`TimeCardDisputeCommentMgmtComponent`, so every submit automatically appends a threaded note while the Angular service re-fetches `/get-all-dispute-comment-by-time-card` to update timelines. This explains the backend expectation that `TimeCardDisputeRepository::store()` always seeds an initial comment.

### Scheduling & Background Work

- `extracted/laravel/app/Console/Kernel.php` currently contains placeholder scheduler comments only; any cron/queue cadence must be tracked elsewhere (likely server-level CRON invoking `artisan schedule:run`).
- The absence of in-repo schedule definitions makes it harder to trace RainClock or Gmail polling intervals, so documenting externally managed cron entries in future drops would improve observability.
- Console commands under `app/Console/Commands` cover all integrations: `gmail:refresh-watchers` and `gmail:run-watchers` bootstrap Google Pub/Sub; `gmail:import-old-mails` backfills Gmail history; `app:create-lead-from-mail` consumes IMAP leads; `app:import-open-phone-calls` paginates OpenPhone cursors; RainClock-specific routines (`app:assign-future-rain-clock`) and appointment syncers (`app:update-appointment-from-calender`, `app:update-appointment-needed`) delegate to repositories/controllers for business logic.
- None of these commands are registered in `Kernel.php`, so ops must be wiring them manually; documenting that wiring is now a priority for the next snapshot.

### Gmail Integration & Pub/Sub Flow

- `GmailServiceRepository` (600+ LOC) centralizes the service-account side of the integration: it loads `app/google/service-account.json`, impersonates `config('services.google.admin_email')`, lists Workspace users via the Admin Directory API, and starts Gmail `users.watch` subscriptions scoped to `INBOX` and `SENT`.
- Webhooks can hit either `GmailWebhookController::handle()` (no persistence) or `GmailController::gmailPush()` (persists via `saveSingleMsg()`); both delegate to `GmailServiceRepository::handlePubSubMessage()` to decode the Pub/Sub envelope, impersonate the mailbox, and fetch `users.history.list` deltas.
- Historical imports (`gmail:import-old-mails`) and storage helpers (`saveMsg()`) normalize Gmail headers, parsed e-mail addresses, both body flavors, attachment metadata, and carbon-formatted timestamps into `gmail_threads`, `gmail_messages`, and `gmail_message_attachments`.
- User-facing actions (label CRUD, moving/reading messages, attachment downloads) live inside `GmailRepository`, which performs OAuth per user, stores tokens in `gmail_tokens`, and exposes REST endpoints through `GmailController` for the Angular console. Service-account flows never touch these tokens, keeping compliance vs. UI blast radii separated.

#### Delegated watcher + webhook lifecycle

- `GmailServiceRepository::listUsers()` uses the Admin SDK to pull up to 100 accounts at a time, then filters down to emails that also exist in `users` so the watch list aligns with the ERP’s identity store.
- `runWatchersForAll()` switches the delegated subject to each mailbox, calls `users->watch('me', WatchRequest)` with the configured topic (`GOOGLE_PUBSUB_TOPIC`), and records the returned history id in-memory only; failures are logged but not retried, so transient Gmail outages can leave a user unmonitored until the command is rerun.
- Pushes are expected to traverse `VerifyPubSubOidc`, which validates the JWT against `config('services.google.pubsub_audience')` and `pubsub_service_account`, yet those keys are missing from `config/services.php`. Until the config stub is updated, only env() calls can satisfy the middleware.
- `GmailWebhookController::handle()` simply returns `{"status":"ok"}` after fetching deltas; to persist anything you must either uncomment the inline stub or switch the Pub/Sub URL to `GmailController::gmailPush()`, which logs headers and calls `saveSingleMsg()` for each fetched Gmail message id.

#### Command surface and responsibilities

| Artisan command | Source file | Behavior | Dependencies |
| --- | --- | --- | --- |
| `gmail:run-watchers` | `app/Console/Commands/RunGmailWatchers.php` | Lists Workspace users, filters to local accounts, and starts watchers for each delegated mailbox. | Requires valid service-account JSON plus `GOOGLE_ADMIN_EMAIL` and `GOOGLE_PUBSUB_TOPIC`; blocking CLI run. |
| `gmail:refresh-watchers` | `app/Console/Commands/RefreshGmailWatchers.php` | Intends to re-arm watches but calls a missing `GmailServiceRepository::refreshWatcher()` method. | Currently fatal; repository never defined the helper. |
| `gmail:import-old-mails` | `app/Console/Commands/importOldMailForNewUser.php` | Walks `users.mail_imported=0`, sets the flag to 2 while fetching historical messages (100 per page by default), then flips it to 1 when complete. | Relies on `saveMsg()` to write to `gmail_threads`, `gmail_messages`, `gmail_message_attachments`; only runs for `*@stormmasterexteriors.com` mailboxes. |

#### Message persistence & schema

- `saveMsg()` ensures a `GmailThread` exists for the Gmail `thread_id`, writes message metadata (from/to names & emails, snippet, formatted dates, plain+HTML bodies), and inserts attachment rows (filename, mime, size, Gmail attachment id, route-based `downloadUrl`). All models use SoftDeletes for safe auditing.
- `handlePubSubMessage()` only fetches deltas if `users.history_id` already has a starting point; it updates that field to the newest history id after each payload, meaning brand-new users require an import or seeded `history_id` value before Pub/Sub will stream useful data.
- Domain guardrails: `saveOldMessage()` refuses to impersonate any email that does not end with `@stormmasterexteriors.com`, preventing accidental use of the delegated service account against external tenants.

#### OAuth-driven console flows (`GmailRepository`)

- `getAuthUrl()` stores the JWT user id inside the OAuth `state` parameter, so the callback can call `handleOAuthCallback($userId, $code)` and persist tokens into `gmail_tokens` (`access_token`, `refresh_token`, `expires_at`). There is no signature on `state`, so ensure the SPA never exposes that link publicly.
- `serviceFor()` refreshes access tokens when expired, merges new token payloads, and updates `gmail_tokens.expires_at`; every listing/mutation call uses that helper so UI traffic always rides the user’s OAuth grant.
- `listMessages()` and `listThreads()` build Gmail search queries from label names, free-text queries, email filters, and start/end dates, then massage Gmail’s label ids back into `{id,name,type}` arrays while hiding system labels. Attachments are flattened and returned with signed download URLs backed by `google/users_messages_attachments->get`.
- Mutation helpers such as `modifyMessageLabels()` accept label names; if a label name does not exist, the helper *creates it on the fly* before applying `ModifyMessageRequest`. This makes bulk-label operations forgiving but can explode the user’s label list if typos slip through—document that caveat for downstream automations.

```mermaid
sequenceDiagram
  participant Cron as artisan gmail:run-watchers
  participant Google as Admin & Gmail APIs
  participant PubSub as Pub/Sub topic
  participant Edge as VerifyPubSubOidc
  participant Ctrl as Gmail webhook
  participant Repo as GmailServiceRepository
  participant DB as users & gmail_* tables

  Cron->>Repo: runWatchersForAll(topic)
  Repo->>Google: Directory.users.list + Gmail.users.watch
  Google-->>Cron: historyId per watcher
  Google-->>PubSub: Push (emailAddress, historyId)
  PubSub-->>Edge: HTTPS POST with signed JWT
  Edge-->>Ctrl: validated payload
  Ctrl->>Repo: handlePubSubMessage(payload)
  Repo->>Google: users.history.list(startHistoryId=users.history_id)
  Repo->>Repo: fetchMessage() → attachments, formatted timestamps
  Repo-->>DB: (expected) saveMsg() + update users.history_id
```

#### Dual pipelines: delegated ingestion vs. OAuth console

- Service-account workflows keep a single credential file on disk, impersonate the super admin, and run via CLI/webhooks. They never read from `gmail_tokens` and remain the only path that writes to the `gmail_*` tables.
- OAuth console flows strictly use JWT-authenticated API calls (`GmailController`), call into `GmailRepository`, and depend on per-user `gmail_tokens` to invoke Gmail APIs in the context of the logged-in employee.
- `GmailServiceController` exposes HTTP admin helpers (`listUsers`, `startWatch`, `fetchSingleMessage`, `saveSingleMsg`, `convertJson`) so ops can debug service-account behavior without touching artisan. Verify via `routes/api.php` which guards wrap those endpoints before exposing them to anyone else.

```mermaid
flowchart LR
  subgraph Delegated ingestion
    SA[Service account JSON\nGmailServiceRepository]
    CLI[gmail:* artisan commands]
    Hook[GmailWebhookController or GmailController::gmailPush]
  end
  subgraph OAuth console
    JWT[JWTAuth]
    Repo[GmailRepository]
    Tokens[(gmail_tokens)]
    UI[Angular Gmail UI]
  end
  SA --> CLI -->|users.watch| GmailAPI[Gmail API]
  GmailAPI -->|Pub/Sub push| Hook --> SA
  UI -->|JWT REST| Repo --> Tokens -->|OAuth| GmailAPI
```

#### Historical import semaphore & watcher registry

- `mail_imported` on `users` acts as a three-state semaphore (0=pending, 2=processing, 1=complete). If `gmail:import-old-mails` crashes mid-run, the affected user remains at 2 and will never be retried without manual intervention.
- Watcher history is stored on `users.history_id`; the standalone `gmail_watchers` table (migration `2025_09_24_060526_create_gmail_watchers_table.php`) is never referenced, so no source of truth exists for topic names, expiration timestamps, or failure counts.
- Because Pub/Sub fetches depend on an existing `history_id`, provisioning must seed each user with an initial value (or run a historical import) before enabling watchers; otherwise `users.history.list` returns empty and no messages are processed.

#### Gmail storage tables & migrations

| Table | Migration file | Purpose | Key columns |
| --- | --- | --- | --- |
| `gmail_tokens` | `2025_08_13_032517_create_gmail_tokens_table.php.php` | OAuth grants for UI actions. | `user_id`, `email`, `access_token`, `refresh_token`, `expires_at` |
| `gmail_threads` | `2025_09_19_045600_create_gmail_threads_table.php` | Normalizes Gmail thread ids. | `thread_id`, soft deletes |
| `gmail_messages` | `2025_09_19_045832_create_gmail_messages_table.php` | Stores normalized headers/body. | `message_id`, `from_email`, `message_date`, `gmail_thread_id`, `is_trashed` |
| `gmail_message_attachments` | `2025_09_19_051212_create_gmail_message_attachments_table.php` | Attachment metadata + signed download URLs. | `gmail_message_id`, `filename`, `attachmentId`, `mimeType`, `size` |
| `gmail_watchers` | `2025_09_24_060526_create_gmail_watchers_table.php` | Intended watcher registry (unused). | `email`, `history_id` |

#### Controller + webhook exposure map

- `GmailController` doubles as both the SPA API surface and an alternate Pub/Sub webhook (`gmailPush()`). The webhook path logs request headers/body, calls `handlePubSubMessage()`, then persists each Gmail id by calling `saveSingleMsg($userEmail, $messageId)`. Confirm which URL Google is actually calling so we know whether persistence happens in production.
- `GmailWebhookController` still returns `['status' => 'ok']` without saving anything; if Pub/Sub targets this route, watcher events effectively evaporate.
- `GmailServiceController` provides HTTP access to high-risk actions (listing Workspace users, starting watches manually, fetching/saving arbitrary messages) but its routes/middleware are unknown because `routes/api.php` is absent. Assume JWT/role guards are required until proven otherwise.
- `VerifyPubSubOidc` requires `pubsub_audience` and `pubsub_service_account` entries inside `config/services.php`, yet only `admin_email` and `pubsub_topic` are defined today. Provisioning relies on `env()` lookups, leaving future deployments guessing.

#### Immediate gaps / risks

- Live webhook path ambiguity (two controllers, only one persists) makes it easy to misconfigure Pub/Sub and silently drop production Gmail events.
- `RefreshGmailWatchers` references a missing repository method, so watchers cannot be renewed automatically—subscription expiry will eventually halt webhooks.
- Service config is incomplete: `config/services.php` lacks `pubsub_audience`, `pubsub_service_account`, and the OAuth client fields `client_id`, `client_secret`, `redirect`. Ship a canonical example to reduce copy/paste drift.
- Long-running webhook processing is synchronous; if `handlePubSubMessage()` loops over dozens of Gmail history pages, the HTTP response can exceed Google’s deadline and trigger redelivery. Offload heavy work to queued jobs (per message) to keep the endpoint snappy.

#### Immediate follow-up actions

- **Confirm webhook route + middleware**: once the missing `routes/api.php` arrives, locate the Google Pub/Sub endpoint and ensure it is the one that persists messages (`GmailController::gmailPush()`) and that it is wrapped in `VerifyPubSubOidc`. If routing currently favors `GmailWebhookController::handle()`, either enable persistence there or swap the route target before production misses more deliveries.
- **Restore `refreshWatcher()` and populate `gmail_watchers`**: implement `GmailServiceRepository::refreshWatcher($email, $topic)` so the `gmail:refresh-watchers` command can safely re-arm existing subscriptions. As part of the same change, decide whether watcher metadata should live in `gmail_watchers` (recommended) or continue on `users.history_id`; if using the table, store `{email, history_id, topic, refreshed_at}` and update it whenever a watch starts or refreshes.
- **Document/reset `mail_imported` stuck states**: when `gmail:import-old-mails` exits unexpectedly the affected user is left at `mail_imported=2`. Provide ops with a runbook (e.g., `UPDATE users SET mail_imported=0 WHERE mail_imported=2;`) so they can return the user to the queue and rerun the importer without manual data entry.

### OpenPhone Telephony Workflow

#### API + controller surface

- `OpenPhoneController` exposes `/openphone/phone-numbers`, `/openphone/calls`, `/openphone/calls/{id}`, `/openphone/lines/{phoneNumberId}/{conversations|participants|all-calls}`, plus helper endpoints `getAllCallsByPhoneId` and `importCallsByPhoneId`. Every entry point instantiates `OpenPhoneRepository`, so controller logic stays limited to validation, persistence, and response shaping.
- `phoneNumbers()` fans out to the Admin API, then mirrors each line into `open_phone_numbers` while also resolving any `users` row whose `first_name last_name` matches the OpenPhone display name. Those users have `company_phone` updated so downstream payroll/time-card modules can render caller IDs without another API hop.
- Config lives under `config/services.php['openphone']` and expects a raw API key. The repository builds an `Http::baseUrl(...)->withHeaders(['Authorization' => config('services.openphone.api_key')])` client with retries (3 attempts, 200 ms delay), so every API call inherits the same authentication strategy.

#### Line ingestion + cursor hopper

- `OpenPhoneNumber::processed` acts as a work queue for the `app:import-open-phone-calls` artisan command. The controller grabs the first `processed = 0` row, flips it to `2` (in-progress), processes the line, then sets it to `1` once `nextCursor` exhaustion signals completion.

| `open_phone_numbers.processed` | Meaning | Who sets it |
| --- | --- | --- |
| `0` | Pending import | Seeder/manual queueing |
| `2` | Currently being ingested | `OpenPhoneController::importCallsByPhoneId()` before it calls the API |
| `1` | Fully processed (until another cursor reset) | Same controller after detecting `nextCursor` exhaustion |

- Cursor state is global: `settings.last_op_cursor` stores the opaque token returned by `OpenPhoneRepository::listAllCallsForLine()`. Because the setting is shared, only one import should run at a time or the cursor will oscillate between phone numbers.
- `OpenPhoneRepository::listConversationsForLine()` → `listParticipantsForLine()` seeds the participant list per line. `listAllCallsForLine()` then fans out `/calls` requests per participant, merges and sorts the results, and base64-encodes `{createdBefore, participants.pageToken}` into the cursor that the next run submits. This keeps Laravel stateless between CLI invocations.

```mermaid
sequenceDiagram
  participant Cmd as artisan app:import-open-phone-calls
  participant Ctrl as OpenPhoneController
  participant Repo as OpenPhoneRepository
  participant API as OpenPhone v1
  participant DB as MySQL (open_phone_numbers, call_mgmts)

  Cmd->>Ctrl: importCallsByPhoneId()
  Ctrl->>DB: fetch open_phone_numbers.processed=0
  Ctrl->>Repo: listParticipantsForLine(phoneNumberId)
  Repo->>API: GET /conversations + /phone-numbers
  Ctrl->>Repo: listAllCallsForLine(phoneNumberId, cursor)
  loop per participant/page
    Repo->>API: GET /calls (phoneNumberId, participant)
  end
  Ctrl->>Repo: getCall()/recordings/transcript/summary
  Ctrl->>DB: upsert call_mgmts + label_calls; update settings.last_op_cursor
```

#### Call persistence + enrichment

- `call_mgmts` stores every API payload normalized via `CallMgmt::$fillable`: `call_id`, direction, status bucket, timestamps, duration, transcripts, OpenPhone “call summary”, first recording URL, plus optional `label_id` (foreign key to `label_mgmts`). Migration `2025_10_29_043411_alter_table_call_mgmts_add_more_fields.php` added `event_type`, `type`, and `message_body` so SMS/MMS webhooks can share the same table without schema drift.
- `label_calls` bridges many-to-many labeling and references both `call_mgmts` and `label_mgmts`. Nothing in this drop assigns labels yet, so the table is primed but unused.
- `convertTranscriptionToString()` rewrites the transcript into HTML by matching participant phone numbers back to `users.company_phone`; the transcript that lands in `call_mgmts.transcript` is therefore a formatted snippet ready for the Angular console.
- Recordings default to the first URL returned by `/call-recordings/{id}`. If OpenPhone stores multiple legs per call the rest of the URLs are ignored today—a future enhancement opportunity.

#### Webhook ingestion & label taxonomy

- `CallMgmtRepository::handle()` is the unverified webhook endpoint for OpenPhone’s Events API: it branches on `call.completed`, `call.recording.completed`, `call.transcript.completed`, `call.summary.completed`, `message.received`, and `message.delivered`. Each event lands in `call_mgmts`, so historical calls and inbound/outbound SMS share the same reporting table.
- Responses enrich incomplete records: if the `call.completed` payload arrives with a blank `from_number`/`to_number`, the repository looks up `OpenPhoneNumber::number` by `phoneNumberId` and backfills whichever side is missing. Transcript events render to HTML (with caller names resolved via `users.company_phone`), summaries become `caption`, recordings drop the first media URL into `recording_url`, and messages store the body in `message_body`.
- `LabelMgmtRepository` exposes a shared taxonomy for both Gmail and OpenPhone tagging. `LabelMgmt` rows include flags (`is_phone`, `is_email`, `is_gmail`) plus optional parent links (`base_label_id`) when mirrored from Gmail. Phone-only lists (`type=1` calls) filter out the Gmail parent so voice ops can pick tags without sifting through email labels.
- `LabelCall` is the join table `CallMgmtRepository::assignLabelToCall()` writes to after office staff tag a conversation. Because it hard-deletes previous rows before inserting new ones, bulk relabeling is an overwrite—not additive.
- Reporting queries (`CallMgmtRepository::getAllRecord()`) expose the same filters the Angular console expects: direction buckets (inbound/outbound/missed/message), label filters via `label_ids[]`, free-text search that hits `call_mgmts`, `users`, and `clients`, bi-directional phone filters (normalized with/without `+`), date ranges, pagination, and employee phone filters fed from UI multi-selects. Returned rows arrive with derived properties (`date`, `time`, `direction_no`, `labels[]`, resolved user names) so the DataTable can render everything without extra AJAX calls.

| Event type | Repository behavior | Columns touched |
| --- | --- | --- |
| `call.completed` | Computes duration/status, normalizes direction, fills voicemail URL, and seeds timestamps even when one side of the call number is missing. | `direction`, `status`, `started_at`, `completed_at`, `duration_seconds`, `voicemail_url`, `from_number`, `to_number` |
| `call.recording.completed` | Upserts the first media asset returned by OpenPhone. | `recording_url` |
| `call.transcript.completed` | Rebuilds speaker-labelled HTML using `users.company_phone` matches. | `transcript` |
| `call.summary.completed` | Stores the first bullet in summary responses for list views/tooltips. | `caption` |
| `message.received` / `message.delivered` | Persists SMS/MMS payloads alongside voice events and tracks direction + delivery state. | `message_body`, `status`, `direction` |

| Label table | Purpose | Notable fields |
| --- | --- | --- |
| `label_mgmts` | Master taxonomy for Gmail + OpenPhone. | `is_phone`, `is_email`, `is_gmail`, `base_label_id`, `name` |
| `label_calls` | Pivot that ties multiple labels to a single call/message. | `call_id`, `label_id` (FKs) |

```mermaid
sequenceDiagram
  participant Webhook as OpenPhone webhook (call.* / message.*)
  participant Repo as CallMgmtRepository
  participant Label as LabelMgmt/LabelCall
  participant DB as call_mgmts / label_calls

  Webhook->>Repo: JSON payload (call.completed / message.received)
  Repo->>DB: upsert call_mgmts row (status, media, transcript)
  Repo->>Label: optional assignLabelToCall(callId, labelIds)
  Label->>DB: rewrite label_calls entries
  Note over Repo,DB: Transcript + summary events update same row
```

- `ScriptController::updateMissedCallNumbers()` backfills legacy “Missed Call” rows by pulling `callDetails()` via `OpenPhoneController`, then swapping `from_number`/`to_number` with the cached `open_phone_numbers.number`. This confirms operators already have tooling to correct earlier imports without touching SQL directly.
- There is no published Angular component yet, but the repository clearly expects DataTables requests with `dT=true`, meaning the eventual UI will likely mirror existing list screens (crew, rain-clock, etc.).

| Table | Source | Key columns | Notes |
| --- | --- | --- | --- |
| `open_phone_numbers` | `OpenPhoneController::phoneNumbers()` | `phone_id`, `number`, `name`, `processed` | Acts as a crawl queue; `processed` cycles 0 → 2 → 1 per line. |
| `call_mgmts` | `OpenPhoneController::importCallsByPhoneId()` | `call_id` (unique), direction/status/timestamps, media URLs | Holds both call and message events; foreign key to `label_mgmts`. |
| `label_calls` | (future UI) | `label_id`, `call_id` | Enables multiple tags per call. |

#### Operational observations

- `getAllCallsByPhoneId()` still contains a hard-coded participant override (`$stringNumbers = ['+19897800644'];`), which means manual troubleshooting will silently ignore every other participant. The artisan command does not hit this branch, but leaving the stub in production is risky.
- `OpenPhoneController` instantiates the repository directly instead of receiving it via DI, so config changes require full redeploys and make automated testing harder.
- No Angular module calls these endpoints yet (searching the SPA for “OpenPhone” returned nothing). That suggests this ingestion currently powers back-office analytics only; once a UI ships we need to document the routes, payload shapes, and label workflows they expect.
- The API key is passed exactly as configured (no `Bearer` prefix). Rotations must keep that format or every request will begin returning 401 even though the key technically matches.

### RainClock & JobClock Coordination

- RainClock logic currently surfaces through the JobClock ecosystem: `AssignFutureRainClock` calls `JobClockRepository::updateClockFromCron()`, `RainClockLog` tracks keyfob scans tied to job clocks, and placeholder controllers (`RainClockLogController`, `WifiRainClockController`) expose the data for future API wiring.
- `JobClockRepository` is massive (1.4k lines) and already computes derived properties such as location strings, service badges, and crew assignments for DataTables responses; RainClock automation hooks should reuse those helpers rather than duplicating logic in the Python workers.
- Models like `WifiRainClock` and migrations dated Feb–Jul 2025 (`create_rain_clock_logs_table`, `create_wifi_rain_clocks_table`, `create_future_clock_assignments_table`) confirm that RainClock data is first-class in this Laravel DB, so the Python `rainclock/` scripts must sync against these tables via REST or direct DB access.
- Wi-Fi provisioning is centralized in `app/Http/Controllers/WifiCredentialsController.php` + `app/Repositories/WifiRepository.php`. The `assignCredentialsToRainClock` method maps Wi-Fi SSIDs to specific job clocks, while `checkWiFi` dumps every credential (nickname, SSID, password, priority, hidden flag) for device polling—most likely the endpoint RainClock hardware hits before attempting a site check-in.
- DataTables feeds for the Angular rain-clock grid hit `JobClockRepository::index()` via `/job-clock-grid?dT=true&active=1`, which stitches together `job_clocks`, `client_locations`, and `job_items` to render badges for every service tied to a device. The same repository powers modals (edit, assign/reassign, add services) because `show()` preloads `selectedServices` vs `notSelectedServices` arrays that the Angular `AddServicesComponent` binds to.
- Service assignment flows (`updateMultiple`, `assignReassignJobClock`, `UnassignJobClock`) always write a `JobClockHistory` row with timestamps, service CSVs, and old/new location metadata. When schedulers stage devices in advance, they submit `is_future=1` payloads which create `FutureClockAssignment` rows until `updateClockFromCron()` picks them up; that cron helper replays the same repository update path and flips the future assignment’s `status` so it won’t run twice.
- `JobClockRepository::updateMultiple()` also has explicit branches for historic corrections (`is_past=1`) and live reassignments. Past corrections recalc `TimeCardLabourAccured`, append `TimeAccuredChangeHistories`, and update any open timecards before logging the multi-job move with `multiple_old_job_id`. Live updates unassign the device, reattach all selected `job_items`, cascade client-location swaps, and close the previous `JobClockHistory` window by stamping `end_date` on the latest row tied to the last job.
- DataTables feeds for the Angular rain-clock grid hit `JobClockRepository::index()` via `/job-clock-grid?dT=true&active=1`, which stitches together `job_clocks`, `client_locations`, and `job_items` to render badges for every service tied to a device. The same repository powers modals (edit, assign/reassign, add services) because `show()` preloads `selectedServices` vs `notSelectedServices` arrays that the Angular `AddServicesComponent` binds to.
- Service assignment flows (`updateMultiple`, `assignReassignJobClock`, `UnassignJobClock`) always write a `JobClockHistory` row with timestamps, service CSVs, and old/new location metadata. When schedulers stage devices in advance, they submit `is_future=1` payloads which create `FutureClockAssignment` rows until `updateClockFromCron()` picks them up; that cron helper replays the same repository update path and flips the future assignment’s `status` so it won’t run twice.
- RainClock Wi-Fi provisioning end-to-end:
  - Admin users manage SSIDs via the Angular SPA (DataTables feed triggered through `WifiCredentialsController@index`). `WifiRepository::store()` persists nickname, password, `is_active`, and metadata into `wifi_credentials`.
  - When a RainClock is staged for a site, the SPA calls `assignCredentialsToRainClock` with `rain_clock_id` + `credential_ids`; Laravel upserts rows in `wifi_rain_clocks` so each device knows which SSIDs should be prioritized once deployed.
  - Field devices call `GET /api/check-wifi` (public, no JWT) by executing `extracted/rainclock/wifi.py` or `wifi2.py`. Those scripts pull every active credential, respect `priority`/`hidden` flags, and rewrite `/etc/wpa_supplicant/wpa_supplicant.conf` via `wpa_cli` before restarting `wpa_supplicant@wlan0` and running `dhclient`.
  - Configurable values (device ID, API base URL, audio cues) live inside `extracted/rainclock/config/app.txt`, which RainClock firmware refreshes during OTA updates (`check_for_updates.py`).
  - `WifiCredentialsController@checkWiFi` (`extracted/laravel/app/Http/Controllers/WifiCredentialsController.php`) simply selects *all* rows, emits each credential as `{nickname, ssid, password, priority, hidden, active}`, and never filters by `is_active` or scrubs plaintext passwords. If SSIDs are disabled in the UI they still flow to every device until deleted from the table.
  - `WifiRepository::assignCredentialsToRainClock` rewrites/creates a single `wifi_rain_clocks` row per credential. There is no “detach” workflow, so reassigning a credential to a new clock automatically steals it from the previous unit—useful for staging but worth documenting for schedulers.
  - Angular wrappers live in `src/app/services/wifi.service.ts`. CRUD hits `/wifi-credential` for DataTables pages, `getAllCredentials()` hydrates dropdowns elsewhere in the SPA, and `assignRainClockToCredentials()` posts the `{rain_clock_id, credential_ids[]}` payload. No dedicated Wi-Fi module exists yet; these helpers are consumed inside the RainClock modals listed earlier.

```mermaid
flowchart LR
    A[Angular Admin UI<br/>Wifi credentials screen] -->|CRUD via JWT| B(WifiCredentialsController@index/store)
    B -->|persist| C[(wifi_credentials table)]
    A -->|Assign to RainClock| D(WifiRepository::assignCredentialsToRainClock)
    D -->|map| E[(wifi_rain_clocks table)]
    subgraph Device Fleet
        F[wifi.py / wifi2.py]
        G[Raspberry Pi wpa_supplicant]
    end
    F -->|GET https://smeapp.hiero.dev/api/check-wifi| H(WifiCredentialsController::checkWiFi)
    H -->|returns active SSIDs| F
    F -->|writes config| G
```

- Because `checkWiFi` skips authentication, document any IP allowlists or API keys expected at the edge; otherwise, malicious actors could scrape SSIDs/passwords. If ops later decides to lock it down, we need to coordinate with RainClock firmware so it can send service tokens without breaking provisioning.

### Field Crew Scheduling & Calendar Hooks

- `extracted/laravel/app/Repositories/CrewRepository.php` (1k+ LOC) is the clearinghouse for foremen, crew members, and Google Calendar IDs. The `index` method feeds DataTables with each crew plus a rendered badge list of the last three members, giving Angular everything it needs for roster modals without a second query.
- `show($id)` hydrates a full crew profile: it pulls the assigned foreman, merges current members with unassigned employees of type 5/6, appends `(F)` labels for foremen, and exposes an `otherForemen` collection so UI workflows can escalate temporary leads. Any future automation that needs crew context should call this repository instead of joining `crew_members` manually.
- `update()` not only swaps `foreman_id` and member rosters, it ripples the change into every `JobItem` tied to that crew (except completed status 6 records) and persists an optional `google_cal_id`. That means calendar sync jobs can look directly at `crews.google_cal_id` to map field events onto a shared calendar.
- `store()` accepts `memberIDs` from the SPA and creates each `CrewMember` row inside the same transaction, ensuring the crew dashboard stays consistent with job/foreman assignments. For deeper change-tracking, review the `CrewEmployeeChangeLog` model referenced at the top of the repository.
- `extracted/laravel/app/Models/CrewEmployeeChangeLog.php` + `app/Http/Controllers/CrewEmployeeChangeLogController.php` exist but the controller is empty and no repository calls the model, so the intended audit trail for crew transfers currently has no write path. If the Angular UI expects historical crew moves, we need to wire `CrewRepository::update()` (or queued jobs) to persist these logs.

### Job Readiness Checklists & Service Segmentation

- `extracted/laravel/app/Repositories/CheckListJobRepository.php` governs every checklist attached to a job. On first load, `getCategorywiseCheckListJob($jobId)` copies defaults from `CheckListMaster` into `CheckListJob`, grouped by `CheckListCategory`, so schedulers always see a baseline QA template even if the job is brand new.
- Checklist rows can apply either to all services or a subset: the repository accepts a `services` array, flips `is_all_service`, and stores a CSV so later formatting routines can explode IDs back into `Service` models. Use `formattedChecklistItemJob()` when you need the human-readable category name, completion flag, service list, and the derived `operation_name` (Added/Edited/Deleted).
- Every create/update/delete action writes an immutable `CheckListHistory` record with both the old and new values plus `operation_by`/`operation_date_time` pulled from `JWTAuth::user()`. If we need to audit who toggled readiness before a crew roll-out, this history table already has the context.
- Deleted items are soft-dropped with a matching history entry (operation 3). Because the repository wraps each change in JWT auth, headless automation should impersonate a service user before trying to mutate checklists.
- `extracted/laravel/app/Repositories/CheckListMasterRepository.php` defines the templates that job-level checklists clone: it merges three distinct payload arrays (`documents_details`, `financial_details`, `responsibility_details`) inside `multyStore()`, enforces the same "all services" toggle logic, and exposes `getCategorywiseCheckList()` so admins can curate master categories before jobs inherit them. Start here when you need to adjust the default QA items that new jobs receive.

### Job Cancellation & Revival Lifecycle

- `extracted/laravel/app/Repositories/JobCancelRepository.php` ties together jobs, leads, documents, and customer-facing commentary. When a cancellation is stored, it stamps the job with `is_cancelled`, bumps the associated lead via `LeadRepository::leadChangeStatus`, and renders an HTML block into `MasterComment` so the job timeline shows the decision, charge amount, and downloadable evidence.
- Attachments arrive as relative paths inside the request `docs` array; the repository persists them to `job_cancel_docs` and renders CloudFront links with iconography chosen by `CommonRepository::isImageFile`. Capture these URLs if RainClock or Angular needs to display proof-of-loss paperwork later.
- `reviveJob($jobId)` enforces a configurable cooling-off window by reading `Setting::revive_days`, comparing against `cancel_date`, and only clearing `is_cancelled` when the request lands inside that SLA. Once revived, the lead status flips to 12 (Sold) and another timeline comment records the action.
- All pathways require an authenticated JWT user. If we later broker API access for Jarvis or other automation, we’ll need to supply a system account so cancellations stay attributable.

### Audit Trails & One-Click Undo

- `extracted/laravel/app/Repositories/AuditTrailRepository.php` wraps the OwenIt auditing package already wired into the models. `getRecentAuditTrails($page, $userId, $type)` paginates by 10, stitches in designation data, and decorates each audit row with `change_name`/`change_url` pairs (e.g., `/jobs/single-job/{id}`) so the frontend can deep-link straight into the affected record.
- The repository inspects `auditable_type` to derive the snake_case table name, loads the changed record via `DB::table`, and caches the friendly names (display ID, client full name, etc.). If we add new auditable models, double-check this switch block so links stay accurate.
- `undoChange($auditId)` replays the opposite of each event: deletes for `created`, fill old values for `updated`, restores soft-deleted rows for `deleted`. Because it instantiates the underlying model via `auditable_type`, any model we want to support undo must use soft deletes and audit logging.
- To expand visibility beyond the recent ten events, uncomment or adapt the DataTables-driven method included at the bottom of the file—it already shows how to expose column-level change diffs for UI consumption.

### RainClock Keyfobs & Punch Telemetry

- `extracted/laravel/app/Repositories/KeyfobRepository.php` issues every RFID credential RainClock devices understand. During `store()`, it generates a composite `keyfob_id` (`1-<cost_code>-<timestamp>`), translates cost-code IDs into user-facing labels (IN/DRIVE/ROOF/SHOP/OUT/MAINTENANCE/WRITE-MODE), and immediately resolves `writerJobClock->number` so the SPA can confirm which physical clock programmed the badge. RainClock firmware later calls `changeIsWritten()` and `getUnWrittenKeyfobByJobClock()` to mark when a batch has been flashed—see `extracted/rainclock/rm1.py` for the Pi-side polling logic.
- `extracted/laravel/app/Repositories/JobClockLogRepository.php` ingests each punch (`createPunchLog`) by deduping on keyfob, timestamp, and employee before persisting an auditable `JobClockLog`. `getPunchLogsByJobClockId()` then groups rows by date → RainClock → punch type, resolves employee names from `users`, and back-fills cost-code labels via the same Keyfob repository so Angular dashboards can replay a punch timeline without extra queries.
- `extracted/laravel/app/Repositories/JobClockHistoryRepository.php` chronicles every RainClock assignment, move, and service addition. `show()` fans out relationships (job display IDs, old/new client locations, service arrays, formatted timestamps, `created_by` names) while `getHistoryByJobClock()` packages the entire timeline for a specific device. This is the best entry point for reconstructing which jobs a RainClock touched across its life cycle.
- Both history and log repositories lean on JWT auth and SoftDeletes; any backend automation that replays punches or migrations should reuse these helpers instead of writing directly to `job_clock_logs` or `job_clock_histories`.

### Calendar Catalog & Sync Targets

- `extracted/laravel/app/Repositories/CalendarMasterRepository.php` maintains a lightweight registry of Google Calendar assets with `category`, `name`, `cal_id`, and optional `file_url`. Even though the repository supports CRUD/DataTables, nothing in this drop references it yet, so deployments need to confirm whether calendar IDs are loaded here or hard-coded elsewhere before we hook more crew scheduling logic into Google APIs.
- The underlying model (`app/Models/CalenderMaster.php`) exposes soft deletes and fillable fields but no relationships, reinforcing that this table is a simple lookup. If we expect RainClock assignments or crew updates to sync to specific calendars, we should ensure `crews.google_cal_id` matches one of these `cal_id` records and document the mapping.
- `app/Http/Controllers/CalenderMasterController.php` does nothing beyond proxying requests into the repository (with `show()` oddly ignoring the `$id` argument), and no other controller/service imports it. Until we receive `routes/*.php` or Angular components that hit `/calendar-master` endpoints, treat this registry as unused metadata.
- Ops context: the team reports that Google Calendar sync was built but strategically disabled mid-season to avoid migration risk. They believe the Laravel side is "ready to go" and just needs to be turned on, implying the missing pieces are deployment toggles—cron/webhook activation, credential seeding in `calender_masters`, and UI switches—not additional code. Capture the required env flags, cron entries, and rollout plan before attempting to re-enable it.

### RainClock API Controllers & Auth Flow

- `app/Http/Controllers/JobClockLogController.php` and `JobClockHistoryController.php` are thin wrappers around their repositories; every action—from DataTables feeds to `getPunchLogsByJobClockId`/`getHistoryByJobClock`—runs through those helper classes. Once `routes/api.php` arrives, confirm these controllers sit behind JWT middleware so RainClock firmware keeps using the legacy `rm1.py` token-polling workflow rather than an unauthenticated path.
- `RainClockLogController.php` still contains only stub methods, so any `/rain-clock-logs` endpoint exposed to Angular or hardware would 404 without manual overrides. Given that the Python agents hit `/api/rm-check` and `/api/logs-archive`, expect those routes to live elsewhere (likely under `TimeCardController`/`WifiCredentialsController`); document them once `routes/api.php` becomes available.
- Controller naming style mirrors the repositories (CamelCase with explicit suffix)—consistent with offshore Laravel teams we’ve seen before—so searching for `JobClockLogController`/`JobClockHistoryController` is the fastest way to discover new RainClock endpoints.

### Job Contracts, Change Orders & Lead Quotation Sync

- `extracted/laravel/app/Repositories/JobContractRepository.php` orchestrates every contract artifact tied to a job item. `index()` filters out "Actual" (type 3) records when they already exist, renders contract dates, resolves service names via `JobItemRepository::show()`, and labels each row as Permit (1), Estimate (2), Actual (3), or Total Amount (4) for the Angular grids.
- `store()` enforces JWT auth, toggles `has_actual` for Actual/Permit/Total types, and either updates an existing record (`job_contract_id`) or creates a fresh `JobContract`. It then inserts a matching `JobContractDetail`, uploads supporting files into `job_contract_documents`, and—crucially—mirrors the amount into the quoting engine by creating/updating `LeadQuotationService` rows (flagged `is_change_order=1`, `add_on=3`) under the leader’s active quotation. This keeps the CRM’s change-order math aligned with job-level contracts.
- When showing a contract, the repository stitches in formatted service names, separate Estimated vs Actual detail blocks (each enriched with crew names), and all associated documents. Type 4 (Total) contracts skip the job-item lookup and instead act as a roll-up with attachments only. Use this method anytime the front end needs a single payload containing both estimated vs actual crew data and supporting files.
- Because the repository injects contract amounts back into `LeadQuotationService`, any downstream reporting (deposit queues, forecasting) should reuse quotation tables rather than duplicating contract sums. To hook automation here, follow the dependency chain: `JobContractRepository` → `LeadQuotationRepository::getAllLeadQuotationsByLeadId()` → `LeadQuotationService`.

### Financial Deposits & Job Payments

- `app/Http/Controllers/DepositQueueController.php` and `app/Repositories/DepositQueueRepository.php` manage the paper-check workflow that bridges jobs to bank deposits. Filters enforce sliding date windows (last 8 or 31 days, or a manual range capped at 2025-01-01) before calling `getPendingDepositQueue` to surface undeposited cheques.
- When deposits are created, the repository stamps each `job_payments` row with `deposit_queue_id` and `date_deposited`, uploads check images (`DepositQueueImage`), and enriches responses with job display IDs plus formatted client addresses sourced from `ClientLocation`. That means Angular only needs to hand over selected `pay_ids`; the heavy lifting and formatting live server-side.
- For historical data or audit packages, `getFormattedSingleDepositQueue` composes a printable artifact by reusing `JobPaymentRepository::getFormattedPayDetails`, summing total checks, and formatting currency via `CommonRepository::IND_money_format`.
- These controllers are the reference point for any Jarvis-era cash handling—future agents should keep an eye on migrations such as `2025_05_30_044415_create_deposit_queues_table.php` and any new policy tables under `database/migrations/2025_05_30_*`.
- Pending queue retrieval starts with `JobPayment` rows that have `disposition=1`, `pay_mode='Cheque'`, and no `deposit_queue_id`. The controller coercively bounds manual date filters so nothing earlier than 2025-01-01 is requested, then supports optional `job_id` and `client_id` filters for field teams reconciling a single customer. Avatar data (`client_name`, `location`, `received_date`) is stitched in via `ClientLocation` lookups and Carbon formatting.
- Submitting a deposit requires JWT auth (`store()` calls `JWTAuth::user()`), and there’s even a `$fromScript` override path for backfilled data. Each deposit bundles check images, sums, and counts, and `getDepositQueue()` rehydrates entire bundles (including receipt metadata and thumbnails) so finance can export or print directly from the API response.

### Payroll & Timecard Processing

- `app/Http/Controllers/TimeCardController.php` exposes dozens of helper endpoints (job/employee lookups, dispute management, payroll exports, mark-paid flows) while deferring all calculations to the 6,500-line `TimeCardRepository`. This repository is the canonical source for overtime math, pay matrix lookups, RainClock check-ins, and dispute auditing.
- `services/time-card.service.ts` is the Angular map for everything in that controller: it includes CRUD helpers (`/time-card`, `/multiple-time-insert-by-employee`, `/multiple-time-insert-by-job`), approval endpoints (`/approve-time`, `/change-time-card-status`, `/employee-wise-mark-time-card-paid`, `/delete-time-card`, `/over-write-time-card-accrued`), filters (`/jobs-for-time-card`, `/employees-for-time-card`, `/get-card-detail-by-employee`, `/get-card-detail-by-job`, `/get-card-details-for-job-details`, `/get-employees-for-job-time-card`), payroll utilities (`/get-pay-dates`, `/get-pending-payroll-by-employee`, `/get-time-card-by-id`, `/get-labour-details`), and punch/match APIs (`/rm-check-web`, `/match-punch`, `/store-temporary-punch`, `/store-temporary-out-punch`, `/get-last-punch`, `/get-temp-time-card-msgs`, `/get-formatted-time-card`, `/get-formatted-time-card-for-match`). Every component in `pages/time-card/` binds directly to these methods, so tracing UI behavior back to Laravel simply means mirroring the endpoint string.
- Several of those punch/match endpoints (`/rm-check-web`, `/match-punch`, `/store-temporary-punch`, `/store-temporary-out-punch`) are not discoverable anywhere in the current PHP files because `routes/api.php` is missing. We can see their consumers (`TimeCardController::checkinFromWeb`, `TempTimeCardMessageController::getTempMsgsByTimeCard`, `TimeCardRepository::getTimeCardForMatch()`), but we still need the route file to confirm middleware, HTTP verbs, and whether RainClock web punches bypass JWT.
- `TimeCardRepository::calculationOfEmpPay` blends hourly rates from `EmployeeRepository::getHourlyPayRateOfEmployee` with NA1/NA2 overtime rules defined in `settings`; it inspects prior cards per day or week to know when to start paying the NA1 multiplier, and it checks the `na2_holidays` table for premium weekends/holidays.
- The repository also ties RainClock hardware into payroll: functions such as `checkIn`, `checkinFromWeb`, `calculateClosingTime`, and `timeCardMarkPaid` use `JobClock`, `JobItem`, `Keyfob`, and `TempTimeCardMessage` models to reconcile physical scans with cost codes and job items. If RainClock Python scripts need new status codes, this file is where to thread them.
- `PayrollRepository` (see `app/Repositories/PayrollRepository.php`) is the cycle engine behind those pay-period pickers. `generatePayrolDatesAndSave()` auto-builds biweekly windows by walking forward from the `settings.payroll_start_date`, while `getPayrollYears()`/`getPayRollDateByYear()` keep the UI dropdowns populated and highlight the current cycle. `getPayrollQueue()` reuses `TimeCardRepository::getEmployeesForTimeJob()` to pre-create `PayrollEmployee` rows and aggregate totals (minutes, pay, shift counts, disputes) for each worker inside a selected cycle.
- `generateDaywiseByEmployee($empId,$stDate,$endDate)` currently ignores its `$stDate/$endDate` arguments and always forces `2025-01-01` through `2025-02-28` when calling `generateDaywisePayRollByEmployee()`. That hard-coded window means historic exports will quietly return February 2025 data regardless of the requested range—something we need to flag to the upstream team.
- Pending payroll APIs (`getPendingPayroll`, `getPendingPayrollByEmployee`) aggregate `TimeCard` rows that still lack approvals or payouts; once Angular has wired UI filters, Jarvis could reuse those queries to monitor payroll drift.
- Disputes flow through `app/Http/Controllers/TimeCardDisputeController.php` + `app/Repositories/TimeCardDisputeRepository.php`. Angular launches disputes via `store()`, which creates a `TimeCardDispute`, flips the parent `TimeCard.dispute_status`, and auto-inserts the first `TimeCardDisputeComment` (tying `job_id`, `time_card_id`, `comment`, and `time_card_dispute_id`) so managers have a threaded history.
- The repository tracks a multi-state lifecycle: status 1 (submitted) can become 2 (accepted as-is, meaning `claimed_start_time`/`claimed_end_time` overwrite the TimeCard), 3 (declined, no time change), or 4 (custom adjustment where management supplies `custom_start_time`/`custom_end_time` plus a new cost code). Each resolution path calls `TimeCardRepository::changeStTimeEndTime()` and eventually `savetimeCardPayFromTimeCard()` to recalc pay before setting `final_time` (1=original, 2=employee claim, 3=custom compromise).
- Because `changeDisputeStatus()` enforces non-null claimed/custom times and reuses `TimeCardRepository` methods, RainClock corrections automatically recompute payroll, ensuring NA1/NA2 overtime and cost-code billing stay consistent without manual edits elsewhere. Any automation that touches disputes should call this repository instead of writing to `time_card_disputes` directly, or the payroll recalculation will be skipped.
- Conversation logging lives in `app/Http/Controllers/TimeCardDisputeCommentController.php` + `app/Repositories/TimeCardDisputeCommentRepository.php`. When a user (employee or management) posts a follow-up, the repository links it to the `TimeCard` and auto-populates `job_id`, `comment_user_id`, and `base_comment_id` (the first, non-management record becomes the base for threading). `getAllDisputeCommentByTimeCard()` then splits views by `is_management`, formats each comment with profile/role info (`designations` join), and nests all replies under the root entry so Angular can render Slack-style timelines.
- `TimeCardMatchRepository.php` plus the Angular `pages/punch-clock/match-punch/match-punch.component.ts` power the manual punch-matching drawer. When office staff launch the drawer, Angular preloads `/get-formatted-time-card-for-match`, hydrates job/service selects, and replays start/end times with moment.js. Submitting the form hits `/match-punch` (repository `store()`), which grabs the JWT user, creates a draft `time_card_matches` row, and later pairs it with a job/service selection. `getLastInPunch()` and `storeOutPunch()` auto-calculate live durations by diffing Carbon timestamps before formatting them through `TimeCardRepository::convertMinuteToFormattedTime()`. There is still no `TimeCardMatchController.php` in this drop, so the actual route bindings remain hidden until `routes/api.php` ships.
- `TempTimeCardMessageController::getTempMsgsByTimeCard()` backs the `/get-temp-time-card-msgs` endpoint so supervisors can review scratchpad comments employees left while resolving a mismatch. The controller simply returns `TempTimeCardMessage` rows ordered by `updated_at`, which means the Angular UI is pulling straight from the same table TimeCardRepository touches during dispute workflows.
- **Needs Match queue:** The DataTables view in `extracted/angular/src/app/pages/punch-clock/un-matched-punch-list/un-matched-punch-list.component.ts` posts server-side queries to `/get-un-matched-time-cards` and renders each row with employee, client, job display ID, service, punch type, and formatted in/out timestamps plus buttons to open the scratchpad modal or the match drawer. The endpoint resides in `TimeCardController::getUnMatchedTimeCard` (`extracted/laravel/app/Http/Controllers/TimeCardController.php`) and simply calls `TimeCardRepository::getUnMatchedTimeCard` (`extracted/laravel/app/Repositories/TimeCardRepository.php`). The repository fetches every `time_cards` row flagged `is_matched = 0`, runs each through `getFormattedTimeCard`, then pipes the collection into `Yajra\DataTables`, so Angular receives the same derived metadata other payroll drawers already trust. Because the helper formats the entire unmatched set before DataTables slices it, large backlogs will load every row into PHP; call this out to the upstream team if the grid starts lagging so they can paginate closer to the DB.
- `time-card-details/time-card-details.component.ts` drives the weekly approval UX: it tracks `selectedTimeCardIdsForApprove`, exposes “select all day” helpers that only include `foreman_approval_status==0`, opens Metronic drawers by name via `DrawerStore`, and wires the add/edit/dispute modals to `TimeCardService`. Its `loadEmpDetails()` call hydrates `weeklyReports` with `/get-card-detail-by-employee`, then toggles `weeklyCardDetails`, pay-period drawers, and dispute drawers without reloading the page—explaining why Laravel’s `TimeCardController::weeklyCardDetails` returns nested `cardDetails` collections instead of one flat list.
- `ApprovePayHistoryController`/`ApprovePayHistoryRepository` back the `/approve-history-grid` DataTable surfaced in Angular; the repository joins employees, approvers, and jobs, formats approval timestamps/amounts, and exposes paid vs pending badges so payroll staff can audit every mass approval executed through the SPA.
- `TempTimeCardMessageController::getTempMsgsByTimeCard()` provides the `/get-temp-time-card-msgs` endpoint referenced by the Angular drawers whenever someone wants to review the scratchpad comments created during a manual punch or disputed edit. Because it simply orders by `updated_at`, a future enhancement should add pagination before the table grows large.
- `TimeCardDisputeCommentRepository::store()` requires an authenticated user via `Auth::user()`, so RainClock hardware or automation can’t post comments anonymously. If we need system-generated updates (e.g., Jarvis posting verdicts), provision a service account and reuse this repository to keep history consistent.

#### Temporary punch scratchpad & comments

- Manual web punches (`extracted/angular/src/app/pages/punch-clock/punch-clock-new/punch-clock-new.component.ts`) force schedulers to enter at least one comment before calling `/rm-check-web`. Each entry is timestamped client-side (`commTimeUTC`) and posted as `comments[]` so Laravel receives both the punch payload and the scratchpad context explaining why the entry is unmatched.
- `TimeCardRepository::checkinFromWeb()` (`extracted/laravel/app/Repositories/TimeCardRepository.php`) now loops through `$input['comments']` and persists each note as a `MasterComment` (type 3) tied to the job/lead/time card. The legacy `TempTimeCardMessage` table is no longer touched when new manual punches are submitted. A one-off helper (`extracted/laravel/app/Http/Controllers/ScriptController.php::copyTempCommentToMasterComment()`) exists to migrate historic scratchpad entries into `master_comments`.
- The read path was never updated: `TempTimeCardMessageController::getTempMsgsByTimeCard()` continues to back `/get-temp-time-card-msgs`, Angular’s Needs Match modal still calls that endpoint (`un-matched-punch-list.component.ts#getTimeCardMsgs`), and `TimeCardRepository::getFormattedTimeCard()` still attaches `$timeCard->temp_msgs` from the deprecated table. Because no writer populates `temp_time_card_messages` anymore, the modal shows “No message found” even though `master_comments` contains the required audit trail.
- Elsewhere in the repo we already pivoted: `TimeCardRepository::calculateTimeDiffOutPunch()` and the dispute drawers read the `master_comments` thread, so the scratchpad is visible when resolving punches but missing inside the Needs Match list. We either need to retire the old endpoint/table or update `/get-temp-time-card-msgs` to proxy the `master_comments` data the UI now depends on.

#### Change History & Labour Accrual Controllers (Unimplemented)

- `app/Http/Controllers/TimeCardChangeHistoryController.php` and `TimeCardLabourAccuredController.php` still ship with empty REST stubs. No repositories currently call them, and there is no DataTable or API route referencing these controllers inside the tarball.
- Timecard recalculations already write to `time_accured_change_histories` and `time_card_labour_accured` via repository helpers, so the controllers were likely intended to expose audit feeds or labour summaries to Angular. Without implementations (or route bindings) the SPA cannot surface those datasets yet.
- Request future drops to either remove the unused controllers or wire them to repositories so we can document the intended payloads and middleware. For now, treat labour-accrual history as a backend-only artifact embedded in payroll recalcs.

### Pay Matrix & Payroll Queue Intelligence

- `app/Repositories/PaymentMatrixSettingsRepository.php` is the knobboard for wage policy. Each record carries minimum wage, hazard pay, safety pay, inflation %, weighted-move multiplier, effective start/end dates, and an active `status`. When a new config is stored, it defaults missing values (10.10/hr min wage, 1/1.55 multipliers, 2.5% inflation) and automatically flips all older rows to inactive. Anything invoking `PaymentMatrixSettings::where('status',1)` therefore always receives the latest policy without manual cleanup.
- `app/Repositories/PayrollRepository.php` drives everything from cycle creation to employee payout summaries. `generatePayrolDatesAndSave()` seeds bi-weekly windows (Week1 + Week2) starting from `settings.payroll_start_date`, while `getPayrollYears()` and `getPayRollDateByYear()` keep Angular’s dropdowns current. Downstream, `getPayrollQueue($payrollId)` collates every employee who clocked time in that cycle, ensures a `PayrollEmployee` stub exists, and aggregates totals: hours, pay, adjustment minutes, pending vs approved shifts, and dispute counts—ready for accounting approvals or exports.
- Employee-level breakdowns reuse `TimeCardRepository::getTimeCardDetailsByEmployee()` and `getEmployeesForTimeJob()`, so any new payroll automation (Jarvis alerts, variance dashboards) should build on these helpers rather than re-querying `time_cards` directly. They already honor dispute statuses (`dispute_status` 0/2 only) and convert minutes to formatted hour strings via `CommonRepository::convertMinuteToFormattedTime()`.

### Scheduling & Automation Gap (Revisited)

- Another repo-wide search for `schedule(`, `cron`, `systemd`, and `artisan schedule:run` returned zero hits, reaffirming that all recurring jobs (Gmail watcher refresh, OpenPhone imports, RainClock assignments, Google Calendar sync) are triggered outside this drop. To document or re-enable those automations we need the actual crontab/systemd definitions plus any env toggles they expect; please pull those from ops so this section can describe the activation path.

### RainClock Device Stack & Python Mirror

- The hardware agent lives under `extracted/rainclock/`. Configurable values (job clock ID, API base URL, alert sounds, keyfob write lists) sit in `extracted/rainclock/config/app.txt`, pointing every scanner to `https://stormmaster.online` with audio cues for ready/success/error states. This makes it clear RainClock units poll Laravel endpoints directly rather than a separate middleware layer.
- Python scripts such as `archiver.py`, `wifi.py`, and `wifi2.py` (plus a bundled `requirements.txt`) likely manage OTA updates, Wi-Fi provisioning, and offline caching. When correlating behavior between the PHP and Python sides, start by diffing these scripts against `WifiCredentialsController@checkWiFi` and the check-in endpoints inside `TimeCardController`.
- Because the RainClock folder is versioned alongside Laravel, we can trace cross-system contracts here without leaving the repo—use this to map out how devices authenticate, which endpoints they hit, and which assets (e.g., `music/*.mp3`) align with user feedback loops.
- `rm1.py` is the primary firmware loop: it watches PN532 keyfob scans, logs every punch (`log/punch_log-*`), and posts check-ins to `/api/rm-check` once it reads `jobclock_id` from `config/app.txt`. The same script toggles write mode via `/api/toggle-job-clock-write-mode`, fetches keyfob provisioning batches, and downshifts the Raspberry Pi into low-power mode between scans.
- The firmware keeps two operating states: **maintenance mode** (USB, Wi-Fi, LightDM, CPU @ 1.4 GHz) for onsite servicing, and **low power mode** (USB off via `uhubctl`, Wi-Fi down, CPU underclocked to 600 MHz, Bluetooth blocked). Keyfob scans from a special maintenance badge flip between the modes, while idle timers shut Wi-Fi down if no scans occur for 60 seconds to preserve battery/heat budgets.
- Rescue toggles come from `/api/check-rescue-mode?jobclock_id=…`; `rm1.py` polls this after registration and every failed attempt retries twice before defaulting to low power. If the API returns `is_rescue=true`, the device forces maintenance mode so ops can remote in.
- `config/app.txt` also stores comma-delimited `write_keyfobs` and `maintenance_keyfobs`; `rm1.py` reads them at boot to know which badges should toggle write mode vs. maintenance. There is no automatic refresh—the script never calls the maintenance/write export endpoint exposed by Laravel—so rotating those tokens still requires pushing an updated config file.
- `check_for_updates.py` automates that refresh: it clones/pulls `git@codebasehq.com:ascentspark/storm-master/smejobclock.git`, copies Python + music assets into `/home/rainmaker/Documents/rainclock`, merges any new config keys, then calls `/api/mw-keyfobs?timestamp={last_update}` to rewrite the `maintenance_keyfobs` / `write_keyfobs` CSVs plus the `last_update` watermark. After each pull it forces CPU clocks up for the update, back down to 600 MHz at the end, rewrites Wi-Fi networks via `/api/check-wifi`, and restarts both `rainmaker.service` and `umbrella.service`.
- Legacy `wifi.py` simply appends each returned SSID/password into `/etc/wpa_supplicant/wpa_supplicant.conf`, while the newer `wifi2.py` (and the updater helper) delete all saved networks before recreating them with priorities/hidden flags. Both scripts still hit `/api/check-wifi` anonymously.
- `archiver.py` packages log files under `logs/` into daily ZIPs and hits `/api/logs-archive`; it auto-enables Wi-Fi, uploads, then tears Wi-Fi down again (see `connect_to_hotspot`/`turn_off_wifi`).
- Both `wifi.py` and `wifi2.py` rehydrate `/etc/wpa_supplicant/wpa_supplicant.conf` using JSON from `/api/check-wifi`, respecting priorities/hidden SSIDs. The included `sudoersetup` file documents the exact sudo privileges RainClock units need (wpa_cli, dhclient, uhubctl, systemctl), which is useful when verifying future device hardening steps.
- `wifi2.py` (see `extracted/rainclock/wifi2.py`) already points at the production host `https://smeapp.hiero.dev/api/check-wifi` and calls it without any headers before issuing `wpa_cli add_network`/`set_network` commands. Because this helper runs outside the older `wifi.py` flow, it underscores how exposed the Wi-Fi credentials endpoint is today—anyone who can reach that URL can download SSIDs/passwords in clear text.

#### RainClock Device API Map (firmware → Laravel)

| Endpoint | Method | Firmware Caller | Payload / Purpose | Laravel coverage in drop |
| --- | --- | --- | --- | --- |
| `/api/rm-check` | POST | `make_punch()` in `extracted/rainclock/rm1.py` | `{timestamp, keyfob_id, jobclock_id}` RainClock punch events | `TimeCardController::checkin` → `TimeCardRepository::checkin` dedupes punches and populates payroll |
| `/api/toggle-job-clock-write-mode` | GET | `turn_on_jobclock_write_mode()` / `turn_off_jobclock_write_mode()` in `rm1.py` | `number=JOB_CLOCK_ID` and `mode=1 or 0` toggles write-mode flag so field staff can encode cards | `JobClockController::toggleJobClockWriteMode` flips `job_clocks.write_mode` |
| `/api/change-is-written` | POST | `update_write_status()` in `rm1.py` | `keyfob_id` to mark a card as flashed | `KeyfobController::changeIsWritten` → `KeyfobRepository::changeIsWritten` stamps `keyfobs.is_written` |
| `/api/get-un-written-keyfob-by-job-clock` | GET | `fetch_keyfob_code()` in `rm1.py` | `job_clock_id` query to pull pending cards | `KeyfobController::getUnWrittenKeyfobByJobClock` surfaces the repository helper |
| `/api/check-rain-clock-id` | POST | `validate_rain_clock_id()` in `rm1.py` | `{rain_clock_id}` registers a Pi and receives permanent ID | `JobClockController::checkRainClock` finds or autogenerates `job_clocks` rows |
| `/api/check-rescue-mode` | GET | `check_rescue_mode()` in `rm1.py` | `jobclock_id` query that flips devices into maintenance/rescue mode | `JobClockController::checkRescueMode` returns the `is_rescue` flag |
| `/api/logs-archive` | POST | `archive_logs()` in `rm1.py` and `archiver.py` | `multipart/form-data` ZIP of punch logs | `JobClockController::saveArchive` unzips logs and replays punches via `TimeCardRepository::checkin` |
| `/api/check-wifi` | GET | `wifi.py`, `wifi2.py`, `check_for_updates.py` | No payload; returns JSON SSID/password manifest | `WifiCredentialsController::checkWiFi` lists credentials (already noted) |
| `/api/mw-keyfobs` | GET | `check_for_updates.py` | Optional `timestamp` param; returns CSV lists for maintenance/write keyfobs plus `latest` watermark | Likely lives in `KeyfobController`; not present in this drop, so routing + auth unknown |

#### RainClock OTA Update Pipeline

```mermaid
flowchart TD
  cron(Crontab / systemd) --> updater[check_for_updates.py]
  updater --> gitpull[git@codebasehq.com:ascentspark/storm-master/smejobclock.git]
  updater --> mergecfg[Refresh config/app.txt templates]
  updater --> wifiPull[/api/check-wifi]
  updater --> keyfobPull[/api/mw-keyfobs?timestamp]
  updater --> wifiSetup[wifi2.py → wpa_cli]
  updater --> svcRestart[systemctl restart sme-* services]
```

- `extracted/rainclock/check_for_updates.py` is invoked by cron/systemd on every RainClock. It ensures the Pi stays on the latest firmware by `git pull`-ing `git@codebasehq.com:ascentspark/storm-master/smejobclock.git`, copying repo files into `/home/pi/Documents/rainclock/`, and rehydrating `.env`/`config` files from the previous deployment before merging in any fresh defaults from `sample_config/app.txt`.
- After code sync, the script calls `/api/mw-keyfobs?timestamp=<latest>` and swaps the CSV lists for `write_keyfobs` and `maintenance_keyfobs` inside `config/app.txt`. Because the Laravel controller nulls the timestamp today, every run rewrites the entire dataset even though the firmware is prepared to consume deltas.
- Wi-Fi profiles are refreshed by hitting `/api/check-wifi` (no auth headers), feeding the result through `wifi2.py`. That helper builds deterministic network blocks (priority, hidden flag, passphrase) and hands them to `wifi.py`, which shells into `sudo wpa_cli -i wlan0 add_network`/`set_network`/`enable_network`. The credentials live in plaintext on the Pi until the next pull.
- `setup_wifi()` also toggles mapper services via `sudo systemctl restart sme-jobclock.service` (plus related daemons like `sme-archiver`, `sme-sensor`). Privileges come from `extracted/rainclock/sudoersetup`, which grants `pi` password-less access to `systemctl`, `wpa_cli`, `uhubctl`, and the helper scripts; losing that file would strand OTA updates.
- Once the Wi-Fi stack restarts successfully, `check_for_updates.py` pings `/api/check-wifi` again to verify connectivity, plays status tones, and rewinds its log file so `archiver.py` can ship the run history back to Laravel.

#### RainClock Offline Archive Loop

- `rm1.py` logs every swipe to `log/punch_log-YYYY-MM-DD.log` via `log_punch()`, then immediately calls `archive_logs()` when the unit is online. That helper zips only the `punch_log*.log` files into `logs-upload/rainmaker-logs-<date>.zip` and POSTs it to `/api/logs-archive`; success tones play and the Pi deletes both the archive and source logs so storage does not grow without bound. If Wi-Fi is down, `clear_pending_punches()` schedules retries every 15 seconds until connectivity returns.
- A dedicated `archiver.py` daemon (version `2025091801`) runs alongside the firmware to guarantee log uploads even if the punch loop never sees Wi-Fi. It checks for any `.log` under `Documents/rainclock/log`, spawns Wi-Fi with `connect_to_hotspot()`, and every 12 hours zips *all* logs (errors, ops, punches) into `logs-upload/rainmaker-archiver-logs-<date>.zip` before calling `/api/logs-archive`. After a successful upload it plays `music/transmit_success.mp3`, deletes the archive plus originals, and powers Wi-Fi back down to conserve battery.
- Both uploaders rely on the same `base_url` pulled from `config/app.txt` and never attach auth headers; the only metadata Laravel receives is the log filename and the `PUNCH|<clock>|<keyfob>|<timestamp>` lines embedded inside. There is no batch identifier or checksum, so tracing a corrupted ZIP back to a device currently depends on the `jobclock_id` inside each line and whatever SplFileInfo path Laravel may persist.

#### RainClock Log Ingestion & Payroll Check-In

- `/api/rm-check` ultimately executes `TimeCardController::checkin()` → `TimeCardRepository::checkin()`, which looks up the `job_clock` by either numeric ID or display number, resolves the employee via `Keyfob::where('keyfob_id', ...)`, and applies cost-code automation: code 6 toggles `job_clocks.is_maintenance`, code 7 toggles `write_mode`, code 5 converts the latest unmatched punch into a clock-out, and all other codes create “in” punches while collapsing duplicates under five minutes. Every insert eventually calls `savetimeCardPayFromTimeCard()` so payroll totals stay in sync with RainClock punches.
- `/api/logs-archive` is implemented in `JobClockController::saveArchive()`. It expects a ZIP named like `rainmaker-logs-YYYY-MM-DD.zip`, unpacks every `log/punch_log-*.log`, and for each `PUNCH|<clock>|<keyfob>|<timestamp>` line it delegates to `JobClockLogRepository::createPunchLog()` (to persist analytics rows) and then replays the punch through `TimeCardRepository::checkin()` so offline punches still produce timecards.
- `JobClockLogRepository::createPunchLog()` converts each timestamp into `punch_date`/`punch_time`, finds the `JobClock` either by numeric ID or `number`, resolves the `keyfob_id` → employee, and dedupes on that four-part key before inserting; `log_file_name` stores the originating SplFileInfo path so ops can trace a punch back to the archive. `JobClockLogRepository::getPunchLogsByJobClockId()` then groups the stored rows by date ➜ clock ➜ punch type, decorates them with employee names and cost-code labels, and emits the JSON the Angular log grid expects.
- The Angular rain-clock log drawer (`extracted/angular/src/app/pages/rain-clock/logs/rain-clock-log/rain-clock-log.component.ts`) posts to `/get-job-clock-logs-by-id?dT=true` with optional `dateRangeFilterParam`, `selectedPunchTypeParam`, and `selectedRainClockIdFilterParam`. Each row renders action buttons that open a modal with the nested punch details `JobClockLogRepository` already formats.
- Device-admin helpers also live in `JobClockController`: `/api/toggle-job-clock-write-mode` flips `job_clocks.write_mode`, `/api/check-rain-clock-id` registers kiosks without pre-assigned IDs, `/api/check-rescue-mode` exposes the `is_rescue` flag so firmware knows when to jump into maintenance, and `/api/logs-archive`/`/api/check-wifi` remain unauthenticated endpoints that any network client could hit today.

#### RainClock Assignment & History Console

```mermaid
sequenceDiagram
  participant UI as Angular RainClock Grid
  participant Svc as JobClocksService (Angular)
  participant API as JobClockController (Laravel)
  participant Repo as JobClockRepository
  participant DB as job_clocks/job_items/job_clock_histories/future_clock_assignments

  UI->>API: POST /job-clock-grid?dT=true&active=1
  API->>Repo: index(request)
  Repo->>DB: job_clocks joins client_locations & services
  Repo-->>UI: DataTables rows with location/service HTML

  UI->>Svc: assign payload {id, job_id, job_item_id[]}
  Svc->>API: POST /update-assign-location (assumed route)
  API->>Repo: updateMultiple
  Repo->>DB: JobClock + JobItem updates, JobClockHistory type 1/2 rows

  UI->>Svc: service payload {id, job_item_id[]}
  Svc->>API: POST /add-multiple-service
  API->>Repo: updateMultipleService
  Repo->>DB: JobClockHistory type 3 rows

  Scheduler->>API: POST /update-clock-from-cron
  API->>Repo: updateClockFromCron
  Repo->>DB: FutureClockAssignment.status flip, JobClockHistory type 2 rows
```

- The RainClock grid (`extracted/angular/src/app/pages/rain-clock/rain-clock/rain-clock.component.ts`) configures a server-side DataTable pointed at `/job-clock-grid?dT=true&active=1`, injects HTML action buttons per row, and debounces click handling through an RxJS `Subject` so assign/reassign/service/history drawers do not double-fire.
- Modal components (`location-assign`, `rain-clock-add-svc`, `rain-clock-re-assign-location`, etc.) all pipe their payloads through `JobClocksService` (`extracted/angular/src/app/services/job-clocks.service.ts`), which wraps endpoints such as `/update-assign-location`, `/add-multiple-service`, `/un-assign-job-clock`, `/job-clock-toggle-active`, `/get-details-of-clock-history`, and `/get-job-clock-history-by-job-clock`.
- `JobClockRepository::index()` (DataTables backend) enriches each RainClock row with `job_display_id`, a formatted `location_str` (via `ClientLocation` hierarchy), and HTML badges listing every linked `JobItem`/`Service`. Because Laravel returns markup via `rawColumns(['all_services'])`, Angular simply injects the response instead of rebuilding the DOM itself.
- Assign/reassign flows hit `JobClockController::updateMultiple()` → `JobClockRepository::updateMultiple()`. The repository enforces JWT auth (unless `from_cron=1`), unassigns the RainClock, attaches the new `job_item_id` array, and logs a `job_clock_histories` row with type codes: 1 = first assignment, 2 = reassign, 4 = explicit unassign. Flags like `is_past` trigger `TimeCardRepository::getTimeCardForReassignJobClock()` plus `TimeAccuredChangeHistories`, while `is_future` builds `FutureClockAssignment` rows that `updateClockFromCron()` later executes.
- Service adjustments call `JobClockRepository::updateMultipleService()`, which iterates the submitted `job_item_id` list, reuses `addService()` to link each `JobItem`, and logs a type 3 history entry capturing the new service IDs without touching the `job_id` relationship.
- Unassigns route to `JobClockRepository::UnassignJobClock()`: it clears `job_id`, `job_item_id`, `client_location_id`, detaches every `JobItem`, and closes the prior assignment window by stamping `end_date=now` on the latest history row before inserting a type 4 entry.
- History drawers rely on `JobClockController::getDetailsOfPrevHistory()` (types 1/3 return the latest job/location span via `ClientLocationRepository::getFullAddress`, type 2 pivots to `TimeCardRepository::getTimeCardForReassignJobClock()` so supervisors can review punches before a backdated reassignment). This workflow assumes route names such as `/get-details-of-clock-history`, but we still need `routes/api.php` to verify verbs + middleware.

#### RainClock History & Future Scheduling

```mermaid
flowchart LR
  ops[Angular operator] --> history[RainClockHistoryComponent]
  history -->|GET /get-job-clock-history-by-job-clock| svc1[JobClocksService]
  svc1 --> repo1[JobClockController::getDetailsOfPrevHistory]
  ops --> reassign[RainClockReAssignLocationComponent]
  reassign -->|POST /get-details-of-clock-history| svc2[JobClocksService]
  svc2 --> repo2[JobClockRepository::getDetailsOfPrevHistory]
  reassign -->|POST /update-assign-location| repo3[JobClockRepository::updateMultiple]
  repo3 --> future[FutureClockAssignment]
  repo3 --> past[TimeAccuredChangeHistories + TimeCardLabourAccured]
  future --> cron[JobClockRepository::updateClockFromCron]
```

- `rain-clock-history/rain-clock-history.component.ts` loads `GET /get-job-clock-history-by-job-clock?job_clock_id=` (via `JobClocksService.getJobClockHistoryById`) and renders the server-sorted timeline with `moment`. The payload is expected to include both the `jobClock` record and an array of history entries, but no PHP controller in this drop exposes that endpoint—another reminder that we need `routes/api.php` (and the handler) to validate data shape.
- `rain-clock-re-assign-location/rain-clock-re-assign-location.component.ts` drives every reassignment scenario from the Angular side. Its `timeType` switch maps to three branches:

| `timeType` | UI label | Flags sent to Laravel | Backend effect (per `JobClockRepository::updateMultiple`) |
| --- | --- | --- | --- |
| `1` | "Assign Now" | `is_past=0`, `is_future=0` | Immediately unassigns current job, links selected `job_item_id[]`, inserts history type 1 or 2 |
| `2` | "Backdate" | `is_past=1`, includes `timeCardIds` + optional `end_date` | Rewrites historic `time_cards` and `time_card_labour_accured`, records entries in `TimeAccuredChangeHistories`, then logs type 2 history rows capturing `multiple_old_job_id` |
| `3` | "Schedule" | `is_future=1`, `start_date` UTC | Persists a `FutureClockAssignment` row so `JobClockRepository::updateClockFromCron()` can reassign the clock later without user intervention |

- Before posting a reassignment, Angular calls `/get-details-of-clock-history` (again via `JobClocksService`) so supervisors can preview `jobClockHistoryDetails`, affected timecards, and the current location string. That endpoint is also missing from this PHP drop; the closest match is `JobClockController::getDetailsOfPrevHistory()`, which returns the address window (type 1/3) or a `TimeCardRepository` report (type 2). Confirm whether `/get-details-of-clock-history` is just a route alias or a wrapper that enriches the payload with timecard counts.
- When `is_past=1`, `JobClockRepository::updateMultiple()` (lines ~860–1040) loops through the provided `timeCardIds`, rewires each `TimeCard`/`TimeCardLabourAccured` pair to the new job, writes a `TimeAccuredChangeHistories` audit record, and only then inserts the history row. This ensures payroll totals shift with the reassignment, but it assumes Angular sent every impacted `time_card_id` in advance.
- When `is_future=1`, the repository creates a `FutureClockAssignment` row instead of touching `job_clocks` immediately. `updateClockFromCron()` later polls for `status=0` rows with `date_assignment <= now`, calls `updateMultiple()` with `from_cron=1`, and marks each future assignment complete. The cron or systemd unit that hits `/update-clock-from-cron` is not in this repo, so we still cannot document when (or how often) scheduled swaps actually execute.
- The `rain-clock-inactive` view (`rain-clock-inactive/rain-clock-inactive.component.ts`) reuses the same DataTable but calls `/job-clock-grid?dT=true&active=0` and exposes only a single "Activate" button hooked to `POST /job-clock-toggle-active`. That toggle maps to `JobClockController::toggleActive()` and simply flips `job_clocks.is_active`; there is no confirmation dialog or additional audit trail server-side beyond the change in the row.

Until we receive `routes/api.php`, we assume these controller actions ride the default `Route::middleware(['api'])` stack. Confirm in the next drop whether RainClock endpoints bypass JWT so we can document the exact security posture (right now firmware calls them without tokens).

#### RainClock Admin Grid Orchestration

- `extracted/angular/src/app/pages/rain-clock/rain-clock/rain-clock.component.ts` wires the primary RainClock dashboard into Metronic’s drawer/modals. It bootstraps DataTables against `/job-clock-grid?dT=true&active=1`, stores the `DataTableDirective` so it can reload after every mutation, and pushes clicks through an RxJS `Subject` so double-clicks on action icons do not trigger duplicate API calls.
- Every action button is rendered inside the DataTable row with `data-id` + `action` attributes; a global `Renderer2` listener dispatches those clicks through `buttonClickedDebounced → onAction`, which decides which modal/drawer to open or whether to call delete/activate endpoints directly.
- `unAssignJobClock()` posts `{job_clock_id}` to `/un-assign-job-clock` and forces both a grid reload and a `location.reload()` as a belt-and-suspenders refresh—an indicator that the UI occasionally saw stale DataTables state in earlier builds.
- `toggleActiveStatus()` wraps `/job-clock-toggle-active` and immediately calls `refreshGrid()` so inactive devices disappear from the main grid and reappear under the inactive tab (`rain-clock-inactive.component.ts`).

| `data-action` attribute | Drawer / modal invoked | Angular service call | Laravel entry point |
| --- | --- | --- | --- |
| `assign-job-clock-to-job` | `openAssignlocationModal()` | `JobClocksService.updateAssignLocation()` | `JobClockController::updateMultiple()` |
| `re-assign-job-clock-to-job` | `openReAssignlocationModalStyle()` | same as above with backdate/future flags | `JobClockRepository::updateMultiple()` |
| `addService` | `openRainClockAddSvcModal()` | `JobClocksService.addMultipleService()` | `JobClockController::updateMultipleService()` |
| `showHistory` | `openRainClockHistoryModal()` | `JobClocksService.getJobClockHistoryById()` | `JobClockHistoryRepository::show()` (indirect) |
| `unAssignRainClock` | `openUnAssignRainClockModal()` + confirm | `JobClocksService.unAssignJobClock()` | `JobClockRepository::UnassignJobClock()` |
| `job_clock_edit` / delete | Tutopia modal or native confirm | `JobClocksService.update()` / `.delete()` | RESTful `/job-clock/{id}` |

```mermaid
sequenceDiagram
  participant User
  participant DOM as DataTable buttons
  participant Subject as buttonClicked (RxJS)
  participant Comp as RainClockComponent
  participant Svc as JobClocksService
  participant API as JobClockController

  User->>DOM: click button (data-id, action)
  DOM->>Subject: emit {id, action}
  Subject->>Comp: debounce(500ms) → onAction
  alt modal action
    Comp-->>Comp: open*Modal + changeDetector.detectChanges()
  else API call
    Comp->>Svc: e.g., unAssignJobClock()
    Svc->>API: POST /un-assign-job-clock
    API-->>Svc: {success}
    Svc-->>Comp: response handled (toast, refreshGrid)
  end
```

#### JobClockController Endpoint Surface

- `extracted/laravel/app/Http/Controllers/JobClockController.php` centralizes every RainClock REST hook. Beyond CRUD and assignment helpers it also exposes firmware-facing endpoints such as `/api/check-rain-clock-id`, `/api/toggle-job-clock-write-mode`, `/api/check-rescue-mode`, and `/api/logs-archive`.
- `saveArchive()` validates the uploaded ZIP, unpacks it under `storage/app/rainmaker_logs/{timestamp}`, walks every `.log` file, and for each `PUNCH|jobClock|keyfob|timestamp` line it (1) calls `JobClockLogRepository::createPunchLog()` to persist analytics rows, then (2) synthesizes a `Request` and invokes `TimeCardRepository::checkin()` so offline punches still create payroll entries. The method deletes the uploaded ZIP immediately, so the extracted logs directory becomes the only forensic trail.
- `checkRainClock()` doubles as an auto-registration endpoint. If the firmware posts a numeric `rain_clock_id` the controller simply verifies it exists; otherwise it searches by `number`, and if no match is found it creates a new JobClock, sets the human-facing `number` to `"Unnamed {id}"`, and returns the assigned ID. This is why the Angular grid frequently shows `Unnamed` devices right after procurement.
- `toggleJobClockWriteMode()` expects `number=<job_clock_id>` even though the firmware passes what it calls a “number.” The method always queries `JobClock::where('id', $jobclockNumber)`, so the payload actually has to be the database ID; clarify this with ops before changing it.
- `checkRescueMode()` simply echoes the `is_rescue` boolean so `rm1.py` knows when to keep Wi-Fi, USB, and CPU boost enabled. No auth or throttling is present in this drop, which matches the firmware’s unauthenticated GET.
- `getAllRecord`, `getAllRecordByJob`, and `getAllRecordsForList` power various Angular typeaheads (`JobClocksService.getAllJobClocksForList()` and `getAllJobClocksByJob()`) so schedulers can look up idle devices by `number`.

| Endpoint (inferred path) | Controller method | Caller | Notes |
| --- | --- | --- | --- |
| `POST /job-clock-grid?dT=true` | `index()` | RainClock grid DataTable | Returns HTML-enriched rows via `JobClockRepository::index()` |
| `POST /update-assign-location` | `updateMultiple()` | `location-assign`/`re-assign` drawers | Handles live/backdated/future flags, writes `JobClockHistory` rows |
| `POST /add-multiple-service` | `updateMultipleService()` | Add Services drawer | Delegates to missing `addService()` helper per job item |
| `POST /un-assign-job-clock` | `UnassignJobClock()` | Unassign modal | Clears job/job_items, inserts history type 4 |
| `POST /job-clock-toggle-active` | `toggleActive()` | Active/inactive grids | Flips `is_active` without history |
| `POST /api/logs-archive` | `saveArchive()` | `rm1.py` & `archiver.py` | Processes uploaded ZIPs, replays punches through `TimeCardRepository::checkin()` |
| `POST /api/check-rain-clock-id` | `checkRainClock()` | RainClock firmware registration | Auto-creates devices and labels them `Unnamed` if needed |
| `GET /api/toggle-job-clock-write-mode` | `toggleJobClockWriteMode()` | `rm1.py` write-mode toggles | Accepts `mode` override or flips boolean each call |
| `GET /api/check-rescue-mode` | `checkRescueMode()` | `rm1.py` maintenance badge loop | Returns `{is_rescue, jobclock_id}` |
| `GET /get-job-clock-history-by-job-clock` | `getDetailsOfPrevHistory()` (indirect) | Angular history drawer | Actual route alias still unknown without `routes/api.php` |

```mermaid
sequenceDiagram
  participant Pi as RainClock firmware
  participant API as JobClockController::saveArchive
  participant Zip as Uploaded ZIP
  participant Repo as JobClockLogRepository
  participant Payroll as TimeCardRepository

  Pi->>API: POST /api/logs-archive (ZIP)
  API->>Zip: store+extract
  loop each log line
    API->>Repo: createPunchLog(timestamp, jobClockId, keyfobId)
    API->>Payroll: checkin(jobClockId, keyfobId, timestamp)
  end
  API-->>Pi: 200 File processed
```

Because these endpoints cater to both Angular and hardware clients, confirming their middleware (JWT vs. public) remains a priority once we receive the missing route files.

#### RainClock Log Console & Telemetry Filters

- `logs/rain-clock-log/rain-clock-log.component.ts` configures a standalone DataTable pointed at `/get-job-clock-logs-by-id?dT=true`, wires local filter controls (log-type dropdown, NgSelect RainClock picker, `datetime-local` range inputs), and opens a Metronic modal that replays punch rows with `moment.utc(...).local()` so supervisors see timestamps in their own timezone. The modal templates for Error/Update/Operation are still populated with static placeholder copy, so the UI cannot render real backend content for those punch types yet.
- Angular merges the filters into the DataTables POST body as nested blobs: `dateRangeFilterParam` carries ISO strings, `selectedPunchTypeParam` wraps `{punch_type}`, and `selectedRainClockIdFilterParam` mistakenly sends `{jab_clock_id}` (typo). `JobClockLogRepository::getPunchLogsByJobClockId()` currently expects that same typo, so aligning on `job_clock_id` will require a coordinated change across both the SPA and repository.
- `JobClockLogRepository::getPunchLogsByJobClockId()` builds a `JobClockLog::with('jobClock')` query, applies optional filters, then groups the collection by `punch_date → job_clock_id → punch_type`. Each entry is decorated with employee + keyfob labels, cost-code names via `KeyfobRepository::getCostCode()`, formatted punch strings, and UTC timestamps so Angular can render them in local time or show raw data when exporting.
- `createPunchLog()` only sets `punch_type = 1` when `/api/logs-archive` replays RainClock punches, so Error/Update/Operation filters (types 2–4) never return data. If those categories are meant to represent firmware or scheduler events, we need a backend source of truth and persistence path for alternate punch types.
- `JobClockLogController` exposes CRUD + `getPunchLogsByJobClockId()`, but the missing `routes/api.php` still leaves `/job-clock-log` and `/get-job-clock-logs-by-id` undocumented. We cannot state whether these endpoints require JWT, an allowlisted VLAN, or are public until we see the route bindings.

#### RainClock Location Assignment Drawer

- `location-assign/location-assign.component.ts` drives the “Assign to Job” drawer. It builds a reactive form with `{number, job_id, job_item_id[]}` and backs the location picker with an RxJS-powered NgSelect typeahead (`jobsInput$` → `JobsService.getAllFormattedJobForTerms`). The drawer forces a two-step confirmation: users choose a location/services, click **Save**, then confirm the reassignment in a secondary panel before the POST fires.
- Submissions call `JobClocksService.updateAssignLocation()` → `POST /update-assign-location`, which ultimately runs through `JobClockController::updateMultiple()` → `JobClockRepository::updateMultiple()`. The repository handles three branching paths from the Angular payload: live reassignments (default), backdated corrections (`is_past=1` + `timeCardIds`), and future scheduling (`is_future=1` + `start_date`).
- For backdated moves `updateMultiple()` rewrites `time_cards` and `time_card_labour_accured`, inserts `TimeAccuredChangeHistories` rows, and logs `JobClockHistory` entries with `type=2` and `multiple_old_job_id` set to every prior job struck by the edit. Future assignments spin up `FutureClockAssignment` rows so `/update-clock-from-cron` can complete the move later.
- Before submitting, Angular can preview existing context by calling `/get-details-of-clock-history?job_clock_id=…&type=1|2|3`. `JobClockRepository::getDetailsOfPrevHistory()` returns either the latest address window (types 1 & 3) or a punch/timecard list (type 2) by delegating to `TimeCardRepository::getTimeCardForReassignJobClock()`.

```mermaid
sequenceDiagram
  participant Drawer as LocationAssignComponent (Angular)
  participant svc as JobClocksService
  participant Api as JobClockController
  participant Repo as JobClockRepository
  participant Hist as JobClockHistory
  participant Time as TimeCard/Accrued

  Drawer->>svc: onInsert(form)
  svc->>Api: POST /update-assign-location {id, job_item_id[], flags}
  Api->>Repo: updateMultiple(request)
  alt is_past
    Repo->>Time: Shift TimeCard + LabourAccured
    Repo->>Hist: type=2 history (multiple_old_job_id)
  else is_future
    Repo->>Hist: queue FutureClockAssignment
  else live
    Repo->>Repo: UnassignJobClock → assignReassignJobClock*
    Repo->>Hist: type=1 (first) or type=2 (reassign)
  end
```

*`assignReassignJobClock()` is invoked repeatedly inside the repository but is absent from this drop, so we cannot confirm how job_items are attached or how validation is enforced.

#### RainClock Service Bundles & History Types

- The add-services modal (`add-services/add-services.component.ts`) loads its context by calling `JobClocksService.getValue(id)` which returns `selectedServices` vs. `notSelectedServices`, rendering both the existing tags and the unassigned service list inside the drawer. Submission hits `JobClocksService.addMultipleService()` → `POST /add-multiple-service` → `JobClockController::updateMultipleService()`.
- `JobClockRepository::updateMultipleService()` loops through every selected `job_item_id`, delegates to `addService()` (also missing from this drop) to bind the job item to the RainClock, and writes a `JobClockHistory` row with `type=3`, `new_services` set to the CSV list, and `created_by` tied to the authenticated JWT user. Start/end date fields are optional, but the repository defaults `start_date` to `now()` whenever Angular leaves it empty.
- `JobClockHistoryRepository::show()` is the canonical formatter for timeline entries: it expands job display IDs, resolves `old/new` client locations via `ClientLocationRepository::getFullAddress()`, stitches `service_array` labels by dereferencing `job_items` and `services`, and returns formatted timestamps for both UTC and user-facing strings. Angular’s history drawer consumes this payload directly.
- `JobClockHistory` type codes surfaced so far:

| Type | Trigger | Fields populated |
| --- | --- | --- |
| 1 | Initial assignment (`status` from 0 → 1) | `services` (current service IDs), `client_location_id`, `start_date` defaults to now |
| 2 | Reassignment/backdate | `multiple_old_job_id`, `services`, `start_date` and optional `end_date`, may cascade `TimeAccuredChangeHistories` |
| 3 | Added services | `new_services` CSV, `service_array` derived per `JobClockHistoryRepository::show()` |
| 4 | Explicit unassign (from `UnassignJobClock`) | Not in this drop’s Angular UI, but repository comments confirm it stamps close-out rows when a RainClock is removed |

These history rows are what feed `/get-job-clock-history-by-job-clock`, so any future reporting/analytics should reuse this repository instead of joining `job_clock_histories` manually.

#### Reactivating Inactive Clocks

- `rain-clock-inactive/rain-clock-inactive.component.ts` runs a second DataTable against `/job-clock-grid?dT=true&active=0`. The grid hides most columns, focusing on the RainClock number plus a single **Activate** button per row.
- Clicking **Activate** triggers `JobClocksService.toggleActive()` → `POST /job-clock-toggle-active`. `JobClockRepository::toggleActive()` simply flips the `job_clocks.is_active` flag and returns a success banner; there is no audit log or `JobClockHistory` entry for reactivation today.
- Because the inactive view can also delete RainClocks (`DELETE /job-clock/{id}`) or open the same assignment drawers as the main grid, documenting who can reach this screen (role guard, route, middleware) is important once `routes/api.php` arrives.

#### Keyfob Provisioning & Maintenance

- `KeyfobRepository::store()` auto-generates IDs in the format `1-<cost_code>-<timestamp>` every time the Angular `KeyfobService` posts to `/keyfob`. It echoes back the writer job clock number (via `writerJobClock` relation) plus a human label for each cost code, so the SPA can immediately show whether the badge will punch IN/DRIVE/ROOF/SHOP, toggle maintenance, or toggle write mode.
- RainClock write batches pull from `/api/get-un-written-keyfob-by-job-clock`, which simply returns every `keyfobs` row where `writer_job_clock_id` matches the device and `is_written=0`. Once firmware flashes a badge, it calls `/api/change-is-written` so the same record will be excluded from the next poll.
- Support staff can audit badge inventory by employee through `/keyfob-by-employee`, which decorates each record with a short `cost_code_text` (`IN`, `DRIVE`, `ROOF`, `SHOP`, `OUT`, `MNT`, `WRITE`). There is also a maintenance endpoint (`KeyfobController::getMaintenanceWriteMode`) that streams CSV lists of all maintenance/write tokens issued after a given timestamp, making it easy for firmware (or ops scripts) to refresh the `write_keyfobs`/`maintenance_keyfobs` values inside `rainclock/config/app.txt` without redeploying Python code.
- `KeyfobController::getMaintenanceWriteMode` immediately resets `$timeStamp` to `null`, so even when the firmware sends `?timestamp=<last_update>` it still receives the entire catalog of maintenance/write IDs. This aligns with `check_for_updates.py`, which overwrites the whole `write_keyfobs`/`maintenance_keyfobs` CSV in `config/app.txt` on every run because no incremental feed is available.
- `rm1.py` loads those CSVs at boot: recognized “write” badges toggle `/api/toggle-job-clock-write-mode?number=<jobclock_id>&mode=1` for five minutes so blank tags can be flashed, while “maintenance” badges flip the kiosk between maintenance (USB/Wi-Fi/LightDM on, CPU @1.4 GHz) and low power (peripherals off, CPU @600 MHz). Provisioning a blank tag calls `/api/get-un-written-keyfob-by-job-clock` to fetch the next `keyfob_id`, writes it via PN532, plays the success tone, and POSTs `/api/change-is-written` so the ID will not be handed out twice.
- None of these endpoints enforce auth in this drop. `rm1.py` and `check_for_updates.py` fire unauthenticated GET/POST requests from the shop VLAN, which means anyone on the network could scrape maintenance/write badge IDs or mark arbitrary keyfobs as written until `routes/api.php` proves otherwise.
- Because these endpoints currently accept unauthenticated GET/POST requests (matching the RainClock firmware behavior), anyone with network access could mark badges as written or download maintenance tokens. Once `routes/api.php` lands, verify whether Sanctum/JWT middleware is supposed to wrap them or if an IP allowlist protects the hardware VLAN instead.

### Routing Gaps & Next Questions

- Because `routes/api.php` and `routes/web.php` were omitted from this drop, we cannot confirm whether new controllers (OpenPhone, Gmail webhook, RainClock endpoints) are exposed to Angular or only callable via console/cron.
- Request that the upstream team include both route files in the next tarball and document which middleware stack protects each integration (JWT-only, signed webhook, or public) so we can harden the auth story before Jarvis attaches.
- Once routes land, prioritize tracing where the deposit queue, payroll/timecard, and RainClock Wi-Fi endpoints attach—especially any unauthenticated URLs RainClock hardware depends on.

## Gaps

- `extracted/laravel/app/Console/Kernel.php` still lacks `schedule()` registrations, so we cannot confirm how artisan commands (Gmail, OpenPhone, RainClock, deposit queues) run in production; capture the server-level cron/systemd wiring in the next drop.
- RainClock OTA upkeep happens entirely on the Pis via `check_for_updates.py`, yet we have no cron/systemd snippet or monitoring notes that prove it actually runs. Document the job cadence, retry/reporting strategy, and how the supporting `sudoersetup` file (which grants password-less `systemctl`, `wpa_cli`, `uhubctl`) is provisioned so we understand how devices recover if the file is lost or corrupted.
- Angular’s RainClock assignment modals call `/update-assign-location`, `/add-multiple-service`, `/un-assign-job-clock`, `/job-clock-toggle-active`, `/get-details-of-clock-history`, and `/job-clock-grid`, but the drop still lacks the route definitions or policies that govern those endpoints. Without `routes/api.php` we cannot confirm middleware, verb, or role enforcement—even though the UI assumes JWT auth—so documenting the security posture or writing tests remains blocked.
- `JobClockController::toggleJobClockWriteMode` expects a numeric `id` even though the firmware parameter is named `number`. We need clarity on whether RainClock devices are supposed to send the database ID or the human-friendly `number` before we can document/write tests for this endpoint.
- History drawers also rely on `/get-job-clock-history-by-job-clock` and `/get-details-of-clock-history`, yet no controller or route in this tarball exposes those URLs. Until we can inspect the missing endpoints we cannot describe the payload contract, auditing fields, or whether `JobClockHistory` lookups are paginated.
- `routes/api.php` and `routes/web.php` are absent even though `RouteServiceProvider.php` references them; without those files we cannot verify middleware stacks, public endpoints, or any new controllers exposed to Angular or RainClock devices.
- RainClock endpoints are implemented (`TimeCardController::checkin`, `JobClockController::toggleJobClockWriteMode/checkRainClock/checkRescueMode/saveArchive`, `KeyfobController::changeIsWritten/getUnWrittenKeyfobByJobClock`, `WifiCredentialsController::checkWiFi`), but with `routes/api.php` missing we still cannot confirm whether they are intentionally unauthenticated. Firmware currently calls them without JWT, so we need the route definitions and any IP-allowlist details to describe the security posture accurately.
- `/api/logs-archive` ingests arbitrary ZIP files, walks every embedded `.log`, and replays each punch through payroll with no authentication or device metadata in the drop we have. Until we see the actual route definition—and whether uploads must include a signed RainClock identifier—we cannot tell if the endpoint is VLAN-restricted or if someone could spoof punches by uploading a crafted zip that mimics `PUNCH|jobclock|keyfob|timestamp` lines.
- `config/services.php` omits the `pubsub_audience` and `pubsub_service_account` keys expected by `app/Http/Middleware/VerifyPubSubOidc.php`, leaving the current config incomplete.
- `GmailWebhookController::handle()` validates Pub/Sub headers and logs the payload but never persists Gmail messages, history IDs, or ack IDs anywhere, so webhook deliveries disappear unless another unpublished job processes them.
- `RefreshGmailWatchers` calls `GmailServiceRepository::refreshWatchers()` even though no such method exists in this drop; we cannot describe how stale watchers are pruned or re-armed until the missing repository logic is provided.
- `gmail_watchers` table exists (migration `2025_09_24_060526_create_gmail_watchers_table.php`) but the codebase never reads or writes it, leaving us without an authoritative record of which user has an active watcher and when it last refreshed.
- `users.mail_imported` uses `0/2/1` states when importing historical Gmail but has no retry/reset flow—if `gmail:import-old-mails` crashes, the affected user stays at `2` forever and will never be imported again without manual SQL tweaks.
- Two webhook controllers (`GmailWebhookController`, `GmailController@gmailPush`) expose overlapping endpoints; only the latter persists records, yet we do not know which URL Google Pub/Sub currently targets or which middleware (if any) wraps it.
- Deployment artifacts such as the real `.env`, cron tabs, or systemd service definitions are missing, preventing us from validating queue drivers, third-party secrets, or RainClock firmware update hooks end-to-end.
- `karma.conf.js` still launches full Chrome (not ChromeHeadless) and assumes TinyMCE assets exist on disk. Confirm which CI image the upstream team uses or whether we should add a headless launcher before wiring automated spec runs.
- `phpunit.xml` leaves the sqlite connection commented out, so tests will currently hit whatever DB credentials live in `.env`. We need to know which database container/seed strategy the team uses before we can run or extend server-side tests.
- Crew transfer logging is only partially built: `app/Models/CrewEmployeeChangeLog.php` exists, but no controller/repository actually saves rows, leaving us without the promised history of who moved between crews. Decide whether this belongs in the scheduler (artisan command) or directly inside `CrewRepository::update()` and document the expected cadence.
- `CalendarMasterRepository` is not referenced anywhere else, so we cannot tell whether the `cal_id` registry is populated in production or if another system owns calendar provisioning. Until we see routes/Angular components hitting this repository, treat calendar sync as an open question.
- `TimeCardService` references `/rm-check-web`, `/match-punch`, `/store-temporary-punch`, and `/store-temporary-out-punch`, but no PHP route/controller in this drop exposes those URLs. We need the missing `routes/api.php` (or confirmation that they live in a separate package) to document who can hit the web punch/match APIs and whether they bypass JWT the way RainClock firmware does.
- `/get-un-matched-time-cards` now resolves to `TimeCardController::getUnMatchedTimeCard`, but the repository fetches *every* unmatched record and formats it before DataTables paginates. If the backlog grows, this could turn into a memory or latency issue; upstream teams should confirm expected volumes and consider DB-level pagination.
- `PayrollRepository::generateDaywiseByEmployee($empId,$stDate,$endDate)` ignores the provided dates and always returns February 2025 data. Until that hard-coded range is fixed, any report or API depending on it will silently misrepresent earlier/later pay periods.
- `TimeCardChangeHistoryController` and `TimeCardLabourAccuredController` remain empty scaffolds with no routes. Without implementations we cannot expose change/audit data to Angular, so confirm whether these endpoints are still planned or can be removed.
- RainClock firmware never refreshes the `write_keyfobs`/`maintenance_keyfobs` CSVs in `config/app.txt`, forcing manual config pushes for every badge rotation even though Laravel exposes `KeyfobController::getMaintenanceWriteMode`. Clarify the intended refresh mechanism so devices stay in sync without imaging.
- `KeyfobController::getMaintenanceWriteMode` ignores the provided `timestamp` parameter (it is nulled before the query), so firmware can’t request deltas even though `/api/mw-keyfobs?timestamp=...` is wired into `check_for_updates.py`. Fixing that bug—and exposing the actual route—will keep maintenance/write lists small and auditable.
- `wifi2.py` fetches Wi-Fi SSIDs/passwords from `https://smeapp.hiero.dev/api/check-wifi` without authentication. Unless an upstream firewall restricts access, any network client could harvest credentials. Document the expected network controls or introduce an auth token for that endpoint.
- `/api/mw-keyfobs` is consumed by `check_for_updates.py`, but no controller or route exists in this drop. We need to know which middleware protects that endpoint and how timestamps are validated before devices overwrite the config.
- OTA updates pull from `git@codebasehq.com:ascentspark/storm-master/smejobclock.git` directly on each RainClock. Clarify how SSH keys are provisioned/rotated on field hardware and whether compromised devices could exfiltrate repo credentials.
- `WifiCredentialsController::checkWiFi` returns every credential—active or not—and includes plaintext passwords plus metadata for hidden SSIDs. Without auth or filtering, a disabled network in the UI still propagates to every RainClock until the record is deleted.
- `WifiRepository::assignCredentialsToRainClock` only ever links a credential to one job clock and silently reassigns it. There’s no API to detach or track historical assignments, so schedulers cannot audit which device last owned an SSID.
- `TimeCardMatchRepository` exists but no controller files expose its endpoints. Angular still calls `/match-punch`, `/get-formatted-time-card-for-match`, and `/get-last-punch`, so we need the missing routes to confirm middleware and payload validation.
- Scratchpad comments for unmatched punches now live in `master_comments`, yet `/get-temp-time-card-msgs` (and the Needs Match modal) still query the obsolete `temp_time_card_messages` table. Until the endpoint is updated or the modal switches tables, supervisors cannot see the comments employees are forced to enter during manual punches.
- RainClock log routes remain opaque without `routes/api.php`, so we cannot confirm how `/get-job-clock-logs-by-id` or `/job-clock-log` CRUD endpoints are exposed or protected even though Angular relies on them daily.
- `JobClockLogRepository::getPunchLogsByJobClockId()` still depends on the misspelled `jab_clock_id` filter emitted by Angular; fixing the payload key in either layer will break filtering until both sides are updated.
- There is no backend path writing `punch_type` 2–4 records, leaving the Angular Error/Update/Operation filters permanently empty despite their prominence in the UI.
- `JobClockRepository::updateMultiple()` and `updateMultipleService()` both call helpers such as `assignReassignJobClock()` and `addService()`, yet those methods are missing from this tarball. Until we see their definitions we cannot describe validation rules, side effects, or how job items are linked.
- `extracted/rainclock/requirements.txt` ships duplicate lines (`board` and `playsound` both declared twice, once with `~=` and once with exact pins). Pip tolerates the redundancy but clutters OTA logs; confirm whether upstream can consolidate the file before we document/automate Python upgrades.
- `OpenPhoneController::getAllCallsByPhoneId` still overwrites the dynamically fetched participant list with the hard-coded array `['+19897800644']`, so every manual call-test endpoint ignores the real customer it was asked to debug.
- `open_phone_numbers.processed` plus `settings.last_op_cursor` form a global queue with no concurrency guard or retry plan. If the artisan command crashes mid-run the phone number stays at state 2 (processing) forever and the cursor never rolls back, leaving the line unmonitored.

## Agent Notes

- Next sweep: inventory queued jobs/events, confirm how RainClock Python scripts in `extracted/rainclock/` call into Laravel, and map which repositories the Angular SPA invokes most frequently.
- Mirror any net-new findings that affect developer handoffs into `alignment.md` once validated.

## Developer Questions (for next sync)

- Provide the server-level cron/systemd definitions that trigger Gmail watcher refresh (`gmail:refresh-watchers`), OpenPhone imports, RainClock assignment jobs, and the dormant Google Calendar sync so we can describe the activation path.
- Where should Gmail Pub/Sub payloads land? `GmailWebhookController::handle()` currently just logs and returns `204`, so confirm which queue or repository is supposed to persist normalized Gmail messages and ack IDs.
- Share (or restore) the `GmailServiceRepository::refreshWatchers()` implementation that `RefreshGmailWatchers` expects so we can trace how stale watches are re-armed and which users/scopes are touched.
- Confirm which HTTP endpoint Google Pub/Sub actually hits (`GmailWebhookController` vs `GmailController@gmailPush`) and which middleware protects it so we can document the signed-delivery contract accurately.
- Clarify whether the `gmail_watchers` table is meant to store watcher metadata or if `users.history_id` is the authoritative field; right now the table is orphaned.
- Document how `users.mail_imported` is supposed to transition (0 → 2 → 1) and how ops should clear a stuck value of 2 when an import fails mid-run.
- Clarify which CI/docker image currently runs `ng test`: `karma.conf.js` only launches desktop Chrome, so we need to know whether they rely on a custom Chrome-enabled runner or expect us to add a headless launcher.
- Share the canonical way to run `phpunit` locally—do developers spin up MySQL with seed data, or should we flip the commented sqlite config back on for automated runs?
- Share the RainClock-side cron/systemd unit (plus log location) that invokes `check_for_updates.py` and explain how ops is alerted if the OTA pull fails.
- Document how the `sudoersetup` file and OTA SSH keys are provisioned/rotated on field hardware so we can describe the recovery plan when a unit is reimaged or compromised.
- Publish the exact routes + middleware for the RainClock assignment endpoints (`/job-clock-grid`, `/update-assign-location`, `/add-multiple-service`, `/un-assign-job-clock`, `/job-clock-toggle-active`, `/get-details-of-clock-history`, `/update-clock-from-cron`) so we can confirm auth requirements and replicate the Angular workflows in tests.
- Confirm whether `/api/toggle-job-clock-write-mode` expects a database `id` or the human-friendly RainClock `number`. The controller currently queries by `id` even though firmware sends a parameter named `number`, and we need to document whichever behavior is official before adjusting either side.
- Clarify how (and how often) `JobClockController::updateClockFromCron()` is triggered in production—there is no artisan schedule or systemd unit in this drop even though the repository relies on `FutureClockAssignment` records being processed.
- Identify the controller (and response schema) for `/get-job-clock-history-by-job-clock` plus `/get-details-of-clock-history`. Angular expects those endpoints to return both timeline rows and affected `time_card_id` lists, but no PHP files expose them in this tarball.
- Confirm whether `WifiCredentialsController::checkWiFi` is intended to stay unauthenticated or if a token/header should be enforced for RainClock hardware—if so, share the expected header format so firmware updates stay compatible.
- Share `routes/api.php` + `routes/web.php` (or at least the RainClock/Wi-Fi related route excerpts) so we can verify middleware stacks and confirm which Angular modules consume these endpoints.
- Confirm the intended authentication model for `/api/rm-check`, `/api/logs-archive`, `/api/toggle-job-clock-write-mode`, `/api/change-is-written`, `/api/get-un-written-keyfob-by-job-clock`, `/api/check-rain-clock-id`, and `/api/check-rescue-mode`. If they are meant to be public, document any IP allowlists or shared secrets; if not, we need the middleware definitions so RainClock firmware can be updated accordingly.
- Specifically for `/api/logs-archive`, clarify whether uploads are fenced by VLAN, API token, or any shared secret so we can document how spoofed ZIPs are prevented (right now neither `rm1.py` nor `archiver.py` attach headers).
- Should `/api/logs-archive` capture any metadata (RainClock ID, checksum, uploader IP) before deleting the ZIP? Right now the controller unzips to `storage/app/rainmaker_logs/<timestamp>` and removes the evidence immediately, so we have no audit trail if a batch needs to be reprocessed or investigated.
- Clarify how RainClock firmware is supposed to refresh `write_keyfobs`/`maintenance_keyfobs` in `config/app.txt`. The repo exposes `KeyfobController::getMaintenanceWriteMode`, but the scripts never call it; understanding the intended workflow will keep maintenance toggles in sync.
- Provide route excerpts (or controller notes) for `/rm-check-web`, `/match-punch`, `/store-temporary-punch`, and `/store-temporary-out-punch`. Angular’s `TimeCardService` calls each of these today, but the PHP drop contains no references, so we cannot document their middleware or confirm whether they reuse the same RainClock punch controllers.
- Confirm whether `PayrollRepository::generateDaywiseByEmployee()` is meant to honor the `$start_date/$end_date` parameters the Angular UI passes in. Right now it hardcodes `2025-01-01` through `2025-02-28`, so every export will return February data regardless of the requested range.
- Share the intended scope for `TimeCardChangeHistoryController` and `TimeCardLabourAccuredController`. If they are supposed to expose audit/accrual feeds to Angular, we need the repository contracts and route bindings; otherwise consider removing the unused controllers.
- Surface the controller + middleware for `/api/mw-keyfobs?timestamp=…`, since RainClock updates rely on that endpoint to rotate maintenance/write keyfobs. We need to know who can call it and how timestamps prevent replay attacks.
- Confirm whether `KeyfobController::getMaintenanceWriteMode` is supposed to honor the `timestamp` parameter (right now it’s overwritten to `null`). Without deltas the firmware rewrites entire maintenance/write lists every pull and we can’t audit when a badge was added.
- Document the SSH credential strategy for RainClock OTA pulls (`git@codebasehq.com:ascentspark/storm-master/smejobclock.git`). If devices share a static deploy key, provide the rotation plan and any revocation hooks in case a unit is lost.
- Confirm whether `/api/check-wifi` should filter by `is_active` and/or mask credentials before returning them to hardware. If not, share the downstream controls (firewall, VLAN) that keep the plaintext list safe.
- Is there an API to detach Wi-Fi credentials from a RainClock or mark historical assignments? `WifiRepository::assignCredentialsToRainClock` currently overwrites the existing link without audit data.
- Provide the missing controller/routes for `TimeCardMatchRepository` so we can validate the `/match-punch` endpoints Angular is already using.
- Share the roadmap for `/get-temp-time-card-msgs`: either update it to surface `master_comments` (so the Needs Match modal can display required scratchpad entries) or confirm that a replacement endpoint is coming. Right now no code writes to `temp_time_card_messages`, so the modal always returns an empty list.
- Supply the actual route bindings and middleware for `/get-job-clock-logs-by-id` plus `/job-clock-log` so we can document whether RainClock logs require JWT and mirror the DataTables contract in tests.
- Can we fix the `jab_clock_id` typo in the RainClock log filter payloads? Please confirm which layer should change first (Angular or Laravel) to avoid breaking production filtering.
- Where should Error/Update/Operation log rows originate? The UI exposes those punch types, but the current repository only persists type 1, so we need clarity on whether other telemetry sources exist.
- The repository repeatedly calls `assignReassignJobClock()` and `addService()` during RainClock moves, but those helpers are absent from the code drop. Please confirm where they live (trait, base class, or another repo) and provide their logic so we can document validations and side effects.
- Can we deduplicate the RainClock `requirements.txt` entries (duplicate `board`/`playsound` pins) or otherwise document why both constraint styles are required? Pip logs confusion during OTA pulls today.
- Should `OpenPhoneController::getAllCallsByPhoneId` keep the hard-coded participant override, or was it a debugging stub that needs removal? Right now the endpoint ignores real participants and always replays `+19897800644` even when a different customer is being triaged.
- What is the expected recovery path when `open_phone_numbers.processed` stays at 2 and `settings.last_op_cursor` never rolls back? We need the ops playbook for resetting the queue and cursor so lines resume ingesting after a failed artisan run.

## Update Log

- 2025-12-03 — Expanded the **OpenPhone Telephony Workflow** section with API surface notes, ingestion queue/table diagrams, a mermaid sequence, data artifact matrix, and new operational observations/gaps.
- 2025-12-03 — Added Gmail dual-pipeline analysis (service-account vs OAuth), documented the `mail_imported` semaphore and unused `gmail_watchers` table, mapped controller/webhook exposure, and synced new gaps + developer questions for those findings.
- 2025-12-03 — Expanded the **Gmail Integration & Pub/Sub Flow** section with watcher lifecycle notes, artisan command table, OAuth vs. service-account responsibilities, and a webhook sequence diagram; logged the missing persistence path plus the absent `refreshWatchers()` implementation.
- 2025-12-03 — Documented Angular compiler/Karma harness details, added the environment toggle table, captured the Laravel PHPUnit test profile, and summarized RainClock sudo expectations; logged matching gaps/questions about Chrome availability and DB setup for the test harnesses.
- 2025-12-03 — Expanded **Runtime Stack & Tooling** with a cross-layer matrix, mermaid diagram, and deep dives into Angular CLI config, Laravel’s Vite/composer scripts, and RainClock Python requirements/config defaults.
- 2025-12-03 — Added RainClock admin grid orchestration notes (action → modal mapping, RxJS event bus flow) plus a new JobClockController endpoint surface table/diagram covering `/api/logs-archive`, `checkRainClock`, write-mode toggles, and rescue-mode polling.
- 2025-12-03 — Documented the RainClock log console (Angular filters/modal workflow, backend grouping, punch-type limitations), noted the `jab_clock_id` typo, and added matching gaps/questions about route coverage.
- 2025-12-03 — Captured the RainClock location-assignment drawer, add-services modal, `JobClockHistory` type mapping, and the inactive/reactivation grid; highlighted missing helper methods (`assignReassignJobClock`, `addService`) plus new diagrammed flows.
- 2025-12-03 — Documented the RainClock assignment/history console (Angular DataTables, JobClocksService endpoints, JobClockRepository history types, FutureClockAssignment cron) with a new mermaid diagram and added gaps/questions for the missing route + scheduler details.
- 2025-12-03 — Mapped the RainClock history drawer, reassign modal, backdated/future scheduling flags, and `FutureClockAssignment` cron flow; flagged the missing `/get-job-clock-history-by-job-clock` `/get-details-of-clock-history` routes and the lack of a published cron for `/update-clock-from-cron`.
- 2025-12-03 — Added the RainClock OTA Update Pipeline section (git pull, keyfob refresh, Wi-Fi reprovisioning, sudo privileges) plus matching gaps/questions around cron coverage and device credential management.
- 2025-12-03 — Captured Angular dispute drawer + `time-card-details` behavior, documented the unfinished TimeCard change-history/labour controllers, and expanded RainClock firmware/OTA notes (low-power vs maintenance, rescue-mode polling, `check_for_updates.py` pull flow, wifi2 exposure, config-based keyfob toggles). Logged matching gaps and developer questions.
- 2025-12-03 — Mapped the Wi-Fi admin stack (`WifiCredentialsController`, `WifiRepository`, Angular `wifi.service.ts`) and the punch-clock match drawer (Angular `match-punch` + `TimeCardMatchRepository`). Added new gaps/questions around Wi-Fi filtering, assignment history, and the missing `/match-punch` routes.
- 2025-12-03 — Documented the temporary punch scratchpad flow (`punch-clock-new.component.ts` → `TimeCardRepository::checkinFromWeb()` → `MasterComment`) and highlighted that `/get-temp-time-card-msgs` still pulls from the deprecated `temp_time_card_messages` table, leaving the Needs Match modal empty.
- 2025-12-03 — Detailed the RainClock offline archive loop (`rm1.py` + `archiver.py`), how `/api/logs-archive` plus `JobClockLogRepository::createPunchLog()` replay punches, and how the Angular rain-clock log grid filters those records. Added an audit question about storing upload metadata.
- 2025-12-03 — Deepened the keyfob provisioning notes (timestamp bug in `KeyfobController::getMaintenanceWriteMode`, firmware write/maintenance badge behavior, unauthenticated provisioning routes) and logged new gaps/questions for the `/api/mw-keyfobs` contract.
- 2025-12-02 — Reframed doc with YAML front matter, surfaced API.txt, env, middleware, and repository findings from the latest tarball review.
- 2025-12-02 — Captured console commands, Gmail Pub/Sub flows, OpenPhone ingestion, RainClock touchpoints, and highlighted the missing `routes/` directory plus config gaps for Pub/Sub.
- 2025-12-02 — Added deposit-queue, payroll/timecard, and RainClock device stack notes (with file paths) so future passes know where to mine deeper context.
- 2025-12-02 — Documented Angular environment/auth/service wiring plus detailed RainClock Python workflows (rm1, archiver, wifi) to show how front end and hardware hit Laravel APIs.
- 2025-12-02 — Mapped RainClock firmware endpoints to Laravel routes (where available) and logged the eight APIs still missing from this tarball.
- 2025-12-02 — Captured the Angular RainClock module, DataTables log viewer, JobClock repository flows, and the `/api/logs-archive`→`TimeCardRepository::checkin` replay path so offline punches are now documented end-to-end.
- 2025-12-02 — Added Keyfob provisioning notes (cost-code sequencing, maintenance/write-mode exports) plus the asynchronous job assignment UX and FutureClockAssignment cron chain.
- 2025-12-02 — Documented the Angular Time Card module (filters, drawers, approval history grid), mapped its service calls to `TimeCardController`/`ApprovePayHistoryController`, and captured the still-missing `/rm-check-web` + `/match-punch` route definitions.
- 2025-12-02 — New pass covers pay-period pickers, `PayrollRepository` cycle math, the manual punch/match endpoints, and the `wifi2.py` helper hitting production without auth; logged the `generateDaywiseByEmployee` hard-coded date bug plus additional route/security questions.
- 2025-11-?? — Initial high-level inventory of runtime stack, controllers, and integrations (see original author notes).

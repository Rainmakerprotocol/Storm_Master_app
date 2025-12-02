---
title: Storm Master Laravel Snapshot
audience:
  - Copilot
owners:
  - Storm Master AI Ops
status: in-progress
version: 0.3
updated_at: 2025-12-02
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

### Scheduling & Background Work

- `extracted/laravel/app/Console/Kernel.php` currently contains placeholder scheduler comments only; any cron/queue cadence must be tracked elsewhere (likely server-level CRON invoking `artisan schedule:run`).
- The absence of in-repo schedule definitions makes it harder to trace RainClock or Gmail polling intervals, so documenting externally managed cron entries in future drops would improve observability.
- Console commands under `app/Console/Commands` cover all integrations: `gmail:refresh-watchers` and `gmail:run-watchers` bootstrap Google Pub/Sub; `gmail:import-old-mails` backfills Gmail history; `app:create-lead-from-mail` consumes IMAP leads; `app:import-open-phone-calls` paginates OpenPhone cursors; RainClock-specific routines (`app:assign-future-rain-clock`) and appointment syncers (`app:update-appointment-from-calender`, `app:update-appointment-needed`) delegate to repositories/controllers for business logic.
- None of these commands are registered in `Kernel.php`, so ops must be wiring them manually; documenting that wiring is now a priority for the next snapshot.

### Gmail Integration & Pub/Sub Flow

- `GmailServiceRepository` (over 600 lines) centralizes Google service-account auth: it impersonates the delegated admin (`config('services.google.admin_email')`) to list Workspace users, then delegates per-user to start or refresh watchers via `users->watch` on Gmail.
- Pub/Sub push payloads hit `GmailWebhookController`, which hands the decoded envelope to `handlePubSubMessage`; the repository validates base64 payloads, enforces `emailAddress`/`historyId`, and updates `users.history_id` so future deltas fetch only new events.
- Message ingestion normalizes headers, body text, attachments, and friendly dates (using `Carbon::createFromTimestampMs`). Attachments route through `GmailRepository::extractAttachments`, indicating a multi-layer pipeline between service calls, repositories, and database models (`gmail_messages`, `gmail_message_attachments`, etc.).
- Missing config keys (`pubsub_audience`, `pubsub_service_account`) risk breaking the handshake with `VerifyPubSubOidc`; capture those env names during the next deployment walkthrough.

### OpenPhone Telephony Workflow

- `OpenPhoneController` keeps REST endpoints thin but augments responses by caching numbers in `open_phone_numbers` and syncing `users.company_phone` so CRM records reference the assigned number automatically.
- `OpenPhoneRepository` wraps the vendor v1 API with retrying HTTP clients, exposes granular endpoints (calls, recordings, transcripts, summaries, conversations), and even handles cursor encoding/decoding when merging calls across multiple participants.
- Background import flow: `importOpenPhoneCalls` pulls the next unprocessed number, replays participants, merges call histories, updates `settings.last_op_cursor`, and persists call metadata plus recordings/transcripts into `call_mgmts` + related tables.
- This integration assumes the API key is supplied as a raw header (`Authorization: {API_KEY}`) rather than a Bearer token; ensure operations teams provision the correct secret structure when rotating keys.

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
- Pending payroll APIs (`getPendingPayroll`, `getPendingPayrollByEmployee`) aggregate `TimeCard` rows that still lack approvals or payouts; once Angular has wired UI filters, Jarvis could reuse those queries to monitor payroll drift.
- Disputes flow through `app/Http/Controllers/TimeCardDisputeController.php` + `app/Repositories/TimeCardDisputeRepository.php`. Angular launches disputes via `store()`, which creates a `TimeCardDispute`, flips the parent `TimeCard.dispute_status`, and auto-inserts the first `TimeCardDisputeComment` (tying `job_id`, `time_card_id`, `comment`, and `time_card_dispute_id`) so managers have a threaded history.
- The repository tracks a multi-state lifecycle: status 1 (submitted) can become 2 (accepted as-is, meaning `claimed_start_time`/`claimed_end_time` overwrite the TimeCard), 3 (declined, no time change), or 4 (custom adjustment where management supplies `custom_start_time`/`custom_end_time` plus a new cost code). Each resolution path calls `TimeCardRepository::changeStTimeEndTime()` and eventually `savetimeCardPayFromTimeCard()` to recalc pay before setting `final_time` (1=original, 2=employee claim, 3=custom compromise).
- Because `changeDisputeStatus()` enforces non-null claimed/custom times and reuses `TimeCardRepository` methods, RainClock corrections automatically recompute payroll, ensuring NA1/NA2 overtime and cost-code billing stay consistent without manual edits elsewhere. Any automation that touches disputes should call this repository instead of writing to `time_card_disputes` directly, or the payroll recalculation will be skipped.
- Conversation logging lives in `app/Http/Controllers/TimeCardDisputeCommentController.php` + `app/Repositories/TimeCardDisputeCommentRepository.php`. When a user (employee or management) posts a follow-up, the repository links it to the `TimeCard` and auto-populates `job_id`, `comment_user_id`, and `base_comment_id` (the first, non-management record becomes the base for threading). `getAllDisputeCommentByTimeCard()` then splits views by `is_management`, formats each comment with profile/role info (`designations` join), and nests all replies under the root entry so Angular can render Slack-style timelines.
- `ApprovePayHistoryController`/`ApprovePayHistoryRepository` back the `/approve-history-grid` DataTable surfaced in Angular; the repository joins employees, approvers, and jobs, formats approval timestamps/amounts, and exposes paid vs pending badges so payroll staff can audit every mass approval executed through the SPA.
- `TempTimeCardMessageController::getTempMsgsByTimeCard()` provides the `/get-temp-time-card-msgs` endpoint referenced by the Angular drawers whenever someone wants to review the scratchpad comments created during a manual punch or disputed edit. Because it simply orders by `updated_at`, a future enhancement should add pagination before the table grows large.
- `TimeCardDisputeCommentRepository::store()` requires an authenticated user via `Auth::user()`, so RainClock hardware or automation can’t post comments anonymously. If we need system-generated updates (e.g., Jarvis posting verdicts), provision a service account and reuse this repository to keep history consistent.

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
- `archiver.py` packages log files under `logs/` into daily ZIPs and hits `/api/logs-archive`; it auto-enables Wi-Fi, uploads, then tears Wi-Fi down again (see `connect_to_hotspot`/`turn_off_wifi`). `check_for_updates.py` pulls firmware from `git@codebasehq.com:ascentspark/storm-master/smejobclock.git`, merges configs, and refreshes Wi-Fi networks by calling `/api/check-wifi`—the same endpoint wired to `WifiCredentialsController::checkWiFi` and mirrored in the Angular `WifiService`.
- Both `wifi.py` and `wifi2.py` rehydrate `/etc/wpa_supplicant/wpa_supplicant.conf` using JSON from `/api/check-wifi`, respecting priorities/hidden SSIDs. The included `sudoersetup` file documents the exact sudo privileges RainClock units need (wpa_cli, dhclient, uhubctl, systemctl), which is useful when verifying future device hardening steps.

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

#### RainClock Log Ingestion & Payroll Check-In

- `/api/rm-check` ultimately executes `TimeCardController::checkin()` → `TimeCardRepository::checkin()`, which looks up the `job_clock` by either numeric ID or display number, resolves the employee via `Keyfob::where('keyfob_id', ...)`, and applies cost-code automation: code 6 toggles `job_clocks.is_maintenance`, code 7 toggles `write_mode`, code 5 converts the latest unmatched punch into a clock-out, and all other codes create “in” punches while collapsing duplicates under five minutes. Every insert eventually calls `savetimeCardPayFromTimeCard()` so payroll totals stay in sync with RainClock punches.
- `/api/logs-archive` is implemented in `JobClockController::saveArchive()`. It expects a ZIP named like `rainmaker-logs-YYYY-MM-DD.zip`, unpacks every `log/punch_log-*.log`, and for each `PUNCH|<clock>|<keyfob>|<timestamp>` line it delegates to `JobClockLogRepository::createPunchLog()` (to persist analytics rows) and then replays the punch through `TimeCardRepository::checkin()` so offline punches still produce timecards.
- `JobClockLogRepository::getPunchLogsByJobClockId()` powers the Angular log viewer by grouping `job_clock_logs` by date ➜ clock ➜ punch type. It resolves employee names from `users`, keyfob strings from `keyfobs`, and human-friendly cost-code labels via `KeyfobRepository::getCostCode()`, so the SPA can simply render the formatted JSON it receives.
- Device-admin helpers also live in `JobClockController`: `/api/toggle-job-clock-write-mode` flips `job_clocks.write_mode`, `/api/check-rain-clock-id` registers kiosks without pre-assigned IDs, `/api/check-rescue-mode` exposes the `is_rescue` flag so firmware knows when to jump into maintenance, and `/api/logs-archive`/`/api/check-wifi` remain unauthenticated endpoints that any network client could hit today.

Until we receive `routes/api.php`, we assume these controller actions ride the default `Route::middleware(['api'])` stack. Confirm in the next drop whether RainClock endpoints bypass JWT so we can document the exact security posture (right now firmware calls them without tokens).

#### Keyfob Provisioning & Maintenance

- `KeyfobRepository::store()` auto-generates IDs in the format `1-<cost_code>-<timestamp>` every time the Angular `KeyfobService` posts to `/keyfob`. It echoes back the writer job clock number (via `writerJobClock` relation) plus a human label for each cost code, so the SPA can immediately show whether the badge will punch IN/DRIVE/ROOF/SHOP, toggle maintenance, or toggle write mode.
- RainClock write batches pull from `/api/get-un-written-keyfob-by-job-clock`, which simply returns every `keyfobs` row where `writer_job_clock_id` matches the device and `is_written=0`. Once firmware flashes a badge, it calls `/api/change-is-written` so the same record will be excluded from the next poll.
- Support staff can audit badge inventory by employee through `/keyfob-by-employee`, which decorates each record with a short `cost_code_text` (`IN`, `DRIVE`, `ROOF`, `SHOP`, `OUT`, `MNT`, `WRITE`). There is also a maintenance endpoint (`KeyfobController::getMaintenanceWriteMode`) that streams CSV lists of all maintenance/write tokens issued after a given timestamp, making it easy for firmware (or ops scripts) to refresh the `write_keyfobs`/`maintenance_keyfobs` values inside `rainclock/config/app.txt` without redeploying Python code.
- Because these endpoints currently accept unauthenticated GET/POST requests (matching the RainClock firmware behavior), anyone with network access could mark badges as written or download maintenance tokens. Once `routes/api.php` lands, verify whether Sanctum/JWT middleware is supposed to wrap them or if an IP allowlist protects the hardware VLAN instead.

### Routing Gaps & Next Questions

- Because `routes/api.php` and `routes/web.php` were omitted from this drop, we cannot confirm whether new controllers (OpenPhone, Gmail webhook, RainClock endpoints) are exposed to Angular or only callable via console/cron.
- Request that the upstream team include both route files in the next tarball and document which middleware stack protects each integration (JWT-only, signed webhook, or public) so we can harden the auth story before Jarvis attaches.
- Once routes land, prioritize tracing where the deposit queue, payroll/timecard, and RainClock Wi-Fi endpoints attach—especially any unauthenticated URLs RainClock hardware depends on.

## Gaps

- `extracted/laravel/app/Console/Kernel.php` still lacks `schedule()` registrations, so we cannot confirm how artisan commands (Gmail, OpenPhone, RainClock, deposit queues) run in production; capture the server-level cron/systemd wiring in the next drop.
- `routes/api.php` and `routes/web.php` are absent even though `RouteServiceProvider.php` references them; without those files we cannot verify middleware stacks, public endpoints, or any new controllers exposed to Angular or RainClock devices.
- RainClock endpoints are implemented (`TimeCardController::checkin`, `JobClockController::toggleJobClockWriteMode/checkRainClock/checkRescueMode/saveArchive`, `KeyfobController::changeIsWritten/getUnWrittenKeyfobByJobClock`, `WifiCredentialsController::checkWiFi`), but with `routes/api.php` missing we still cannot confirm whether they are intentionally unauthenticated. Firmware currently calls them without JWT, so we need the route definitions and any IP-allowlist details to describe the security posture accurately.
- `/api/logs-archive` ingests arbitrary ZIP files, walks every embedded `.log`, and replays each punch through payroll with no authentication in the drop we have. Until we see the actual route definition, we cannot tell whether the endpoint is restricted to the device VLAN or if someone could spoof punches remotely by uploading a crafted zip.
- `config/services.php` omits the `pubsub_audience` and `pubsub_service_account` keys expected by `app/Http/Middleware/VerifyPubSubOidc.php`, leaving the current config incomplete.
- Deployment artifacts such as the real `.env`, cron tabs, or systemd service definitions are missing, preventing us from validating queue drivers, third-party secrets, or RainClock firmware update hooks end-to-end.
- Crew transfer logging is only partially built: `app/Models/CrewEmployeeChangeLog.php` exists, but no controller/repository actually saves rows, leaving us without the promised history of who moved between crews. Decide whether this belongs in the scheduler (artisan command) or directly inside `CrewRepository::update()` and document the expected cadence.
- `CalendarMasterRepository` is not referenced anywhere else, so we cannot tell whether the `cal_id` registry is populated in production or if another system owns calendar provisioning. Until we see routes/Angular components hitting this repository, treat calendar sync as an open question.
- `TimeCardService` references `/rm-check-web`, `/match-punch`, `/store-temporary-punch`, and `/store-temporary-out-punch`, but no PHP route/controller in this drop exposes those URLs. We need the missing `routes/api.php` (or confirmation that they live in a separate package) to document who can hit the web punch/match APIs and whether they bypass JWT the way RainClock firmware does.

## Agent Notes

- Next sweep: inventory queued jobs/events, confirm how RainClock Python scripts in `extracted/rainclock/` call into Laravel, and map which repositories the Angular SPA invokes most frequently.
- Mirror any net-new findings that affect developer handoffs into `alignment.md` once validated.

## Developer Questions (for next sync)

- Provide the server-level cron/systemd definitions that trigger Gmail watcher refresh (`gmail:refresh-watchers`), OpenPhone imports, RainClock assignment jobs, and the dormant Google Calendar sync so we can describe the activation path.
- Confirm whether `WifiCredentialsController::checkWiFi` is intended to stay unauthenticated or if a token/header should be enforced for RainClock hardware—if so, share the expected header format so firmware updates stay compatible.
- Share `routes/api.php` + `routes/web.php` (or at least the RainClock/Wi-Fi related route excerpts) so we can verify middleware stacks and confirm which Angular modules consume these endpoints.
- Confirm the intended authentication model for `/api/rm-check`, `/api/logs-archive`, `/api/toggle-job-clock-write-mode`, `/api/change-is-written`, `/api/get-un-written-keyfob-by-job-clock`, `/api/check-rain-clock-id`, and `/api/check-rescue-mode`. If they are meant to be public, document any IP allowlists or shared secrets; if not, we need the middleware definitions so RainClock firmware can be updated accordingly.
- Clarify how RainClock firmware is supposed to refresh `write_keyfobs`/`maintenance_keyfobs` in `config/app.txt`. The repo exposes `KeyfobController::getMaintenanceWriteMode`, but the scripts never call it; understanding the intended workflow will keep maintenance toggles in sync.
- Provide route excerpts (or controller notes) for `/rm-check-web`, `/match-punch`, `/store-temporary-punch`, and `/store-temporary-out-punch`. Angular’s `TimeCardService` calls each of these today, but the PHP drop contains no references, so we cannot document their middleware or confirm whether they reuse the same RainClock punch controllers.

## Update Log

- 2025-12-02 — Reframed doc with YAML front matter, surfaced API.txt, env, middleware, and repository findings from the latest tarball review.
- 2025-12-02 — Captured console commands, Gmail Pub/Sub flows, OpenPhone ingestion, RainClock touchpoints, and highlighted the missing `routes/` directory plus config gaps for Pub/Sub.
- 2025-12-02 — Added deposit-queue, payroll/timecard, and RainClock device stack notes (with file paths) so future passes know where to mine deeper context.
- 2025-12-02 — Documented Angular environment/auth/service wiring plus detailed RainClock Python workflows (rm1, archiver, wifi) to show how front end and hardware hit Laravel APIs.
- 2025-12-02 — Mapped RainClock firmware endpoints to Laravel routes (where available) and logged the eight APIs still missing from this tarball.
- 2025-12-02 — Captured the Angular RainClock module, DataTables log viewer, JobClock repository flows, and the `/api/logs-archive`→`TimeCardRepository::checkin` replay path so offline punches are now documented end-to-end.
- 2025-12-02 — Added Keyfob provisioning notes (cost-code sequencing, maintenance/write-mode exports) plus the asynchronous job assignment UX and FutureClockAssignment cron chain.
- 2025-12-02 — Documented the Angular Time Card module (filters, drawers, approval history grid), mapped its service calls to `TimeCardController`/`ApprovePayHistoryController`, and captured the still-missing `/rm-check-web` + `/match-punch` route definitions.
- 2025-11-?? — Initial high-level inventory of runtime stack, controllers, and integrations (see original author notes).


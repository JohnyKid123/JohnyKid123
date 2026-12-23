<h1 align="center">Hi, I'm Alex Venkov</h1>
<h3 align="center">Software Engineering student at Shumen University Â· Shumen, Bulgaria</h3>

<p align="center">
  C# Â· ASP.NET Core Â· Entity Framework Â· SQL Server Â· Blazor Â· some Python and JavaScript
</p>

<p align="left"> <img src="https://komarev.com/ghpvc/?username=johnykid123&label=Profile%20views&color=2acadf&style=plastic" alt="johnykid123" /> </p>

- ðŸ”­ Open-source .NET contributor, with 30 merged PRs across Elsa Workflows, MudBlazor, Orchard Core, Wolverine, Marten, JasperFx and Humanizer
- ðŸŒ± Building and reviewing C# / ASP.NET Core applications
- ðŸ“« Email: **alexvenmil@gmail.com**
- ðŸ”— LinkedIn: [alex-venkov-80306a25b](https://www.linkedin.com/in/alex-venkov-80306a25b)

## ðŸ› ï¸ Merged open-source contributions

Verified merges only, newest first.

### Elsa Workflows
- **[fix(identity): skip the bootstrap error when configuration users can sign in (PR #9358)](https://github.com/elsa-workflows/elsa-core/pull/9358)** â€” the identity bootstrap error is skipped when configuration users can already sign in. Fixes [#8621](https://github.com/elsa-workflows/elsa-core/issues/8621). Merged 18 December 2026.
- **[Restore ExpandoObject[] variables after resume (PR #9426)](https://github.com/elsa-workflows/elsa-core/pull/9426)** â€” `ExpandoObject[]` workflow variables are restored after resume instead of becoming null. Fixes [#8633](https://github.com/elsa-workflows/elsa-core/issues/8633). Merged 8 December 2026.
- **[Delete bookmark queue and dead-letter rows when instances are deleted (PR #9427)](https://github.com/elsa-workflows/elsa-core/pull/9427)** â€” deleting a workflow instance also removes its bookmark queue and dead-letter rows. Fixes [#8191](https://github.com/elsa-workflows/elsa-core/issues/8191). Merged 8 December 2026.
- **[Add a password input UI hint for the designer (PR #9321)](https://github.com/elsa-workflows/elsa-core/pull/9321)** â€” activity inputs can use `InputUIHints.Password` so Studio masks the literal value. Fixes [#2836](https://github.com/elsa-workflows/elsa-core/issues/2836). Merged 5 December 2026.
- **[Stop a named tenant from re-homing a tenant-agnostic EF key (PR #9373)](https://github.com/elsa-workflows/elsa-core/pull/9373)** â€” a named tenant can no longer move a tenant-agnostic EF Core key-value row onto itself. Fixes [#8440](https://github.com/elsa-workflows/elsa-core/issues/8440). Merged 4 December 2026.
- **[Finish HttpEndpoint instances rejected for invalid payloads (PR #9361)](https://github.com/elsa-workflows/elsa-core/pull/9361)** â€” HttpEndpoint instances rejected for invalid JSON or oversized payloads now finish instead of staying suspended. Fixes [#8755](https://github.com/elsa-workflows/elsa-core/issues/8755). Merged 4 December 2026.
- **[Bind the definition cache token before the store read (PR #9362)](https://github.com/elsa-workflows/elsa-core/pull/9362)** â€” the definition cache change token is taken before the store read, so a publish during a cache miss cannot leave a stale definition cached. Fixes [#8791](https://github.com/elsa-workflows/elsa-core/issues/8791). Merged 4 December 2026.
- **[Resume each waiting bulk dispatch by its activity instance (PR #9359)](https://github.com/elsa-workflows/elsa-core/pull/9359)** â€” two `BulkDispatchWorkflows` activities in one parent no longer share a resume key. Fixes [#8835](https://github.com/elsa-workflows/elsa-core/issues/8835). Merged 3 December 2026.
- **[feat(studio): show log persistence mode in the workflow instance viewer (PR #9119)](https://github.com/elsa-workflows/elsa-core/pull/9119)** â€” showed the workflow log persistence mode in the instance viewer. Fixes [#5271](https://github.com/elsa-workflows/elsa-core/issues/5271). Merged 2 November 2026.
- **[Add MultipartFormDataHttpContentFactory for form content (PR #9118)](https://github.com/elsa-workflows/elsa-core/pull/9118)** â€” added `multipart/form-data` support in HTTP workflows. Fixes [#75](https://github.com/elsa-workflows/elsa-core/issues/75). Merged 31 October 2026.
- **[Persist Cancelling before cancellation dispatch (PR #9115)](https://github.com/elsa-workflows/elsa-core/pull/9115)** â€” persisted a `Cancelling` sub-status before cancellation is dispatched, across Memory, EF Core, Dapper, MongoDB and Elasticsearch. Fixes [#5187](https://github.com/elsa-workflows/elsa-core/issues/5187). Merged 30 October 2026.
- **[Prevent duplicate bookmark IDs when restoring background activities (PR #8879)](https://github.com/elsa-workflows/elsa-core/pull/8879)** â€” merged 22 October 2026.
- **[Hide Studio agents menu when the backend feature is unavailable (PR #8830)](https://github.com/elsa-workflows/elsa-core/pull/8830)** â€” merged 14 October 2026.
- **[Clean up labels when workflow versions are deleted (PR #8829)](https://github.com/elsa-workflows/elsa-core/pull/8829)** â€” merged 14 October 2026.
- **[Validate null and whitespace cron expressions (PR #8828)](https://github.com/elsa-workflows/elsa-core/pull/8828)** â€” merged 14 October 2026.
- **[Handle parser-agnostic cron format errors (PR #8826)](https://github.com/elsa-workflows/elsa-core/pull/8826)** â€” merged 14 October 2026.
- **[Handle null or missing memory references when reading synthetic outputs (PR #8825)](https://github.com/elsa-workflows/elsa-core/pull/8825)** â€” merged 14 October 2026.

### MudBlazor
- **[MudTreeView: accessible names for multi-selection checkboxes (PR #14019)](https://github.com/MudBlazor/MudBlazor/pull/14019)** â€” merged 13 October 2026.
- **[MudNavGroup: fix unnamed nested navigation landmarks (PR #14017)](https://github.com/MudBlazor/MudBlazor/pull/14017)** â€” merged 13 October 2026.
- **[MudTablePager / MudDataGridPager: accessible names for rows-per-page controls (PR #14011)](https://github.com/MudBlazor/MudBlazor/pull/14011)** â€” merged 13 October 2026.

### Orchard Core
- **[Log a warning when no handler processes a recipe step (PR #20383)](https://github.com/OrchardCMS/OrchardCore/pull/20383)** â€” logs a warning when a recipe step has no handler. Fixes [#20190](https://github.com/OrchardCMS/OrchardCore/issues/20190). Merged 22 December 2026.
- **[Log a warning when a recipe names a feature or theme that does not exist (PR #20394)](https://github.com/OrchardCMS/OrchardCore/pull/20394)** â€” logs a warning when a recipe names a feature or theme that does not exist. Fixes [#20191](https://github.com/OrchardCMS/OrchardCore/issues/20191). Merged 18 December 2026.
- **[Content Edit: breadcrumb back to the listable type list (PR #20153)](https://github.com/OrchardCMS/OrchardCore/pull/20153)** â€” added a breadcrumb link back to the filtered content list (or a local `returnUrl`). Fixes [#6666](https://github.com/OrchardCMS/OrchardCore/issues/6666). Merged 29 October 2026.

### Wolverine
- **[GH-6806: read OldestOutgoing through DbDataReader so NodaTime Instant is not lost (PR #6882)](https://github.com/JasperFx/wolverine/pull/6882)** â€” closes [#6806](https://github.com/JasperFx/wolverine/issues/6806). Merged 22 December 2026.
- **[GH-6870: order a try/finally middleware stop and emit the check once (PR #6876)](https://github.com/JasperFx/wolverine/pull/6876)** â€” closes [#6870](https://github.com/JasperFx/wolverine/issues/6870). Merged 22 December 2026.
- **[GH-6867: treat partitioned expansion copies as in flight (PR #6877)](https://github.com/JasperFx/wolverine/pull/6877)** â€” closes [#6867](https://github.com/JasperFx/wolverine/issues/6867). Merged 22 December 2026.

### Marten
- **[GH-6409: purge high water skip retention on the first owner poll (PR #6410)](https://github.com/JasperFx/marten/pull/6410)** â€” fixes [#6409](https://github.com/JasperFx/marten/issues/6409). Merged 22 December 2026.
- **[Assert a document's expected version at commit without updating it (PR #6379)](https://github.com/JasperFx/marten/pull/6379)** â€” fixes [#6093](https://github.com/JasperFx/marten/issues/6093). Merged 22 December 2026.

### JasperFx
- **[Compare tenant OR-predicate results as an unordered set (PR #1497)](https://github.com/JasperFx/jasperfx/pull/1497)** â€” merged 22 December 2026.

### Humanizer
- **[Localize single-unit TimeSpan.Humanize(toWords: true) phrases (PR #2047)](https://github.com/Humanizr/Humanizer/pull/2047)** â€” fixes [#2005](https://github.com/Humanizr/Humanizer/issues/2005). Merged 22 December 2026.

## ðŸ“¬ Submitted, still open

These are submitted pull requests, not merges.

- [Elsa Workflows #9433](https://github.com/elsa-workflows/elsa-core/pull/9433) â€” assert `OperationCanceledException` in `CallerTokenCancelLeavesLastCommittedState` (fixes [#9418](https://github.com/elsa-workflows/elsa-core/issues/9418))
- [Elsa Workflows #9432](https://github.com/elsa-workflows/elsa-core/pull/9432) â€” send dispatch notifications from `MassTransitWorkflowDispatcher` (fixes [#8812](https://github.com/elsa-workflows/elsa-core/issues/8812))
- [Elsa Workflows #9431](https://github.com/elsa-workflows/elsa-core/pull/9431) â€” include `CompletedBy` in the EF UserTasks History scope (fixes [#8174](https://github.com/elsa-workflows/elsa-core/issues/8174))
- [Elsa Workflows #9430](https://github.com/elsa-workflows/elsa-core/pull/9430) â€” return activity id and code on workflow publication errors (fixes [#9068](https://github.com/elsa-workflows/elsa-core/issues/9068))
- [Elsa Workflows #9429](https://github.com/elsa-workflows/elsa-core/pull/9429) â€” add `GET /identity/roles/{id}` with tenant isolation (fixes [#8594](https://github.com/elsa-workflows/elsa-core/issues/8594))
- [Elsa Workflows #9428](https://github.com/elsa-workflows/elsa-core/pull/9428) â€” make EF Core user-task safe search case-insensitive (fixes [#8175](https://github.com/elsa-workflows/elsa-core/issues/8175))
- [Elsa Workflows #9360](https://github.com/elsa-workflows/elsa-core/pull/9360) â€” keep a shared `"*"` definition published when a tenant publishes its own (fixes [#9339](https://github.com/elsa-workflows/elsa-core/issues/9339))
- [Elsa Workflows #9356](https://github.com/elsa-workflows/elsa-core/pull/9356) â€” register one Dapper DateTimeOffset handler for every provider (fixes [#8546](https://github.com/elsa-workflows/elsa-core/issues/8546))
- [Avalonia #22770](https://github.com/AvaloniaUI/Avalonia/pull/22770) â€” `{x:Static}` resolution of internal members (depends on [XamlX #149](https://github.com/kekekeks/XamlX/pull/149))
- [PowerToys #52036](https://github.com/microsoft/PowerToys/pull/52036) â€” Peek remembers media volume and mute (still a draft)
- [ASP.NET Core #69790](https://github.com/dotnet/aspnetcore/pull/69790) â€” `{URL}` server variable in IIS URL Rewrite
- [ASP.NET Core #69911](https://github.com/dotnet/aspnetcore/pull/69911) â€” remove unreachable certificate null check in Kestrel HTTPS middleware
- [Meilisearch .NET #771](https://github.com/meilisearch/meilisearch-dotnet/pull/771) â€” federated faceting options
- [Meilisearch .NET #770](https://github.com/meilisearch/meilisearch-dotnet/pull/770) â€” inline dynamic search rule preview
- [hackforla/VRMS #2239](https://github.com/hackforla/VRMS/pull/2239) â€” Cypress CommonJS config under an ESM root

## ðŸ’» Projects

- **[HookRelay](https://github.com/JohnyKid123/HookRelay)** â€” reliable webhook and transactional outbox delivery engine in .NET 10 / ASP.NET Core / EF Core with HMAC-SHA256 signing, exponential backoff retries, per-endpoint circuit breaker, Dead-Letter Queue replay, Docker Compose, GitHub Actions CI, and 48 automated unit & integration tests.
- **[QuotaGuard](https://github.com/JohnyKid123/QuotaGuard)** â€” async API rate limiter and multi-tenant quota engine in Python 3.12 / FastAPI with Token Bucket, Sliding Window and Fixed Window algorithms, atomic Redis Lua scripts, SHA-256 hashed API keys, Prometheus metrics, Docker Compose, GitHub Actions CI, and 36 automated tests (`ruff` + `mypy` clean).
- **[LedgerFlow](https://github.com/JohnyKid123/LedgerFlow)** â€” event-sourced double-entry ledger and audit engine in .NET 10 / ASP.NET Core / EF Core with optimistic concurrency, integer minor-unit multi-currency safety, idempotent posting, point-in-time balance replay, Docker Compose, GitHub Actions CI, and 45 automated unit & integration tests.
- **[JobPulse](https://github.com/JohnyKid123/JobPulse)** â€” async distributed Cron and DAG workflow orchestrator in Python 3.12 / FastAPI / SQLAlchemy with topological scheduling, cycle detection, retry backoff, worker lease crash recovery, Prometheus metrics, Docker Compose, GitHub Actions CI, and 30 automated tests (`ruff` + `mypy` clean).
- **[FlagForge](https://github.com/JohnyKid123/FlagForge)** â€” multi-environment feature flag and progressive rollout engine in .NET 10 / ASP.NET Core / EF Core with deterministic MurmurHash3 bucketing, AND/OR targeting rules, sticky A/B variants, kill switches, ETag caching, SSE live updates, immutable audit log, Docker Compose, GitHub Actions CI, and 77 automated unit & integration tests.
- **[VaultGate](https://github.com/JohnyKid123/VaultGate)** â€” envelope-encrypted secrets and key rotation service in Python 3.12 / FastAPI / SQLAlchemy with AES-256-GCM (KEK/DEK), versioned secrets & rollback, automated KEK rotation, scoped TTL leases, hash-chained audit verification, Prometheus metrics, Docker Compose, GitHub Actions CI, and 57 automated tests (`ruff` + `mypy` clean).
- **[SagaFlow](https://github.com/JohnyKid123/SagaFlow)** â€” distributed saga and compensation orchestrator in .NET 10 / ASP.NET Core / EF Core with crash-safe step checkpoints, exponential backoff retries, automatic reverse-order compensation, DLQ manual resume, Docker Compose, GitHub Actions CI, and 88 automated unit & integration tests.
- **[ProbeMesh](https://github.com/JohnyKid123/ProbeMesh)** â€” async synthetic monitoring, SLO error-budget burn-rate, and incident alerting engine in Python 3.12 / FastAPI / SQLAlchemy with HTTP/TCP/TLS/JSON probes, flapping suppression, HMAC-signed webhook escalations, status page API, Prometheus metrics, Docker Compose, GitHub Actions CI, and 50 automated tests (`ruff` + `mypy` clean).
- **[CacheForge](https://github.com/JohnyKid123/CacheForge)** â€” multi-tier cache and stampede-protection proxy in .NET 10 / ASP.NET Core with L1 bounded LRU/LFU + L2 SQLite/Redis stores, single-flight request coalescing, stale-while-revalidate, XFetch early expiration, tag-based invalidation with SSE, Prometheus metrics, Docker Compose, GitHub Actions CI, and 82 automated unit & integration tests.
- **[StreamSync](https://github.com/JohnyKid123/StreamSync)** â€” schema-validated event-streaming ETL and DLQ pipeline engine in Python 3.12 / FastAPI / SQLAlchemy with versioned JSON Schema registry, declarative transforms, idempotent deduplication, checkpointed offsets, DLQ replay, Prometheus metrics, Docker Compose, GitHub Actions CI, and 69 automated tests (`ruff` + `mypy` clean).
- **[VacationManager](https://github.com/JohnyKid123/VacationManagerMain)** â€” ASP.NET Core / Blazor vacation management app with Entity Framework and SQL. I also merged [PR #1](https://github.com/JohnyKid123/VacationManagerMain/pull/1) to make the project easier to build, test and review.
- **[Dish Discovery](https://github.com/Food-Discovery/Food_Discovery)** â€” recipe catalog web app (C# / ASP.NET Core), a group project for IT Career.
- **[Blazor AI ChatBot](https://github.com/JohnyKid123/Blazor-AI-ChatBot)** â€” Blazor chatbot; I merged a change that removed exposed API credentials from tracked files ([PR #1](https://github.com/JohnyKid123/Blazor-AI-ChatBot/pull/1)).

# ðŸ“Š GitHub Stats
![](https://github-readme-streak-stats.herokuapp.com/?user=JohnyKid123&theme=radical&hide_border=false)<br/>

<p><img align="centre" src="https://github-readme-stats.vercel.app/api/top-langs?username=johnykid123&show_icons=true&title_color=fd428d&text_color=f7d747&bg_color=141321&locale=en&layout=compact" alt="johnykid123" /></p>

<p>&nbsp;<img align="centre" src="https://github-readme-stats.vercel.app/api?username=johnykid123&show_icons=true&title_color=fd428d&text_color=f7d747&bg_color=141321&locale=en" alt="johnykid123" /></p>

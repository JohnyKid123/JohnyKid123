<h1 align="center">Hi, I'm Alex Venkov</h1>
<h3 align="center">Software Engineering student at Shumen University · Shumen, Bulgaria</h3>

<p align="center">
  C# · ASP.NET Core · Entity Framework · SQL Server · Blazor · some Python and JavaScript
</p>

<p align="left"> <img src="https://komarev.com/ghpvc/?username=johnykid123&label=Profile%20views&color=2acadf&style=plastic" alt="johnykid123" /> </p>

- 🔭 Open-source .NET contributor, with 45 merged PRs across Elsa Workflows, MudBlazor, Orchard Core, Wolverine, Marten, JasperFx, Humanizer, Spectre.Console, Testcontainers, Markdig, Akka.NET, TUnit, Shouldly and Nino
- 🔄 13 more PRs open for review in Npgsql, protobuf-net, linq2db, NLog, CAP and others
- 🌱 Building and reviewing C# / ASP.NET Core applications
- 📫 Email: **alexvenmil@gmail.com**
- 🔗 LinkedIn: [alex-venkov-80306a25b](https://www.linkedin.com/in/alex-venkov-80306a25b)

## 🛠️ Merged open-source contributions

Verified merges only, newest first.

### Elsa Workflows
- **[feat(identity): add GET /identity/roles/{id} (PR #9429)](https://github.com/elsa-workflows/elsa-core/pull/9429)** — `GET /identity/roles/{id}` returns a single role while enforcing tenant isolation. Fixes [#8594](https://github.com/elsa-workflows/elsa-core/issues/8594). Merged 31 December 2026.
- **[fix(api): return activity id and code on workflow publication errors (PR #9430)](https://github.com/elsa-workflows/elsa-core/pull/9430)** — workflow publication errors include the activity id and error code. Fixes [#9068](https://github.com/elsa-workflows/elsa-core/issues/9068). Merged 31 December 2026.
- **[fix(persistence): include CompletedBy in the EF UserTasks History scope (PR #9431)](https://github.com/elsa-workflows/elsa-core/pull/9431)** — EF Core user task history includes tasks completed by the user. Fixes [#8174](https://github.com/elsa-workflows/elsa-core/issues/8174). Merged 31 December 2026.
- **[fix(agents): stop AgentActivityProvider forcing RunAsynchronously to true (PR #9530)](https://github.com/elsa-workflows/elsa-core/pull/9530)** — agent activities respect the configured `RunAsynchronously` value. Closes [#8798](https://github.com/elsa-workflows/elsa-core/issues/8798). Merged 27 December 2026.
- **[fix(identity): skip the bootstrap error when configuration users can sign in (PR #9358)](https://github.com/elsa-workflows/elsa-core/pull/9358)** — the identity bootstrap error is skipped when configuration users can already sign in. Fixes [#8621](https://github.com/elsa-workflows/elsa-core/issues/8621). Merged 18 December 2026.
- **[Restore ExpandoObject[] variables after resume (PR #9426)](https://github.com/elsa-workflows/elsa-core/pull/9426)** — `ExpandoObject[]` workflow variables are restored after resume instead of becoming null. Fixes [#8633](https://github.com/elsa-workflows/elsa-core/issues/8633). Merged 8 December 2026.
- **[Delete bookmark queue and dead-letter rows when instances are deleted (PR #9427)](https://github.com/elsa-workflows/elsa-core/pull/9427)** — deleting a workflow instance also removes its bookmark queue and dead-letter rows. Fixes [#8191](https://github.com/elsa-workflows/elsa-core/issues/8191). Merged 8 December 2026.
- **[Add a password input UI hint for the designer (PR #9321)](https://github.com/elsa-workflows/elsa-core/pull/9321)** — activity inputs can use `InputUIHints.Password` so Studio masks the literal value. Fixes [#2836](https://github.com/elsa-workflows/elsa-core/issues/2836). Merged 5 December 2026.
- **[Stop a named tenant from re-homing a tenant-agnostic EF key (PR #9373)](https://github.com/elsa-workflows/elsa-core/pull/9373)** — a named tenant can no longer move a tenant-agnostic EF Core key-value row onto itself. Fixes [#8440](https://github.com/elsa-workflows/elsa-core/issues/8440). Merged 4 December 2026.
- **[Finish HttpEndpoint instances rejected for invalid payloads (PR #9361)](https://github.com/elsa-workflows/elsa-core/pull/9361)** — HttpEndpoint instances rejected for invalid JSON or oversized payloads now finish instead of staying suspended. Fixes [#8755](https://github.com/elsa-workflows/elsa-core/issues/8755). Merged 4 December 2026.
- **[Bind the definition cache token before the store read (PR #9362)](https://github.com/elsa-workflows/elsa-core/pull/9362)** — the definition cache change token is taken before the store read, so a publish during a cache miss cannot leave a stale definition cached. Fixes [#8791](https://github.com/elsa-workflows/elsa-core/issues/8791). Merged 4 December 2026.
- **[Resume each waiting bulk dispatch by its activity instance (PR #9359)](https://github.com/elsa-workflows/elsa-core/pull/9359)** — two `BulkDispatchWorkflows` activities in one parent no longer share a resume key. Fixes [#8835](https://github.com/elsa-workflows/elsa-core/issues/8835). Merged 3 December 2026.
- **[feat(studio): show log persistence mode in the workflow instance viewer (PR #9119)](https://github.com/elsa-workflows/elsa-core/pull/9119)** — showed the workflow log persistence mode in the instance viewer. Fixes [#5271](https://github.com/elsa-workflows/elsa-core/issues/5271). Merged 2 November 2026.
- **[Add MultipartFormDataHttpContentFactory for form content (PR #9118)](https://github.com/elsa-workflows/elsa-core/pull/9118)** — added `multipart/form-data` support in HTTP workflows. Fixes [#75](https://github.com/elsa-workflows/elsa-core/issues/75). Merged 31 October 2026.
- **[Persist Cancelling before cancellation dispatch (PR #9115)](https://github.com/elsa-workflows/elsa-core/pull/9115)** — persisted a `Cancelling` sub-status before cancellation is dispatched, across Memory, EF Core, Dapper, MongoDB and Elasticsearch. Fixes [#5187](https://github.com/elsa-workflows/elsa-core/issues/5187). Merged 30 October 2026.
- **[Prevent duplicate bookmark IDs when restoring background activities (PR #8879)](https://github.com/elsa-workflows/elsa-core/pull/8879)** — merged 22 October 2026.
- **[Hide Studio agents menu when the backend feature is unavailable (PR #8830)](https://github.com/elsa-workflows/elsa-core/pull/8830)** — merged 14 October 2026.
- **[Clean up labels when workflow versions are deleted (PR #8829)](https://github.com/elsa-workflows/elsa-core/pull/8829)** — merged 14 October 2026.
- **[Validate null and whitespace cron expressions (PR #8828)](https://github.com/elsa-workflows/elsa-core/pull/8828)** — merged 14 October 2026.
- **[Handle parser-agnostic cron format errors (PR #8826)](https://github.com/elsa-workflows/elsa-core/pull/8826)** — merged 14 October 2026.
- **[Handle null or missing memory references when reading synthetic outputs (PR #8825)](https://github.com/elsa-workflows/elsa-core/pull/8825)** — merged 14 October 2026.

### MudBlazor
- **[MudTreeView: accessible names for multi-selection checkboxes (PR #14019)](https://github.com/MudBlazor/MudBlazor/pull/14019)** — merged 13 October 2026.
- **[MudNavGroup: fix unnamed nested navigation landmarks (PR #14017)](https://github.com/MudBlazor/MudBlazor/pull/14017)** — merged 13 October 2026.
- **[MudTablePager / MudDataGridPager: accessible names for rows-per-page controls (PR #14011)](https://github.com/MudBlazor/MudBlazor/pull/14011)** — merged 13 October 2026.

### Orchard Core
- **[Fix pruning of expired managed OpenId certificates (PR #20513)](https://github.com/OrchardCMS/OrchardCore/pull/20513)** — fixes [#20064](https://github.com/OrchardCMS/OrchardCore/issues/20064). Merged 26 December 2026.
- **[Log a warning when no handler processes a recipe step (PR #20383)](https://github.com/OrchardCMS/OrchardCore/pull/20383)** — logs a warning when a recipe step has no handler. Fixes [#20190](https://github.com/OrchardCMS/OrchardCore/issues/20190). Merged 22 December 2026.
- **[Log a warning when a recipe names a feature or theme that does not exist (PR #20394)](https://github.com/OrchardCMS/OrchardCore/pull/20394)** — logs a warning when a recipe names a feature or theme that does not exist. Fixes [#20191](https://github.com/OrchardCMS/OrchardCore/issues/20191). Merged 18 December 2026.
- **[Content Edit: breadcrumb back to the listable type list (PR #20153)](https://github.com/OrchardCMS/OrchardCore/pull/20153)** — added a breadcrumb link back to the filtered content list (or a local `returnUrl`). Fixes [#6666](https://github.com/OrchardCMS/OrchardCore/issues/6666). Merged 29 October 2026.

### Wolverine
- **[GH-6806: read OldestOutgoing through DbDataReader so NodaTime Instant is not lost (PR #6882)](https://github.com/JasperFx/wolverine/pull/6882)** — closes [#6806](https://github.com/JasperFx/wolverine/issues/6806). Merged 22 December 2026.
- **[GH-6870: order a try/finally middleware stop and emit the check once (PR #6876)](https://github.com/JasperFx/wolverine/pull/6876)** — closes [#6870](https://github.com/JasperFx/wolverine/issues/6870). Merged 22 December 2026.
- **[GH-6867: treat partitioned expansion copies as in flight (PR #6877)](https://github.com/JasperFx/wolverine/pull/6877)** — closes [#6867](https://github.com/JasperFx/wolverine/issues/6867). Merged 22 December 2026.

### Marten
- **[Filter MetadataForAsync by tenant on conjoined tables (PR #6425)](https://github.com/JasperFx/marten/pull/6425)** — fixes [#6417](https://github.com/JasperFx/marten/issues/6417). Merged 23 December 2026.
- **[GH-6409: purge high water skip retention on the first owner poll (PR #6410)](https://github.com/JasperFx/marten/pull/6410)** — fixes [#6409](https://github.com/JasperFx/marten/issues/6409). Merged 22 December 2026.
- **[Assert a document's expected version at commit without updating it (PR #6379)](https://github.com/JasperFx/marten/pull/6379)** — fixes [#6093](https://github.com/JasperFx/marten/issues/6093). Merged 22 December 2026.

### JasperFx
- **[Compare tenant OR-predicate results as an unordered set (PR #1497)](https://github.com/JasperFx/jasperfx/pull/1497)** — closes [#1495](https://github.com/JasperFx/jasperfx/issues/1495). Merged 22 December 2026.
- **[Fix F# codegen to dispose UsingBlock method returns (PR #1496)](https://github.com/JasperFx/jasperfx/pull/1496)** — closes [#1494](https://github.com/JasperFx/jasperfx/issues/1494). Merged 22 December 2026.

### Humanizer
- **[Localize single-unit TimeSpan.Humanize(toWords: true) phrases (PR #2047)](https://github.com/Humanizr/Humanizer/pull/2047)** — fixes [#2005](https://github.com/Humanizr/Humanizer/issues/2005). Merged 22 December 2026.

### Spectre.Console
- **[Fix TaskCanceledException when the spinner loop exits normally (PR #2288)](https://github.com/spectreconsole/spectre.console/pull/2288)** — fixes [#1814](https://github.com/spectreconsole/spectre.console/issues/1814). Merged 26 December 2026.
- **[Fix leftover live-frame characters when MarkupLine wraps (PR #2286)](https://github.com/spectreconsole/spectre.console/pull/2286)** — fixes [#1146](https://github.com/spectreconsole/spectre.console/issues/1146). Merged 26 December 2026.

### Testcontainers
- **[perf: Enumerate Docker build context files lazily (PR #1855)](https://github.com/testcontainers/testcontainers-dotnet/pull/1855)** — fixes [#1850](https://github.com/testcontainers/testcontainers-dotnet/issues/1850). Merged 26 December 2026.

### Markdig
- **[Fix nested custom containers with matching fence lengths (#232) (PR #1018)](https://github.com/xoofx/markdig/pull/1018)** — nested custom containers with matching fence lengths render with the correct nesting. Fixes [#232](https://github.com/xoofx/markdig/issues/232). Merged 1 January 2027.

### Akka.NET
- **[Add regression tests for generic Serialization V2 formatters (PR #9416)](https://github.com/akkadotnet/akka.net/pull/9416)** — regression coverage checks that Serialization V2 preserves type arguments for a formatter nested in a generic type. Fixes [#8821](https://github.com/akkadotnet/akka.net/issues/8821). Merged 31 December 2026.

### TUnit
- **[fix(core): fail array conversion when a nested collection is not a scalar element (PR #8304)](https://github.com/thomhurst/TUnit/pull/8304)** — converting a test argument to an array now fails when it contains a nested collection, instead of silently dropping data. Fixes [#8268](https://github.com/thomhurst/TUnit/issues/8268). Merged 30 December 2026.

### Shouldly
- **[Escape control characters in failure messages without a stray semicolon (PR #1583)](https://github.com/shouldly/shouldly/pull/1583)** — string assertion failures show control characters as readable escape sequences without an extra semicolon. Fixes [#1551](https://github.com/shouldly/shouldly/issues/1551). Merged 30 December 2026.

### Nino
- **[fix(core): write rank 2 to 4 arrays with non-zero lower bounds (PR #632)](https://github.com/JasonXuDeveloper/Nino/pull/632)** — two-, three- and four-dimensional arrays that do not start at index zero can now be serialized. Fixes [#614](https://github.com/JasonXuDeveloper/Nino/issues/614). Merged 30 December 2026.

## 🔄 Open pull requests under review

Submitted upstream and awaiting maintainer review, newest first.

### CAP
- **[Skip unreadable retry rows instead of failing the whole pass (PR #1830)](https://github.com/dotnetcore/CAP/pull/1830)** — an unreadable stored message is marked as failed without stopping retries for the remaining messages. Fixes [#1827](https://github.com/dotnetcore/CAP/issues/1827). Opened 29 December 2026.

### NCalc
- **[Add Line and Column to NCalcParserException (PR #673)](https://github.com/ncalc/ncalc/pull/673)** — `NCalcParserException` exposes the line and column of a parse error. Fixes [#666](https://github.com/ncalc/ncalc/issues/666). Opened 29 December 2026.

### AsmResolver
- **[Fix MSF free block map placement for large PDB files (PR #827)](https://github.com/Washi1337/AsmResolver/pull/827)** — writing large PDB files places free-block maps correctly and no longer overwrites stream data. Fixes [#821](https://github.com/Washi1337/AsmResolver/issues/821). Opened 29 December 2026.

### NLog
- **[ScopeProperty - Return raw values for simple immutable types (PR #6429)](https://github.com/NLog/NLog/pull/6429)** — `${scopeproperty}` preserves the original types of simple values such as integers, GUIDs and decimals. Resolves [#6428](https://github.com/NLog/NLog/issues/6428). Opened 29 December 2026.

### linq2db
- **[Fix concat of nullable computed integers under Distinct (#6905) (PR #6916)](https://github.com/linq2db/linq2db/pull/6916)** — concatenating strings with nullable computed integers now works under `Distinct()` on PostgreSQL and DuckDB. Fixes [#6905](https://github.com/linq2db/linq2db/issues/6905). Opened 29 December 2026.
- **[DuckDB: convert numeric parameters for Single and Double columns (PR #6915)](https://github.com/linq2db/linq2db/pull/6915)** — DuckDB queries convert numeric parameters to match `Single` and `Double` columns instead of throwing. Fixes [#6908](https://github.com/linq2db/linq2db/issues/6908). Opened 29 December 2026.

### Npgsql EF Core
- **[Fix ExecuteUpdate setting a JSON property to null (PR #4217)](https://github.com/npgsql/efcore.pg/pull/4217)** — `ExecuteUpdate` can now set a scalar property inside a JSON column to null without a PostgreSQL type error. Fixes [#4209](https://github.com/npgsql/efcore.pg/issues/4209). Opened 29 December 2026.
- **[Fix compiled model generation for default JsonElement sentinel (PR #4216)](https://github.com/npgsql/efcore.pg/pull/4216)** — compiled models with a required `JsonElement` property no longer fail to load because of its default value. Fixes [#4213](https://github.com/npgsql/efcore.pg/issues/4213). Opened 29 December 2026.
- **[Fix Instant.InZone().ToInstant() translation (PR #4215)](https://github.com/npgsql/efcore.pg/pull/4215)** — queries using `Instant.InZone().ToInstant()` now keep the original instant regardless of the database time zone. Fixes [#4146](https://github.com/npgsql/efcore.pg/issues/4146). Opened 29 December 2026.

### protobuf-net
- **[Drop ContractType from SerializerCache.Get's contract type (PR #1447)](https://github.com/protobuf-net/protobuf-net/pull/1447)** — hand-written serializers no longer force the trimmer to keep every member of the contract type. Fixes [#1372](https://github.com/protobuf-net/protobuf-net/issues/1372). Opened 29 December 2026.
- **[Drop nested-type flags from DynamicAccess.ContractType (PR #1446)](https://github.com/protobuf-net/protobuf-net/pull/1446)** — native AOT builds no longer preserve unnecessary nested-type members or warn about nested enums. Fixes [#1381](https://github.com/protobuf-net/protobuf-net/issues/1381). Opened 29 December 2026.

### redis-py
- **[fix: restore RESP2 FT.INFO shape on the default client (PR #4809)](https://github.com/redis/redis-py/pull/4809)** — `ft().info()` on the default client returns the documented RESP2-compatible structure. Fixes [#4806](https://github.com/redis/redis-py/issues/4806). Opened 22 December 2026.
- **[fix: return cluster pipelines from asyncio json() and ts() (PR #4808)](https://github.com/redis/redis-py/pull/4808)** — the asyncio Redis Cluster client can create pipelines for JSON and time series commands. Fixes [#4807](https://github.com/redis/redis-py/issues/4807). Opened 22 December 2026.

## 📬 Submitted, still open

These are submitted pull requests, not merges.

- [Elsa Workflows #9433](https://github.com/elsa-workflows/elsa-core/pull/9433) — assert `OperationCanceledException` in `CallerTokenCancelLeavesLastCommittedState` (fixes [#9418](https://github.com/elsa-workflows/elsa-core/issues/9418))
- [Elsa Workflows #9432](https://github.com/elsa-workflows/elsa-core/pull/9432) — send dispatch notifications from `MassTransitWorkflowDispatcher` (fixes [#8812](https://github.com/elsa-workflows/elsa-core/issues/8812))
- [Elsa Workflows #9428](https://github.com/elsa-workflows/elsa-core/pull/9428) — make EF Core user-task safe search case-insensitive (fixes [#8175](https://github.com/elsa-workflows/elsa-core/issues/8175))
- [Elsa Workflows #9360](https://github.com/elsa-workflows/elsa-core/pull/9360) — keep a shared `"*"` definition published when a tenant publishes its own (fixes [#9339](https://github.com/elsa-workflows/elsa-core/issues/9339))
- [Elsa Workflows #9356](https://github.com/elsa-workflows/elsa-core/pull/9356) — register one Dapper DateTimeOffset handler for every provider (fixes [#8546](https://github.com/elsa-workflows/elsa-core/issues/8546))
- [Avalonia #22770](https://github.com/AvaloniaUI/Avalonia/pull/22770) — `{x:Static}` resolution of internal members (depends on [XamlX #149](https://github.com/kekekeks/XamlX/pull/149))
- [PowerToys #52036](https://github.com/microsoft/PowerToys/pull/52036) — Peek remembers media volume and mute (still a draft)
- [ASP.NET Core #69790](https://github.com/dotnet/aspnetcore/pull/69790) — `{URL}` server variable in IIS URL Rewrite
- [ASP.NET Core #69911](https://github.com/dotnet/aspnetcore/pull/69911) — remove unreachable certificate null check in Kestrel HTTPS middleware
- [Meilisearch .NET #771](https://github.com/meilisearch/meilisearch-dotnet/pull/771) — federated faceting options
- [Meilisearch .NET #770](https://github.com/meilisearch/meilisearch-dotnet/pull/770) — inline dynamic search rule preview
- [hackforla/VRMS #2239](https://github.com/hackforla/VRMS/pull/2239) — Cypress CommonJS config under an ESM root

## 💻 Projects

- **[HookRelay](https://github.com/JohnyKid123/HookRelay)** — reliable webhook and transactional outbox delivery engine in .NET 10 / ASP.NET Core / EF Core with HMAC-SHA256 signing, exponential backoff retries, per-endpoint circuit breaker, Dead-Letter Queue replay, Docker Compose, GitHub Actions CI, and 48 automated unit & integration tests.
- **[QuotaGuard](https://github.com/JohnyKid123/QuotaGuard)** — async API rate limiter and multi-tenant quota engine in Python 3.12 / FastAPI with Token Bucket, Sliding Window and Fixed Window algorithms, atomic Redis Lua scripts, SHA-256 hashed API keys, Prometheus metrics, Docker Compose, GitHub Actions CI, and 36 automated tests (`ruff` + `mypy` clean).
- **[LedgerFlow](https://github.com/JohnyKid123/LedgerFlow)** — event-sourced double-entry ledger and audit engine in .NET 10 / ASP.NET Core / EF Core with optimistic concurrency, integer minor-unit multi-currency safety, idempotent posting, point-in-time balance replay, Docker Compose, GitHub Actions CI, and 45 automated unit & integration tests.
- **[JobPulse](https://github.com/JohnyKid123/JobPulse)** — async distributed Cron and DAG workflow orchestrator in Python 3.12 / FastAPI / SQLAlchemy with topological scheduling, cycle detection, retry backoff, worker lease crash recovery, Prometheus metrics, Docker Compose, GitHub Actions CI, and 30 automated tests (`ruff` + `mypy` clean).
- **[FlagForge](https://github.com/JohnyKid123/FlagForge)** — multi-environment feature flag and progressive rollout engine in .NET 10 / ASP.NET Core / EF Core with deterministic MurmurHash3 bucketing, AND/OR targeting rules, sticky A/B variants, kill switches, ETag caching, SSE live updates, immutable audit log, Docker Compose, GitHub Actions CI, and 77 automated unit & integration tests.
- **[VaultGate](https://github.com/JohnyKid123/VaultGate)** — envelope-encrypted secrets and key rotation service in Python 3.12 / FastAPI / SQLAlchemy with AES-256-GCM (KEK/DEK), versioned secrets & rollback, automated KEK rotation, scoped TTL leases, hash-chained audit verification, Prometheus metrics, Docker Compose, GitHub Actions CI, and 57 automated tests (`ruff` + `mypy` clean).
- **[SagaFlow](https://github.com/JohnyKid123/SagaFlow)** — distributed saga and compensation orchestrator in .NET 10 / ASP.NET Core / EF Core with crash-safe step checkpoints, exponential backoff retries, automatic reverse-order compensation, DLQ manual resume, Docker Compose, GitHub Actions CI, and 88 automated unit & integration tests.
- **[ProbeMesh](https://github.com/JohnyKid123/ProbeMesh)** — async synthetic monitoring, SLO error-budget burn-rate, and incident alerting engine in Python 3.12 / FastAPI / SQLAlchemy with HTTP/TCP/TLS/JSON probes, flapping suppression, HMAC-signed webhook escalations, status page API, Prometheus metrics, Docker Compose, GitHub Actions CI, and 50 automated tests (`ruff` + `mypy` clean).
- **[CacheForge](https://github.com/JohnyKid123/CacheForge)** — multi-tier cache and stampede-protection proxy in .NET 10 / ASP.NET Core with L1 bounded LRU/LFU + L2 SQLite/Redis stores, single-flight request coalescing, stale-while-revalidate, XFetch early expiration, tag-based invalidation with SSE, Prometheus metrics, Docker Compose, GitHub Actions CI, and 82 automated unit & integration tests.
- **[StreamSync](https://github.com/JohnyKid123/StreamSync)** — schema-validated event-streaming ETL and DLQ pipeline engine in Python 3.12 / FastAPI / SQLAlchemy with versioned JSON Schema registry, declarative transforms, idempotent deduplication, checkpointed offsets, DLQ replay, Prometheus metrics, Docker Compose, GitHub Actions CI, and 69 automated tests (`ruff` + `mypy` clean).
- **[VacationManager](https://github.com/JohnyKid123/VacationManagerMain)** — ASP.NET Core / Blazor vacation management app with Entity Framework and SQL. I also merged [PR #1](https://github.com/JohnyKid123/VacationManagerMain/pull/1) to make the project easier to build, test and review.
- **[Dish Discovery](https://github.com/Food-Discovery/Food_Discovery)** — recipe catalog web app (C# / ASP.NET Core), a group project for IT Career.
- **[Blazor AI ChatBot](https://github.com/JohnyKid123/Blazor-AI-ChatBot)** — Blazor chatbot; I merged a change that removed exposed API credentials from tracked files ([PR #1](https://github.com/JohnyKid123/Blazor-AI-ChatBot/pull/1)).

# 📊 GitHub Stats
![](https://github-readme-streak-stats.herokuapp.com/?user=JohnyKid123&theme=radical&hide_border=false)<br/>

<p><img align="centre" src="https://github-readme-stats.vercel.app/api/top-langs?username=johnykid123&show_icons=true&title_color=fd428d&text_color=f7d747&bg_color=141321&locale=en&layout=compact" alt="johnykid123" /></p>

<p>&nbsp;<img align="centre" src="https://github-readme-stats.vercel.app/api?username=johnykid123&show_icons=true&title_color=fd428d&text_color=f7d747&bg_color=141321&locale=en" alt="johnykid123" /></p>

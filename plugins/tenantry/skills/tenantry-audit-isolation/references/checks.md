# Checks

Run each search from the repository root, skipping `bin/`, `obj/` and generated migrations unless a check says
otherwise. `grep -rn --include='*.cs'` is shown; use whatever search tool you have.

## 1. Every context with tenant-owned entities calls `UseTenantry()`

Search: `AddDbContext`, `AddDbContextPool`, `AddDbContextFactory`, `AddPooledDbContextFactory`, `OnConfiguring`,
`new DbContextOptionsBuilder`, `AddDbContextPerTenantDatabase`. The build reports an `AddDbContext`,
`AddDbContextPool`, `AddDbContextFactory` or `AddPooledDbContextFactory`, a provider's shortcut (`AddSqlServer<T>`,
`AddNpgsql<T>`) or .NET Aspire's (`AddNpgsqlDbContext<T>`) without `UseTenantry()` as TNY1004, but not one whose options
are handed to other code. Search for these anyway.

- High: a registration, factory or `OnConfiguring` for a context that has tenant-owned entity types, whose options do
  not call `.UseTenantry()`. Queries are unfiltered and saves unchecked.
- Not a finding: `AddDbContextPerTenantDatabase`, which applies `UseTenantry()` itself; a design-time factory used only
  by `dotnet ef`.
- Medium: `SaveChanges` interceptors added after `UseTenantry()`, which then are not checked (a soft delete that turns
  a delete into an update, say).

## 2. Every tenant's rows are in a tenant-owned type

List every entity type of each context (the `DbSet` properties, `modelBuilder.Entity<...>` calls and
`IEntityTypeConfiguration` classes) and mark each tenant-owned (implements `ITenantEntity<TKey>` or derives from
`TenantEntity<TKey>`) or not.

- High: an unmarked type with a column that names its owner (`TenantId`, `OrganisationId`, `AccountId`,
  `CustomerId`), or an unmarked child of a tenant-owned type (an `OrderLine` with an `OrderId`), that the code queries
  directly (`db.OrderLines`, `db.Set<OrderLine>()`) or that an endpoint can write. Its set returns every tenant's rows.
- Medium: the same type reached only through a filtered parent's navigation today.
- High: a type with a `TenantId` property that does not implement the interface: it looks isolated and is not.
  Not a finding: the tenant registry entity, whose `TenantId` is its own key (it must not be tenant-owned, see below), and
  membership or access tables that say which tenants a user may use and are read with no tenant current.
- High: the tenant registry entity implements `ITenantEntity<TKey>` (no tenant can ever be resolved), or a membership
  table is tenant-owned when the access validator reads it with no tenant current.
- Low: nothing refuses a new type that is neither tenant-owned nor marked as shared. By default Tenantry only logs
  warning 2006, which names each. Suggest the `FindUnisolatedEntityTypes` test from the `tenantry-add-to-existing-app`
  skill, or `OnUnmarkedEntityType = UnmarkedEntityTypeBehavior.Reject`. With `Reject`, every shared type in a context
  that also has tenant-owned types needs `[SharedAcrossTenants]`, the tenant registry included, or the context throws.

## 3. Raw SQL and connections

Search: `SqlQuery`, `SqlQueryRaw`, `ExecuteSql`, `ExecuteSqlRaw`, `ExecuteSqlInterpolated`, `FromSql`,
`GetDbConnection`, `SqlCommand`, `NpgsqlCommand`, `MySqlCommand`, `SqliteCommand`, `.QueryAsync<`, `.ExecuteAsync(`,
`.QueryFirst`, `.QuerySingle` (Dapper).

- High: SQL that reads or changes a tenant-owned table without a `TenantId` predicate bound to the current tenant
  (`ITenantContext<TKey>.RequiredTenant.TenantId`, or `CurrentTenantId`).
- High: a `TenantId` predicate whose value comes from request input (a route value, the body) rather than the current
  tenant.
- Not a finding: `FromSql`, `FromSqlRaw` or `FromSqlInterpolated` on a tenant-owned entity: EF Core applies the tenant
  filter over it.
- Medium: tenant SQL that runs where the tenant may be absent without checking `HasTenant` or reading
  `RequiredTenant`, which throws when no tenant is current.

## 4. `IgnoreQueryFilters()`

Search: `IgnoreQueryFilters`.

- High: used in code a tenant's user can reach (an endpoint without an admin authorization policy), or followed by
  `ExecuteUpdate` or `ExecuteDelete` outside deliberate maintenance code.
- Medium: used where only another filter should be removed; on EF Core 10 or later,
  `IgnoreQueryFilters([TenantryQueryFilters.Tenant])` or naming your own filter is narrower.
- Check shared helpers and repositories that return `IQueryable` with the filters already removed.

## 5. Resolution and access validation

Read the `AddTenantry` call.

- High: `ResolveFromHeader`, `ResolveFromSubdomain`, `ResolveFromHost`, `ResolveFromRouteValue` or a custom resolver
  whose value the caller controls, with no `ValidateTenantAccessByClaim`, `ValidateTenantAccess(...)` or
  `ValidateTenantAccess<T>()`. Any caller can choose any tenant.
- High: `ResolveFromQueryString` outside development.
- High: `ResolveFromClaim` before a header resolver when tokens can lack the claim or carry it more than once, and
  nothing validates the header's tenant: such a token resolves no tenant from the claim, so the caller names one by
  header.
- Medium: `ResolveFromClaim` alone with tokens that list several tenants: those callers get no tenant. Use
  `ResolveFromHeader` with `ValidateTenantAccessByClaim` instead.
- Medium: an access validator that compares a claim with a slug or name rather than the tenant id, or uses
  `HasClaim` on a claim that holds a JSON array.
- High: `ResolveFromPropagationHeader` with an `isTrustedCaller` check that accepts callers outside your services.
- Medium: suspended tenants refused only in an access validator: background work still runs for them. They belong in
  `ValidateTenantActivity`.

## 6. Pipeline order and endpoints

Read `Program.cs` (or `Startup.Configure`).

- High: `UseTenantry()` missing in a web app that resolves tenants (the app does not start, so this usually shows as a
  startup failure), or placed after the endpoints or after middleware that reads tenant data.
- High: claim resolution or claim validation with `UseTenantry()` before `UseAuthentication()`: no user is seen.
- Medium: a custom pipeline with `UseTenantry()` before `UseRouting()`: endpoint metadata is ignored.
- Medium: endpoints that read or write tenant data without `RequireTenant()` or `RequireTenantByDefault()`. They do
  not leak (queries return nothing), but behave as an empty tenant.
- High: `AllowMissingTenant()` on an endpoint that writes tenant data through maintenance code or raw SQL.
- Low: without `UseTenantResolution()`, `UseTenantry()` before `UseAuthorization()` when no authorization policy reads
  the tenant: an anonymous caller gets 403 instead of 401.
- High: SignalR messages that reach other tenants: `Clients.All`, `Clients.Others`, `Clients.Group(name)` with a name that
  does not include the tenant's id, or `Clients.User(id)` where user ids are unique only within a tenant, in a hub or
  through `IHubContext`. The current tenant does not limit who receives a message. The same goes for GraphQL subscription
  topics without the tenant's id ([GraphQL](https://tenantry.dev/docs/core/graphql)).
- Medium: SignalR hubs (`AddSignalR`, `MapHub`) without `options.AddTenantry()` in `AddSignalR(...)` or
  `AddHubOptions<THub>(...)`, or Blazor Server (`AddInteractiveServerComponents()`) without `.AddTenantry()` after it.
  The tenant is checked once, when the connection opens, so a tenant suspended or deleted later keeps working over the
  connections it has open
  ([SignalR and Blazor Server](https://tenantry.dev/docs/core/aspnetcore-integration#signalr-and-blazor-server)).

With `UseTenantResolution()` (authentication settings per tenant, https://tenantry.dev/docs/core/authentication-per-tenant):

- High: `UseAuthorization()`, or middleware of your own that calls `IAuthorizationService`, between
  `UseTenantResolution()` and `UseTenantry()`: authorization sees a tenant the validators have not checked.
  (Tenantry 0.7 and later refuse to start with `UseAuthorization()` there, and log event 1013 for authorization added
  another way.)
- High: a `tenant_id` claim kept from an identity provider that a tenant runs (`Configure<OpenIdConnectOptions>` in
  `ConfigurePerTenant` sets the `Authority`, and no `OnTicketReceived` calls `SetTenantClaim`). That tenant can put any
  tenant in its tokens, and the validator believes it.
- High: auth-time code that trusts the current tenant: `OnTokenValidated`, `OnValidatePrincipal`,
  `OnRefreshingPrincipal` or an `IClaimsTransformation` that grants claims, roles or permissions from the current
  tenant, writes as it, or renews or reissues a cookie with claims taken from it. The tenant is not yet checked then.
- Medium: cookie schemes (Identity's four included) with one cookie name for every tenant whose hosts share cookies:
  a user of one tenant is refused with 403 on every page of another until they sign out. Recommend a cookie name per
  tenant with `Configure<CookieAuthenticationOptions>` in `ConfigurePerTenant`.
- Medium: an `OnSigningOut` handler that treats every sign-out as one the user asked for (it revokes tokens or ends
  other sessions, say): Tenantry signs out every local cookie scheme when it refuses a signed-in user's tenant.
- Medium: cookies issued with no `tenant_id` claim, or no validator that checks it, or the same data protection keys for
  every tenant: a cookie from one tenant decrypts on every other.

## 7. Work outside requests

Search: `BackgroundService`, `IHostedService`, `CreateScope(`, `CreateAsyncScope(`, `MakeCurrent(`,
`MakeNoTenantCurrent(`, `RunInScopeAsync(`, `new TenantDescriptor`, `Task.Run(`, Hangfire, Quartz, MassTransit and
Rebus handlers.

- High: `ITenantScopeFactory.CreateScope(...)` or `ITenantContextSetter.MakeCurrent(...)` given a descriptor built from
  input (`new TenantDescriptor<TKey> { TenantId = message.TenantId }`) instead of one read from the store. They trust the
  descriptor; work that starts from an id must use `RunInScopeAsync`.
- Medium: a hosted service that uses `IServiceProvider.CreateScope()` and then tenant-owned data: no tenant is current,
  so reads return nothing and writes throw.
- Medium: `MakeCurrent` or `CreateScope` called inside an `async` helper that returns the handle or scope: the tenant
  is not current for the caller.
- Medium: a loop over `GetAllTenantsAsync` with `CreateScope` that does not check `ITenantActivity<TKey>` for work that
  should skip suspended tenants.
- High: `CurrentTenant` or a tenant's `DbContext` kept in a singleton field, or a `Task.Run` or queued callback that
  outlives the scope it was started in and uses its services.
- Medium: a hosted service that injects the scoped `ITenantStore<TKey>` instead of `ITenantLookup<TKey>`.

## 8. Write policy

Search: `ConfigureEfCoreIsolation`, `OnMissingTenant`, `MissingTenantBehavior`.

- High: `OnMissingTenant = MissingTenantBehavior.Allow` or `Warn` set for every context in `ConfigureEfCoreIsolation`.
  Only a dedicated maintenance context should relax it, with `UseTenantry(o => ...)`.
- Medium: code that sets `TenantId` from request input. A value naming another tenant is refused, but the code trusts
  input it should not need.

## 9. String tenant ids and the collation

With `string` keys, read the `TenantId` columns' collation (the migrations, `UseCollation`, the database's default)
and how the store lists tenants. On SQL Server and MySQL, warning 2007 (`StringTenantIdCollation`) in the app's logs
names the tenant-owned tables where no collation is set for `TenantId`, its table or the model. Where the app turns it
off with `IgnoreWarnings(TenantryWarnings.StringTenantIdCollation)`, check that the store keeps the ids distinct
under the collation.
Details: https://tenantry.dev/docs/core/efcore-integration#string-tenant-ids-and-the-databases-collation

- High: two tenant ids the collation takes for one another (`acme` and `ACME` under SQL Server's or MySQL's default,
  case-insensitive collation; accents under MySQL's; trailing spaces on SQL Server under any collation). Each tenant's
  queries return the other's rows, and its updates and deletes can change them; Tenantry compares ids exactly and
  cannot see it.
- Medium: nothing guarantees the ids stay distinct under the collation: a store over configuration or another service
  rather than a table keyed by the id in the same database. Not a finding: such a table, `Guid` or `int` keys, or a
  binary collation on `TenantId` (except for SQL Server's trailing spaces). `UseInMemoryStore` refuses ids that differ
  only in case, not ones that differ in accents or trailing spaces.

## 10. Indexes

- Medium: a unique index on a tenant-owned type that does not include `TenantId`: one tenant's value blocks another's
  and reveals that it exists.
- Low: no index leads with `TenantId` on large tenant-owned tables.

## 11. Caches

Search: `IMemoryCache`, `IDistributedCache`, `HybridCache`, `AddOutputCache`, `OutputCache`, `ResponseCaching`.

- High: tenant data cached under a key that does not include the tenant, outside Tenantry's isolation:
  `IMemoryCache` or `IDistributedCache` used directly, `HybridCache` without `IsolateCaches()` (Tenantry.Caching), or
  output caching of tenant responses without `IsolateOutputCache()`.
- Medium: `CacheTenants()` without `ITenantInvalidator<TKey>.InvalidateAsync` where tenants are suspended or renamed, so
  a suspended tenant is served until its entry expires.

## 12. A database per tenant

When `AddDbContextPerTenantDatabase` or `UseConnectionStrings` is used:

- High: a pooled registration (`AddDbContextPool`, `AddPooledDbContextFactory`) that reads the tenant's connection
  string in its options callback: every lease keeps the first tenant's database.
- High: the same context also registered with `AddDbContext`.
- Medium: SQL run directly on `Database.GetDbConnection()` after a tenant switch: the guard cannot see it.

## 13. Tests

- Low, or Medium for an app with many tenant-owned types: no test writes as one tenant and reads as another, or none
  checks that a write naming another tenant is refused.

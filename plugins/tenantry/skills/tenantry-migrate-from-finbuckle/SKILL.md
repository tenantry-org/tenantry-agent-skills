---
name: tenantry-migrate-from-finbuckle
description: Moves an ASP.NET Core and EF Core app from Finbuckle.MultiTenant to Tenantry, keeping its string tenant ids and TenantId columns. Use when a project references Finbuckle.MultiTenant packages and the user wants Tenantry instead.
license: Apache-2.0
compatibility: Finbuckle.MultiTenant 8 to 11 (the code shown is from 10.1.4), and Tenantry 0.8 on .NET 10 or 11.
metadata:
  tenantry-version: "0.8"
---

# Migrate from Finbuckle.MultiTenant to Tenantry

Work through the steps in order, then the checklist. Most of the work is mechanical; the parts that need a decision
are the tenant store, the indexes Finbuckle adjusted, and code that relied on Finbuckle's mismatch and not-set modes.
How each Finbuckle type and method maps is in [references/concept-map.md](references/concept-map.md).

These instructions are for Tenantry 0.8 and later; do not move to 0.7 or earlier, which have isolation gaps that 0.8
fixes (https://github.com/tenantry-org/tenantry-core/blob/master/CHANGELOG.md).

## 0. Inventory

Read the Finbuckle version first (`dotnet list package`). The names below are those of versions 8 to 10. Version 11
renamed many of them and lets ids be of any type: read [references/finbuckle-11.md](references/finbuckle-11.md) before
step 1. Then look at the type of the `TenantId` columns in the migrations or the database: it decides step 2.

List every Finbuckle package, `using` directive and call (`grep -rn "Finbuckle\|MultiTenant" --include='*.cs' .`,
leaving out `bin/`, `obj/` and existing migrations), every context and how it gets its tenant, every entity marked
`[MultiTenant]` or `IsMultiTenant()`, every call to `AdjustKey`, `AdjustIndex`, `AdjustIndexes` or
`AdjustUniqueIndexes`, and every `ConfigurePerTenant` and `WithPerTenantAuthentication`. Write the list down; the
checklist at the end refers to it.

## 1. Swap the packages

```bash
dotnet remove package Finbuckle.MultiTenant.AspNetCore
dotnet remove package Finbuckle.MultiTenant.EntityFrameworkCore
dotnet add package Tenantry.AspNetCore --version 0.8.0
dotnet add package Tenantry.EfCore --version 0.8.0
```

`--version 0.8.0` makes NuGet install 0.8.0 exactly, the lowest version that satisfies it. If the command fails with
NU1102, stop and tell the user. Do not install an older version, and do not remove `--version`. Once it succeeds, update
every Tenantry package to the newest 0.8.x patch: `dotnet list package --outdated --highest-patch` lists it, and
`dotnet add package <name> --version <that patch>` installs it.

Add `Tenantry.Options` for per-tenant options. Remove `Finbuckle.MultiTenant.Identity.EntityFrameworkCore` too if it is
used, and follow https://tenantry.dev/docs/core/aspnetcore-identity.

## 2. Keep the type of the tenant ids

Before version 11, Finbuckle's ids and its `TenantId` columns are strings. In 11 they have the type in
`AddMultiTenant<TTenantInfo, TId>()`: use that type as Tenantry's key everywhere below, in place of `string`. For string
ids, register `AddTenantry<string>` and the columns and data stay
as they are. Changing the key type is a separate change with a data migration; do not combine it with this one.

With `string` ids, the database compares `TenantId` under the column's collation, and SQL Server's and MySQL's
defaults ignore case, so `acme` and `ACME` would be one tenant to the database and two to Tenantry. Each tenant's id
must be unique under that collation: a store keyed by the id, in the same database, guarantees it, and
`UseInMemoryStore` refuses two ids that differ only in case. Finbuckle's EF Core store keys its table by the id, so
it already guarantees this; a configuration or in-memory store of ids that differ only in case must be fixed first.

On SQL Server and MySQL, Tenantry logs warning 2007 (`StringTenantIdCollation`) as it builds the model, naming the
tenant-owned tables where no collation is set for `TenantId`, its table or the model. Once the ids are known to stay
distinct under the collation, `tenant.IgnoreWarnings(TenantryWarnings.StringTenantIdCollation)` turns it off.
Details: https://tenantry.dev/docs/core/efcore-integration#string-tenant-ids-and-the-databases-collation

## 3. Move the tenant type and the store

Your tenant type implements `ITenantDescriptor<string>` (`TenantId`, `Name`). Finbuckle's strategies return an
identifier that the store matches against `Identifier`; in Tenantry the store's `FindByIdentifierAsync` does that.
Tenantry has one store per app.

With Finbuckle's EF Core store, keep its table and its migrations:

1. Keep the class name of the store's context (`TenantStoreDbContext`, or whatever the app called it), so its
   existing migrations and model snapshot still compile, and make it derive from `DbContext`. If you rename it,
   rename it in the `[DbContext(typeof(...))]` attribute of each of its migrations and of its snapshot too.
2. Map your tenant type to Finbuckle's table exactly: table `TenantInfo`, key `Id`, a unique index on `Identifier`,
   and a nullable `Name`.
3. Write the store over it.

The code for all three is in [references/concept-map.md](references/concept-map.md#the-tenant-type-and-store). Its
migration, which checks the mapping, comes in step 5, once the project builds without Finbuckle.

## 4. Register Tenantry and move the middleware

```csharp
builder.Services.AddDbContext<TenantStoreDbContext>(options => options.UseSqlServer(connectionString));   // as before

builder.Services.AddTenantry<string>(tenant => tenant
    .ResolveFromHeader("X-Tenant")              // the header name your clients already send
    .ValidateTenantAccessByClaim("tenant_id")   // the caller's tenant_id claims must name the tenant
    .UseStore<AppTenantStore>()
    .RequireTenantByDefault());

// The app's context, registered through a method the isolation tests call too (below).
builder.Services.AddAppDbContext(options => options.UseSqlServer(connectionString));

var app = builder.Build();

app.UseAuthentication();  // if the app has it
app.UseAuthorization();   // if the app has it
app.UseTenantry();        // where UseMultiTenant() was, but after authentication and authorization
```

`AddAppDbContext` is a method of the app that registers the context with `UseTenantry()`. `Program.cs` and the
isolation tests (checklist item 13) both call it, so the tests check the registration the app runs with:

```csharp
public static class AppDataRegistration
{
    public static IServiceCollection AddAppDbContext(
        this IServiceCollection services, Action<DbContextOptionsBuilder> useDatabase) =>
        services.AddDbContext<AppDbContext>(options =>
        {
            useDatabase(options);
            options.UseTenantry();
        });
}
```

Finbuckle's header strategy did not check that the caller belongs to the tenant it names, and neither does
`ResolveFromHeader` alone: any caller can choose any tenant. Add an access validator. With signed-in users whose
token lists their tenants, that is `ValidateTenantAccessByClaim` with the claim type the token uses; with a membership
table, a validator of your own (https://tenantry.dev/docs/core/access-control). If the app has no authentication yet,
the validator has nothing to check: leave it out, tell the user that callers can choose any tenant, as they could
with Finbuckle, and that authentication and a validator must come before production. Leave the TNY2001 warning the
build then gives in place, rather than suppress it, until the validator is added.

`UseTenantry()` goes after `UseAuthentication()` and, unless an authorization policy reads the tenant, after
`UseAuthorization()`, so an anonymous caller gets 401. With per-tenant authentication (Finbuckle's
`WithPerTenantAuthentication()`), the order changes: see step 6. Finbuckle's header, claim and route names default to
`__tenant__`; pass the names the clients use. Mark endpoints that work without a tenant with `AllowMissingTenant()`.

## 5. Move the EF Core setup

The context becomes a plain `DbContext` registered with `UseTenantry()`: remove the `IMultiTenantDbContext`
interface or Finbuckle base class, the accessor constructor parameter, `TenantInfo`, `TenantMismatchMode`,
`TenantNotSetMode` and the `SaveChanges` overrides that call `EnforceMultiTenant()`. Entities implement
`ITenantEntity<string>` (or derive from `TenantEntity<string>`). Declare the keys and indexes Finbuckle adjusted. A
design-time factory (`IDesignTimeDbContextFactory`) for the context loses its placeholder tenant and calls
`UseTenantry()` on its options. Details: [references/ef-core.md](references/ef-core.md).

Then, with the project building, add a migration for each context and read both:

```bash
dotnet ef migrations add MoveTenantStoreToTenantry --context TenantStoreDbContext
dotnet ef migrations add MoveToTenantry --context AppDbContext
```

Each must have empty `Up` and `Down` methods; only the snapshots change. An operation means a mapping differs from
the database: fix it, remove that migration (`dotnet ef migrations remove --context <context>`) and add it again.
What each kind of operation means is in [references/ef-core.md](references/ef-core.md#the-migration) and
[references/concept-map.md](references/concept-map.md#the-tenant-type-and-store).

## 6. Move per-tenant options and authentication

`services.ConfigurePerTenant<TOptions, TTenantInfo>(...)` becomes
`tenant.ConfigurePerTenant(perTenant => perTenant.Configure<TOptions>((options, t) => ...))` inside `AddTenantry`
(Tenantry.Options). Code that reads per-tenant values through `IOptions<TOptions>` changes to
`IOptionsSnapshot<TOptions>`, or `IOptionsMonitor<TOptions>` in a singleton. Tenantry logs warning 2008
(`OrdinaryOptionsReadAsTenant`) the first time it sees `IOptions<TOptions>` of a per-tenant type read while a tenant is
current, naming the type: each one it names is a read still to change.

`WithPerTenantAuthentication()` becomes `ConfigurePerTenant` on each scheme's options, such as
`Configure<OpenIdConnectOptions>("oidc", (o, t) => o.Authority = ...)`, and the tenant is resolved before
authentication, where `UseMultiTenant()` was:

```csharp
app.UseTenantResolution();
app.UseAuthentication();
app.UseTenantry();
app.UseAuthorization();
```

Only authentication goes between `UseTenantResolution()` and `UseTenantry()`. During authentication the tenant is
current but not yet checked, so auth-time code (`OnValidatePrincipal`, claims transformations) must not grant claims
from it, write as it, or reissue a cookie with claims from it. Finbuckle refused a cookie signed in under another
tenant; to keep that, set the `tenant_id` claim at sign-in with `SetTenantClaim`, which removes any the identity
provider sent, validate it with `ValidateTenantAccessByClaim`, name the cookie per tenant, and give each tenant's cookies
keys of their own. With one cookie name, a request for another tenant now gets `403` on every endpoint there, where
Finbuckle treated the user as signed out; the user stays signed in on their own tenant, and with a `SessionStore`
their session is also removed. With a cookie name per tenant they are anonymous on the other tenant instead, as under
Finbuckle. Sessions signed in
before the change lack the claim, so their users sign in again. The rules, cookie code and events are in the
`tenantry-add-to-existing-app` skill's `references/resolution-and-access.md` and in
https://tenantry.dev/docs/core/authentication-per-tenant.

## 7. Update tests and code that depended on Finbuckle's behaviour

The behaviour that changes is in [references/behaviour-changes.md](references/behaviour-changes.md). The two that break
tests most often: a query with no tenant now returns no rows instead of throwing (as it already did in Finbuckle 11), and a write naming another tenant
always throws.

## Checklist

1. No Finbuckle package or `using` directive is left.
2. Tenantry is registered with the key type the `TenantId` columns already have (`string` before Finbuckle 11).
3. The tenant type implements `ITenantDescriptor<string>`, and the store maps identifiers in `FindByIdentifierAsync`.
4. The resolvers read the header, claim or route value the clients already send.
5. `UseTenantry()` runs after `UseAuthentication()` and `UseAuthorization()`; with per-tenant authentication the order
   is `UseTenantResolution()`, `UseAuthentication()`, `UseTenantry()`, `UseAuthorization()`.
6. Tenant-owned entities implement `ITenantEntity<string>`, and each context is a plain `DbContext` registered with
   `UseTenantry()`.
7. The keys and indexes Finbuckle adjusted are declared, and the new migration has no operations.
8. Code that ignored Finbuckle's named filter names `TenantryQueryFilters.Tenant`.
9. Code that relied on `TenantMismatchMode` or `TenantNotSetMode` uses a maintenance context.
10. Per-tenant options use `ConfigurePerTenant`, and per-tenant sign-in is checked with a tenant claim.
11. Tests that expected an exception without a tenant expect empty results.
12. Both migrations, the store context's and the app context's, have no operations.
13. `dotnet build` and `dotnet test` pass, including both isolation tests from the `tenantry-add-to-existing-app` skill
    (its `references/isolation-test.md` and `references/request-test.md`), written against the migrated app, which
    registers its context through `AddAppDbContext` (step 4).

## Further reading

- The full guide: https://tenantry.dev/docs/core/migrating-from-finbuckle

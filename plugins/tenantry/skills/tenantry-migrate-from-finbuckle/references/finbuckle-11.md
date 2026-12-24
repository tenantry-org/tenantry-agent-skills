# Coming from Finbuckle.MultiTenant 11

Version 11 targets .NET 11 only. The steps of the skill apply, with these names in place of the ones it shows:

| Finbuckle.MultiTenant 11 | Tenantry |
|--------------------------|----------|
| `ITenantInfo<TId>`, `AddMultiTenant<TTenantInfo, TId>()`, `UseMultiTenant<TId>()` | `ITenantDescriptor<TKey>`, `AddTenantry<TKey>(...)`, `UseTenantry()` |
| `ITenantContext<TTenantInfo, TId>`, `HttpContext.GetTenantContext<TTenantInfo, TId>()` | `ITenantContext<TKey>` |
| `BeginTenantScope`, `RunInTenantScopeAsync(tenant, ...)` | `ITenantScopeFactory<TKey>`: `CreateScope(tenant)`, `RunInScopeAsync(tenantId, ...)` |
| `AddMultiTenantDbContext<TContext, TId>()`, `AddPooledMultiTenantDbContext` | `AddDbContext` or `AddDbContextPool`, with `UseTenantry()` on the options |
| Finbuckle's base context class, `IMultiTenantDbContext<TId>`, `IsMultiTenant<TId>()` | A plain `DbContext`, and `ITenantEntity<TKey>` on the entity |
| `TenantManager<TTenantInfo, TId>` | The app's own code over its tenants table, then `ITenantInvalidator<TKey>.InvalidateAsync(id, CancellationToken.None)` ([Managing tenants](https://tenantry.dev/docs/core/tenant-stores#managing-tenants)) |

- Both libraries have an `ITenantContext`. Remove every `using Finbuckle...` directive before changing the code, or a
  file can compile against the wrong one. Never find and replace on that name.
- `default(TId)` (`0`, an empty `Guid`) is no tenant in Finbuckle 11. Check that no tenant and no row uses it, and tell
  the user if one does.
- Queries with no tenant already returned no rows, so tests do not change for that.
- `TenantInfo` can be set once in a Finbuckle scope. In Tenantry a scope can be opened inside another, and disposing it
  gives the outer tenant back.

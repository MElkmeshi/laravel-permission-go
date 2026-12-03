---
title: Basic usage
weight: 1
---

Create roles and permissions before assigning them. A role groups permissions, while a permission describes an action your application checks.

```go
registrar := permission.From(ctx)
role, err := registrar.CreateRole(ctx, "writer", "web")
if err != nil {
    return err
}
edit, err := registrar.CreatePermission(ctx, "edit articles", "web")
if err != nil {
    return err
}
if err := registrar.GivePermissionToRole(ctx, permission.FromModel(role), "web", permission.FromModel(edit)); err != nil {
    return err
}
return permission.AssignRole(ctx, &user, permission.FromModel(role))
```

This snippet belongs in a function returning an error. `user` is your saved application model. The shortcuts and `For` derive its native primary key and morph name. Native morph names default to the singular snake-case type name, so add `func (User) MorphName() string { return "users" }` if existing assignments use `users`. A custom route key never replaces the primary key. Nil and zero-key models return `ErrInvalid`. Persist the model first. Binding a model is not authentication.

Inspect a permission in a function returning `(bool, error)`:

```go
func canEdit(ctx context.Context, user *User) (bool, error) {
    return permission.HasPermissionTo(ctx, user, permission.Name("edit articles"))
}
```

`HasRole(ctx, &user, ref)` checks role membership. `HasPermissionTo` returns `ErrNotFound` for unknown exact permissions. `CheckPermissionTo` returns false for those permissions but still returns I/O errors. `Can` includes the configured `Before` hook for authorization, while `HasPermissionTo` and `CheckPermissionTo` inspect stored grants only. All shortcuts retain guard and request-local team scopes.

The configured default guard applies unless the model implements `PermissionGuard() string`. An explicit argument, as in `permission.For(ctx, &user, "api")`, takes precedence. Custom models use `permission.FromModels[MyRole, MyPermission](ctx).For(&user)`. The explicit registrar `User(Subject{...})` API remains available for external identity integrations.

## Native relationships

Declare fields on the application model, without embedding a base model or a stateful trait:

```go
type User struct {
    ID          int64                   `json:"id"`
    Roles       []permission.Role       `json:"roles,omitzero" model:"morph_to_many,name=model,table=model_has_roles,related_column=role_id"`
    Permissions []permission.Permission `json:"permissions,omitzero" model:"morph_to_many,name=model,table=model_has_permissions,related_column=permission_id"`
}
```

Always constrain native relationship reads to the selected guard and team:

```go
grants, err := permission.For(ctx, &user)
if err != nil {
    return err
}
if err := model.LoadQuery(ctx, &user, "roles", grants.RoleScope(ctx)); err != nil {
    return err
}
if err := model.LoadQuery(ctx, &user, "permissions", grants.DirectPermissionScope(ctx)); err != nil {
    return err
}
roles := user.Roles
permissions := user.Permissions
```

The scopes also preserve your configured role and permission model visibility callbacks. They constrain both the related rows and the assignment pivot, avoiding duplicate results when a global role is assigned in several teams. Use them with `model.Related(...).Scope(...)` or `WithQuery` for models sharing the same guard and team. Match relationship tags and field types to custom tables and models.

Bare `With("roles")` or `Load(..., "permissions")` has no knowledge of the package's guard or team settings and must not be used for authorization. Native relationship fields are snapshots, never lazy-loaded. `HasPermissionTo`, `Can` and the grant collection methods read current scoped database grants instead of trusting previously loaded fields. The `Permissions` relationship contains direct grants only, not inherited grants.

Pass the request or job context to every operation. `CreateRole` and `CreatePermission` return `ErrAlreadyExists` for a duplicate. `FindOrCreateRole` and `FindOrCreatePermission` are useful in seeders.

Use `HasRole`, `HasAnyRole`, `HasAllRoles` and `HasExactRoles` to inspect role membership. Exact checks deduplicate repeated input references. Any-of checks return false for empty input. All-of checks return true for empty input.

`Roles`, `DirectPermissions`, `PermissionsViaRoles` and `AllPermissions` return typed model slices. All permissions are deduplicated by primary key. `RoleNames` and `PermissionNames` return name slices.

`ScopeRole` and `ScopePermission` accept an application's native model builder, morph alias, qualified model key, guard, negative-scope flag and grant references. They return a builder you can order, paginate or filter further. For example:

```go
query, err := registrar.ScopePermission(ctx, model.Query[User](), "users", "id", "web", false, permission.Name("edit articles"))
if err != nil {
    return err
}
users, err := query.Get(ctx)
```

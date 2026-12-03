---
title: Roles and permissions
weight: 2
---

Assign roles to a user and permissions to a role. Users inherit every permission from their assigned roles.

```go
func assignEditors(ctx context.Context, user *User) error {
    grants, err := permission.For(ctx, user)
    if err != nil {
        return err
    }
    return grants.AssignRole(ctx, permission.Name("writer"), permission.Name("editor"))
}
```

Import `context` and `github.com/spatie/laravel-permission-go`. `User` is your saved application model. Use `grants.RemoveRole(ctx, permission.Name("writer"))` to remove one role, or `grants.SyncRoles(ctx, permission.Name("editor"))` to replace the user's roles. Return each operation's error.

Give an existing role a permission through the registrar:

```go
func allowEditing(ctx context.Context) error {
    return permission.From(ctx).GivePermissionToRole(ctx,
        permission.Name("editor"), "web", permission.Name("edit articles"))
}
```

Use `RevokePermissionFromRole` to revoke a grant, or `SyncRolePermissions` to replace the role's permissions. Both take the same role, guard and permission references and return an error.

A sync replaces only the selected subject's assignments in the active guard and team. Calling it with no references clears that set. Every reference is resolved before mutation, and the operation is transactional. Repeated assignment is idempotent.

`RolePermissions` returns the role's configured permission model type. `RoleHasPermission` checks exact or wildcard role grants. `DeleteRole` and `DeletePermission` cascade through their pivot records.

## Assigning models from a role or permission

`AssignRoleToModels`, `RemoveRoleFromModels` and `SyncRoleModels` accept a role reference, guard, explicit model alias and model IDs. The permission equivalents are `AssignPermissionToModels`, `RemovePermissionFromModels` and `SyncPermissionModels`.

`AssignedToRole` and `AssignedToPermission` return direct subject identities in the active team. Load your actual application models using those IDs. Validate their existence before assigning them. Sync affects only that morph alias, guard and team, preserving every other model and team.

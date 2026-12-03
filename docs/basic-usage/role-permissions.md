---
title: Using permissions via roles
weight: 3
---

## Assigning roles

A role can be assigned to any saved user:

```go
func assignWriter(ctx context.Context, user *User) error {
	return permission.AssignRole(ctx, user, permission.Name("writer"))
}
```

A role can be removed from a user, or the user's roles can be synced:

```go
func replaceRoles(ctx context.Context, user *User) error {
	grants, err := permission.For(ctx, user)
	if err != nil {
		return err
	}
	if err := grants.RemoveRole(ctx, permission.Name("writer")); err != nil {
		return err
	}
	return grants.SyncRoles(ctx, permission.Name("editor"))
}
```

## Assigning models to a role

Sometimes it is more convenient to work from the role's side, for example when building an admin screen listing users with a given role. Use `AssignRoleToModels`, `RemoveRoleFromModels` and `SyncRoleModels` with a role reference, guard, model morph name and saved model IDs. The model name is explicit because Go cannot infer your application's user type from the guard.

## Checking roles

You can determine if a user has a certain role:

```go
func isWriter(ctx context.Context, user *User) (bool, error) {
	return permission.HasRole(ctx, user, permission.Name("writer"))
}
```

Use the bound grants' `HasAnyRole`, `HasAllRoles` and `HasExactRoles` methods to check a list of roles. References can be names, IDs or saved role models through `permission.Name`, `permission.ID` and `permission.FromModel`.

## Assigning permissions to roles

A permission can be given to a role:

```go
func allowEditing(ctx context.Context) error {
	return permission.From(ctx).GivePermissionToRole(ctx,
		permission.Name("editor"), "web", permission.Name("edit articles"))
}
```

Use `RoleHasPermission` to check the role's permission, `RevokePermissionFromRole` to revoke it, or `SyncRolePermissions` to revoke and add permissions in one call.

Permissions are inherited from roles automatically.

## What permissions does a role have?

`RolePermissions(ctx, role, guard)` returns the role's permissions as a typed slice.

## Assigning direct permissions to a user

Individual permissions can also be assigned directly to a user. See [direct permissions](direct-permissions.md).

`HasDirectPermission` checks only direct assignments. `HasPermissionTo` also includes permissions inherited through roles. Revoking a direct permission does not remove a permission inherited through a role.

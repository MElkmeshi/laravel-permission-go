---
title: Direct permissions
weight: 2
---

## Best practice

It is better to assign permissions to roles, then assign roles to users. See [roles versus permissions](../best-practices/roles-vs-permissions.md) for a deeper explanation.

If you have a reason to assign individual permissions directly, you can do that too.

## Direct permissions to users

### Giving and revoking direct permissions

```go
func grantEditing(ctx context.Context, user *User) error {
	grants, err := permission.For(ctx, user)
	if err != nil {
		return err
	}
	return grants.GivePermissionTo(ctx, permission.Name("edit articles"))
}
```

Import `context` and `github.com/spatie/laravel-permission-go`. `User` is your saved application model. Use `grants.RevokePermissionTo(ctx, permission.Name("edit articles"))` to revoke a direct grant, or `grants.SyncPermissions(ctx, permission.Name("read articles"))` to replace direct grants. Return each operation's error to the caller.

`HasDirectPermission` inspects direct assignment only. `HasPermissionTo` includes permissions inherited through roles. Removing a direct permission does not remove the same permission inherited from a role.

## Checking direct permissions

Use `Can` for authorization, including super-admin rules:

```go
func canEdit(ctx context.Context, user *User) (bool, error) {
	return permission.Can(ctx, user, permission.Name("edit articles"))
}
```

To inspect stored permissions without a super-admin override:

```go
func hasEditing(ctx context.Context, user *User) (bool, error) {
	return permission.HasPermissionTo(ctx, user, permission.Name("edit articles"))
}

func checkEditing(ctx context.Context, user *User) (bool, error) {
	return permission.CheckPermissionTo(ctx, user, permission.Name("edit articles"))
}
```

`HasPermissionTo` returns `ErrNotFound` for an unknown exact permission. `CheckPermissionTo` returns false instead, but still returns database errors. Use `permission.ID(id)` to check a permission by ID.

The bound grants' `HasAnyPermission` and `HasAllPermissions` check any or all of a list of permissions.

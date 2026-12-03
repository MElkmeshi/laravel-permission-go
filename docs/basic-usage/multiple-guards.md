---
title: Using multiple guards
weight: 9
---

When using multiple guards they act like namespaces for permissions and roles. Every guard has its own set of permissions and roles that can be assigned to its users.

Set `Config.DefaultGuard`, which defaults to `web`, or implement `PermissionGuard() string` on your user model. You can also select a guard explicitly:

```go
func apiPermissions(ctx context.Context, user *User) ([]permission.Permission, error) {
	grants, err := permission.For(ctx, user, "api")
	if err != nil {
		return nil, err
	}
	return grants.AllPermissions(ctx)
}
```

`FromModel` retains the model's guard. Passing an API permission to a web subject returns `ErrGuardMismatch`. Looking up a bare name or ID in another namespace cannot grant access. Authentication guard selection belongs in your subject resolver, separately from this authorization namespace.

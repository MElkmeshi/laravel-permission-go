---
title: Extending
weight: 4
---

## Adding fields to your models

You can add your own migrations to change role and permission tables, just as with any other Laravel model. Define an actual Go struct for each model and persist extra defaults in its creation factory. A description field is not included by default because not every app needs it.

## Replacing role and permission models

Your permission type implements `GrantID() any`, `GrantName() string` and `GrantGuard() string`. Your role type also implements `GrantTeam() string`. Use value structs with native Laravel model conventions, `TableName()` and `db` tags for renamed columns.

Pass `permission.Models[MyRole, MyPermission]` to `permission.WithModels`. Supply its `Roles` and `Permissions` query callbacks and its `CreateRole` and `CreatePermission` factories. Configure table names through `Config.Tables` and custom migrations through `Config.Migrate`.

The role factory has signature `func(context.Context, string, string, string) (MyRole, error)` for name, guard and team. The permission factory has signature `func(context.Context, string, string) (MyPermission, error)`. Each must persist the model and return its assigned key and supplied namespace. Do not return an unpersisted placeholder.

Retrieve the registrar with `permission.FromModels[MyRole, MyPermission](ctx)`. Queries and returned collections use your model types. Query callbacks can apply visibility scopes, and factories can call `model.Create` to dispatch native model events.

`Config.Migrate` replaces the whole package schema. Supply all five tables with matching key types, unique constraints and foreign keys.

Bind application models with `registrar.For(&user)`. It uses their primary key, `MorphName()` and optional `PermissionGuard()` methods. Declare native relationships with your custom role and permission field types, tables and pivot columns. Use the bound user's `RoleScope(ctx)` and `DirectPermissionScope(ctx)` callbacks for scoped native loading.

Configure replacement models before registering the package, rather than registering a second registrar service.

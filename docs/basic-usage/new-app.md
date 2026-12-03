---
title: Starting a new app
weight: 90
---

Start with an official Laravel Go application. Register this package and your database driver, run migrations, then seed permissions describing actions such as `edit articles` and `publish articles`.

Group permissions into roles, assign those roles to saved user models with `permission.AssignRole`, and check permissions in policies. Your user model needs no package-specific embedded struct.

Test an allowed user, an unrelated user and a guest through each protected route. If using teams, repeat the same permission check from a different team.

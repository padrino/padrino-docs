---
chapter: Generators
title: Admin
---

# Admin

Padrino also comes with a built-in admin dashboard. To generate the admin
application in your project:

Options         | Default   | Aliases | Description
--------------- | --------- | ------- | ----------------------------------------------------
admin\_name     | admin     | -a      | allows you to specify the admin app’s name
admin\_model    | "Account" | -m      | specify the name of model for access controlling
root            | .         | -r      | specify the root destination path
skip\_migration | false     | -s      | skip migration generation
renderer        | erb       | -e      | new admins always generate ERB views (`-e haml` and `-e slim` are not supported on new admins)
destroy         | false     | -d      | removes all generated files

```shell
$ padrino g admin
```

This generates the Bootstrap 5.3 admin application (with ERB views, even if the
rest of your project uses Haml or Slim) and mounts it at `/admin`.

To generate admin pages (controller, list, show, form, and bulk delete) for a
model:

```shell
$ padrino g admin_page post
```

Pass `-a <name>` to target an admin generated with a custom name. For more
information, check out the [Admin Guide](/guides/features/padrino-admin "Admin Guide").

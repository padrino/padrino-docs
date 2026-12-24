---
chapter: Features
title: Padrino Admin
---

# Padrino Admin

Padrino comes shipped with a slick and beautiful Admin Interface, with the
following features:

Feature               | Description
--------------------- | ------------------------------------------------------------------------------
**Orm Agnostic**      | Adapters for activerecord, sequel, mongoid
**Authentication**    | User Authentication Support, User Authorization Management
**Template Agnostic** | ERB templates (Haml and Slim admin generation deprecated; ERB-only in 1.0)
**Scaffold**          | You can create a new "admin interface" by providing a single Model
**MultiLanguage**     | 21 localizations: Brazilian Portuguese, Chinese (Simplified and Traditional), Czech, Danish, Dutch, English, French, German, Hungarian, Italian, Japanese, Latvian, Norwegian, Polish, Romanian, Russian, Spanish, Swedish, Turkish and Ukrainian

--------------------------------------------------------------------------------

## Admin Usage

Create a new project:

```shell
$ padrino g project admin-test-sample -d activerecord
$ cd admin-test-sample && bundle install && bundle binstubs --all
```

Create the admin application:

```shell
$ padrino g admin -e erb
```

Then follow the instructions it prints. One of them, `db:seed`, asks for the
email and password (8 characters minimum, 72 bytes maximum) of your first admin
account:

- install the gems it added to your `Gemfile`: `$ bundle install`
- edit your config/database.rb
- create the database: `$ bundle exec rake db:create`
- migrate your database: `$ bundle exec rake db:migrate` (or `$ bundle exec rake mi:create_indexes` with Mongoid)
- seed your database with some data: `$ bundle exec rake db:seed` (in CI or containers without a terminal, set `ADMIN_EMAIL` and `ADMIN_PASSWORD`)

Your admin section is now "setup": you can start padrino `padrino s` and
point your web browser to <http://localhost:3000/admin> and log in with your
admin account credentials.


<img src="https://farm2.staticflickr.com/1720/26277208545_496eb24ac8_z_d.jpg" alt="Screenshot of the Padrino Admin interface">


If you need to create a "scaffold", (basic CRUD actions) create a
_model_, migrate your database, generate your scaffolding folder structure and
views and add those to your admin section by running the following commands:

```shell
$ padrino g model post title:string body:text
$ padrino rake db:migrate
$ padrino g admin_page post
$ padrino s
```

That's it! Browse to <http://localhost:3000/admin> and access your model by
clicking on the newly created tab on your admin navbar: there you can create,
edit, destroy and display your objects.

Note that `padrino-admin` (and the `padrino` gem) no longer loads `padrino-gen`
into your app at runtime. Code that called String inflection methods from
`padrino-gen` (`pluralize`, `underscore`, `camelize`, `classify`, `constantize`)
should call `Padrino::Inflections.pluralize(str)` (and the other
`Padrino::Inflections` methods) or `require 'active_support/core_ext/string/inflections'`;
code using `Padrino::Generators` outside the generators should `require 'padrino-gen'`.

You can find the sample app on [github](https://github.com/padrino/admin-test-sample "github").

--------------------------------------------------------------------------------

## Admin Authentication

Padrino Admin uses a single model Account for managing roles, memberships and
permissions (User Authentication and Authorization).

--------------------------------------------------------------------------------

## Scenario E-commerce (User Authentication)

To use a practical example, let's examine a common e-commerce application
scenario, where we need to limit access to some of our controllers actions;
we can easily accomplish this by editing `app.rb` accordingly:

```ruby
class MyEcommerce < Padrino::Application
  register Padrino::Admin::AccessControl

  enable :sessions
  enable :store_location
  set    :login_page, '/login'

  access_control.roles_for :any do |role|
    role.protect '/customer/orders'
    role.protect '/cart/checkout'
  end
end
```

In the above example we protect paths starting with `/customer/orders`
and `/cart/checkout`. The result will be that an unauthenticated user will
not be able to access those actions: they are redirected to our `:login_page`,
`/login`.

`AccessControl` doesn't add that page, so your app needs its own `/login` route
that checks the visitor's credentials and calls `set_current_account(account)`.
Once logged in, they have access to the two protected pages. A generated admin
comes with its own login page, `/sessions/new`, which asks for an account's email
and password.

Without a `:login_page`, visitors who are not logged in receive `401`, while
logged-in accounts denied by role rules receive `403`. `set_current_account`
renews the session id and rotates the CSRF token whenever the logged-in account
changes (login, logout, or switching accounts), so XHR login/logout flows must
pick up the new `csrf_token` from the response or reload the page. With
`enable :store_location`, `redirect_back_or_default` only redirects back to a
local path on this site (`request.fullpath`), ignoring absolute URLs or
protocol-relative paths.

<img src="https://farm2.staticflickr.com/1714/25674474983_26e311f126_z_d.jpg" alt="Screenshot for the e-commerce authentication example">

--------------------------------------------------------------------------------

## Admin Scenario (User Authorization)
Another common scenario is needing multiple roles with various level of access,
instead of providing all management functionality to all logged in users.

Consider a site where you want to allow unauthenticated users to login, an
**editor** to manage posts and categories, and an **admin** role to manage settings.

The Padrino admin generator will by default create an `Account` model with a
`role` attribute which you can combine with the `project_module` method to
easily manage which functionality is available to your users.

```ruby
class Admin < Padrino::Application
  register Padrino::Admin::AccessControl

  enable :sessions
  disable :store_location
  set :login_page, '/sessions/new'

  access_control.roles_for :any do |role|
    role.protect '/'
    role.allow '/sessions'
  end

  access_control.roles_for :admin do |role|
    role.project_module :settings, '/settings'
  end

  access_control.roles_for :editor do |role|
    role.project_module :posts, '/posts'
    role.project_module :categories, '/categories'
  end
end
```

In the above example, we _protect_ the entire admin section (all paths starting
with "/") with the only exception of `/sessions` and the paths under it,
giving our `unauthenticated` users the possibility to log in by redirecting them
to our login page and asking them to provide their email and password.

If we are logged in as an **admin** (`account.role == 'admin'`) we can open
`/settings`, but not `/posts` or `/categories`, which belong to the editor role.

If we are logged in as an **editor** (`account.role == 'editor'`) we can open
`/posts` and `/categories`, but not `/settings`. Paths that no role lists, such
as a custom page you haven't added to a module, are open to every logged-in
account.

### How paths are matched

`allow`, `protect` and `project_module` are checked against the request path
inside the app, without its mount point (`/posts` for `/admin/posts`):

- The path is percent-decoded first, so `/%70osts` is checked as `/posts`.
- A String given to `allow` (or `project_module`) matches on a path boundary:
  `role.allow '/posts'` covers `/posts`, `/posts/1` and `/posts.json`, but
  not `/posts_admin`. Allow such paths with their own rule.
- `protect` in a `roles_for :any` block applies to visitors who aren't
  logged in; logged-in accounts skip it. A String given to it covers every
  path that starts with it, so `role.protect '/posts'` also protects
  `/posts_admin`. In another role's block, `protect` refuses the path to
  accounts of the other roles, not to visitors or to that role.
- A logged-in account is refused the paths given to other roles, by the same
  plain prefix, unless a `roles_for :any` rule or the account's own role
  allows them: in the example above, an admin can't open `/posts_admin`
  either. To give admins `/posts_admin`, allow it in `roles_for :admin`; an
  allow in `roles_for :any` would also open it to visitors.
- Strings are literal paths. To match a pattern, pass a Regexp; it matches
  from the start of the path, so end it with `\z` to match the whole path:

```ruby
access_control.roles_for :any do |role|
  role.protect '/'
  role.allow '/sessions'
  role.allow %r{\A/posts/\d+\z}
end
```

--------------------------------------------------------------------------------

## Authentication Without the Admin

Any `Padrino::Application` can use Padrino Admin's role rules and helpers
without loading the admin views, locales, or `padrino-helpers` by requiring
`padrino-admin/auth` and registering `Padrino::Auth`. See the
[Authentication Without the Admin](/guides/features/authentication-without-the-admin "Authentication Without the Admin")
guide for a complete walkthrough of session-based login, `current_account_from`,
and subclass rule inheritance.

```ruby
require 'padrino-admin/auth'

class ApiApp < Padrino::Application
  register Padrino::Auth

  access_control.roles_for :any do |role|
    role.protect '/'
    role.allow '/up'
  end

  access_control.roles_for :admin do |role|
    role.allow '/admin/stats'
  end

  # Return nil when the request has no token: calling a finder with nil
  # (such as find_by_token(nil)) could match accounts that have no token.
  current_account_from do
    token = env['HTTP_X_TOKEN']
    Account.find_by_token(token) if token && !token.empty?
  end

  get('/up') { 'OK' }
  get('/items') { "hello #{current_account.email}" }
  get('/admin/stats') { 'admin stats' }
end
```

- Without `current_account_from`, `Padrino::Auth` reads the account from the
  session using `:account_model` (default `'Account'`), just like
  `Padrino::Admin::AccessControl`. If sessions are off and no
  `current_account_from` hook is set, requests are treated as logged out and
  Padrino prints a warning once on the first request.
- Register either `Padrino::Auth` or `Padrino::Admin::AccessControl`, not both
  (registering `AccessControl` after or alongside `Auth` raises
  `Padrino::Auth::Error` at boot). Re-registering the same extension keeps the
  rules already declared; to reset rules, assign
  `self.access_control = Padrino::Auth::Rules.new` (or
  `Padrino::Admin::AccessControl::Base.new` in the admin).
- `Padrino::Admin::AccessControlError` is now an alias for
  `Padrino::Auth::Error`. `Padrino::Auth` shares its namespace with the
  separate `padrino-auth` gem.
- A subclass of an app that registers `Padrino::Auth` or
  `Padrino::Admin::AccessControl` inherits its parent's access rules and
  `current_account_from` hook (evaluated on each request, so rules added to the
  parent later apply too). Rules declared on the subclass add to them and apply
  only to the subclass; to start with a blank rule set in a subclass, assign
  `self.access_control = Padrino::Auth::Rules.new` (or
  `Padrino::Admin::AccessControl::Base.new`). Register the extension in the
  subclass as well if you want it to stay protected while the parent app's file
  fails to reload in development.
- Access control is checked on every route a request is tried on: a route or
  controller `before` filter that rewrites `request.path_info` and calls `pass`
  has the new path checked against the access rules as well, and a protected
  path that no route matches is refused rather than answered with `404`. Allow
  the target path for the relevant roles if you intentionally forward into a
  protected path.

--------------------------------------------------------------------------------

## Custom Admin Pages and Bootstrap

Admins generated with `padrino g admin` use Bootstrap 3.4.1 with jQuery 3.7.1.
With this jQuery, a Bootstrap collapse, tab, modal or carousel link with a bare
`href="#"` raises a JavaScript error and does nothing. Give it a `data-target`
that names its element instead:

```html
<!-- doesn't work with jQuery 3 -->
<a data-toggle="collapse" href="#">Filters</a>
<!-- works -->
<a data-toggle="collapse" href="#" data-target="#filters">Filters</a>
<div id="filters" class="collapse">...</div>
```

--------------------------------------------------------------------------------

## Sharing Sessions Between Mounted Applications

Mounted applications that turn sessions on share one session, because
`config/apps.rb` gives them the same `:session_secret`: a value that one stores
in `session` can be read by the others.

The logged-in account is kept in that session under a key of its own for each
application. To log in once for several applications that register
`Padrino::Admin::AccessControl`, give them the same key with
`set :session_id, "your_session_id"` in each application's `app.rb`.

--------------------------------------------------------------------------------

## Contributing Persistence Adapters

If you are planning to use padrino with an adapter other than the currently
supported ones (activerecord, sequel and mongoid), such as
[ruby-driver](https://github.com/datastax/ruby-driver "ruby-driver"), and you
want to contribute to the project by adding support for it, be sure to check
out the [adding components](/guides/adding-components/overview "adding components")
guide.

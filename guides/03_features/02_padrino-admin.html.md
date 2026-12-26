---
chapter: Features
title: Padrino Admin
---

# Padrino Admin

Padrino comes shipped with a slick and beautiful Admin Interface, with the
following features:

Feature            | Description
------------------ | ------------------------------------------------------------------------------
**Orm Agnostic**   | Adapters for activerecord, sequel, mongoid
**Authentication** | User Authentication Support, User Authorization Management
**ERB Templates**  | Clean ERB views styled with Bootstrap 5.3 (no jQuery), even in Haml or Slim projects
**Scaffold**       | Generate the pages for any model: a list with search and filters, a page for each record, forms, and deleting with a look at what it affects
**Themes**         | Light, dark, or the device's own
**MultiLanguage**  | 21 localizations: Brazilian Portuguese, Chinese (Simplified and Traditional), Czech, Danish, Dutch, English, French, German, Hungarian, Italian, Japanese, Latvian, Norwegian, Polish, Romanian, Russian, Spanish, Swedish, Turkish and Ukrainian

--------------------------------------------------------------------------------

## Admin Usage

Create a new project:

```shell
$ padrino g project admin-test-sample -d activerecord
$ cd admin-test-sample && bundle install && bundle binstubs --all
```

Create the admin application:

```shell
$ padrino g admin
```

New admin views are always generated as ERB templates, even if the rest of your
project uses Haml or Slim. Existing Haml and Slim admin views from earlier
versions keep working at runtime; see
[Upgrading an Existing Admin](/guides/getting-started/upgrading-to-1-0#upgrading-an-existing-admin "Upgrading an Existing Admin")
when you are ready to move an older admin to 1.0.

Then follow the instructions it prints. One of them, `db:seed`, asks for the
email and password (8 characters minimum, 72 bytes maximum) of your first admin
account:

- install the gems it added to your `Gemfile`: `$ bundle install`
- edit your `config/database.rb`
- create the database: `$ bundle exec rake db:create`
- migrate your database: `$ bundle exec rake db:migrate` (or `$ bundle exec rake mi:create_indexes` with Mongoid)
- seed your database with some data: `$ bundle exec rake db:seed` (in CI or containers without a terminal, set `ADMIN_EMAIL` and `ADMIN_PASSWORD`)

Your admin section is now set up: start Padrino with `padrino s`, open
<http://localhost:3000/admin>, and sign in with your admin account.


<img src="/guides/admin-login.png" alt="Padrino Admin login page" width="640" height="480">


After signing in, the dashboard shows the pages your role can open, how many records
each has, and the ones added last.

To add admin pages for a model, create the model, run your migrations, and run
`padrino g admin_page`:

```shell
$ padrino g model post title:string body:text
$ padrino rake db:migrate
$ padrino g admin_page post
$ padrino s
```

Browse to <http://localhost:3000/admin> and open **Posts** in the menu to browse,
create, edit, and delete records. This is the list of a shop's orders:

<img src="/guides/admin-list.png" alt="The list of orders in Padrino Admin, with search, filters and colored states" width="640" height="360">

Note that `padrino-admin` (and the `padrino` gem) no longer loads `padrino-gen`
into your app at runtime. Code that called String inflection methods from
`padrino-gen` (`pluralize`, `underscore`, `camelize`, `classify`, `constantize`)
should call `Padrino::Inflections.pluralize(str)` (and the other
`Padrino::Inflections` methods) or `require 'active_support/core_ext/string/inflections'`;
code using `Padrino::Generators` outside the generators should `require 'padrino-gen'`.

You can find the sample app on [github](https://github.com/padrino/admin-test-sample "github").

--------------------------------------------------------------------------------

## Lists

A generated list has a search box, filters, sortable columns and 25 records on a page.
A few lines in the project decide what it shows. The columns are at the top of
`admin/views/orders/index.erb`; the first one links to the record's page:

```erb
<% columns = [
     :reference,
     :customer_id,
     :status,
     :total,
     :paid,
   ] %>
```

A column can be any method of the model without arguments. A link such as `customer_id`
shows the customer's name.

What people can sort, search and filter by is in the controller:

```ruby
# admin/controllers/orders.rb
get :index do
  @page_title = admin_page_name(:orders)
  @list = admin_list(Order.dataset.order(:reference),
                     sort: %w[reference total],
                     search: %w[reference notes],
                     filter: %w[status paid customer_id],
                     per_page: 50)
  render 'orders/index'
end
```

- The first argument is a query on one table (`Order.dataset` with Sequel, `Order.all`
  with Active Record and Mongoid). Without an order of its own, the newest record comes
  first.
- `filter:` takes enums, yes/no columns and links to other records.
- A condition in the query narrows this list only. To keep records from somebody
  altogether, use the model's default scope, or a role without the page.
- A count stops at `10,000+`, so a large table stays quick to open.

`padrino g admin_page` leaves columns that look like secrets, such as `api_key`, out of
every page, and tells you which ones.

--------------------------------------------------------------------------------

## The Page's Settings

The first line of each controller describes the records to the rest of the admin:

```ruby
# admin/controllers/orders.rb
admin_page 'Order', title: :reference, detail: :status, change: [:status, :paid],
           fields: [:reference, :status, :total, :paid, :notes, :due_on, :customer_id]
```

Setting | What it does
------- | ---------------------------------------------------------------------------------
`title` | The column that names a record in links, menus and messages
`detail` | Shown beside new records on the dashboard. An enum also has its counts there and above the list
`change` | Enums and yes/no columns that people can set for all the selected records at once
`fields` | What a form on this page can save. Anything else that is sent is ignored

--------------------------------------------------------------------------------

## Forms

`admin/views/orders/_form.erb` is the form for a new record and for an existing one.
Take out the fields that people shouldn't change, there and in `fields`. To add one, put
it in both places:

```erb
<div class="mb-3 col-sm-6">
  <%= f.label :gift_note, caption: admin_field_caption(f, :order, :gift_note), class: 'form-label' %>
  <%= f.text_field :gift_note, admin_field_options(f, :gift_note, class: 'form-control') %>
  <%= admin_field_error(f, :gift_note) %>
</div>
```

`admin_field_select(f, :status)` makes the menu for an enum, a yes/no column or a link
to another record. A link to a table with more than 200 records is a box for the id
instead, with the record's name under it.

In a controller of your own, save with `admin_save(@record, params[:order])` and set
what doesn't come from the form before it:

```ruby
post :create do
  @record = Order.new
  @record.account = current_account
  if admin_save(@record, params[:order])
    flash[:success] = admin_saved(@record)
    redirect url(:orders, :index)
  else
    render 'orders/new'
  end
end
```

--------------------------------------------------------------------------------

## Deleting Records

Before anything is deleted, the admin asks, names the records, and lists the records that
belong to them, with their number. Which of those are deleted too is up to your model and the
database:

```ruby
# Active Record
has_many :orders, dependent: :destroy

# Sequel
plugin :association_dependencies
one_to_many :orders
add_association_dependencies orders: :destroy

# A migration: the foreign key deletes them
add_foreign_key :orders, :customers, on_delete: :cascade
```

A model can also refuse, as with `dependent: :restrict_with_error`. Then nothing is deleted,
and the message says why.

People can't delete the account they are signed in with.

--------------------------------------------------------------------------------

## Accounts and Passwords

People change their own name, email and password under **Your account**, in the menu
under their name. A new email or password takes the current password, and a new password
signs out their other browsers.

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
changes (login, logout, or switching accounts), so JavaScript that logs in or out must
pick up the new `csrf_token` from the response or reload the page. With
`enable :store_location`, `redirect_back_or_default` only redirects back to a
local path on this site (`request.fullpath`), ignoring absolute URLs or
protocol-relative paths.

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
  `Padrino::Auth::Error`. The separate `padrino-auth` gem defines a
  `Padrino::Auth` of its own: use one or the other in a project, not both.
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

## Customizing the Admin

The generated files are yours: the pages are ERB in `admin/views`, the menu and page
frame are in `admin/views/layouts/application.erb`, and the look is Bootstrap 5.3 with
a small style sheet of the admin's own. Nothing needs jQuery.

### Colors

Set your own in `public/admin/stylesheets/application.css`, for light and dark:

```css
:root {
  --admin-accent: light-dark(#0f766e, #5eead4);
}
```

People choose light, dark or their device's theme in the menu under their name.

The values of an enum are colored badges. `paid`, `pending` or `failed` have a color
from the start; give your own words one of `success`, `warning`, `danger` or
`secondary` in `admin/app.rb`:

```ruby
set :admin_badges, 'on_hold' => 'warning'
```

### Words

Names of models, columns and enum values come from your locale files, and so do the
admin's own texts, under `padrino.admin`:

```yaml
# app/locale/admin.yml
en:
  models:
    order:
      name:
        one: Purchase
        other: Purchases
      attributes:
        customer_id: Buyer
      values:
        status:
          on_hold: Waiting
  padrino:
    admin:
      save: Save changes
```

### A Page of Your Own

A page needs a controller and a view:

```ruby
# admin/controllers/reports.rb
Shop::Admin.controllers :reports do
  get :index do
    @page_title = 'Reports'
    @total = Order.where(paid: true).sum(:total) || 0
    render 'reports/index'
  end
end
```

```erb
<%# admin/views/reports/index.erb %>
<div class="admin-head"><h1><%= h(@page_title) %></h1></div>
<div class="card card-body">Paid so far: <%= number_to_currency(@total) %></div>
```

A line in `admin/app.rb` puts it in the menu, for that role only:

```ruby
access_control.roles_for :admin do |role|
  role.project_module :reports, '/reports'
  # ...
end
```

### Content Security Policy

The generated pages have no inline scripts or styles, so they work under a strict
policy:

```ruby
# admin/app.rb
before { headers 'Content-Security-Policy' => "default-src 'self'" }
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

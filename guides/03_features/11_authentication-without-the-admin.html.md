---
chapter: Features
title: Authentication Without the Admin
---

# Authentication Without the Admin

`Padrino::Auth` brings Padrino Admin's role-based access control and login
helpers to any `Padrino::Application` without loading the admin views, admin
locales, or `padrino-helpers`.

```ruby
require 'padrino-admin/auth'
```

`padrino-admin/auth` loads only `padrino-core` and `Padrino::Auth`. Add
`gem 'padrino-admin'` to your `Gemfile` if your project does not already bundle
the full `padrino` gem.

For email verification, password reset, "remember me" or two-factor login, use
[Rodauth with Padrino](/guides/advanced-usage/rodauth-with-padrino "Rodauth with Padrino")
instead.

> Note: `Padrino::Auth` shares its namespace with the separate `padrino-auth`
> gem.

## What `register Padrino::Auth` Provides

Registering `Padrino::Auth` in a `Padrino::Application` sets up:

- **Default settings:**
    - `:session_id` defaults to `"_padrino_#{Padrino.env}_#{app.app_name}"`
      (unless already set).
    - `:account_model` defaults to `'Account'` (unless already set; if
      `:admin_model` is set, that takes precedence).
- **Access control rules (`access_control`):** An instance of
  `Padrino::Auth::Rules` with `roles_for`, `roles`, and `allowed?`.
- **Automatic `before` filter:** Runs `login_required` on every route a request
  is tried on.
- **Request helpers (`Padrino::Auth::Helpers`):** `current_account`,
  `set_current_account`, `logged_in?`, `allowed?`, `login_required`,
  `store_location!`, `redirect_back_or_default`, and `access_control`.
- **Pluggable account lookup (`current_account_from`):** Optional block for
  loading the account from headers, tokens, or another store instead of the
  session.

## Minimal Session-Backed App

By default, `Padrino::Auth` reads the logged-in account ID from
`session[settings.session_id]` and calls `Account.find_by_id(id)`. Your account
model must respond to `.find_by_id(id)`, and instances must respond to `#id`
and `#role`. The sample model below uses bcrypt, so add `gem 'bcrypt'` to your
`Gemfile`.

```ruby
# models/account.rb
require 'bcrypt'

class Account
  attr_reader :id, :email, :role, :token

  def initialize(id:, email:, password:, role:, token: nil)
    @id = id
    @email = email
    @password_hash = BCrypt::Password.create(password)
    @role = role
    @token = token
  end

  def has_password?(password)
    @password_hash == password
  end

  ACCOUNTS = [
    new(id: 1, email: 'admin@example.com', password: 'secretpassword', role: 'admin', token: 'tok-admin'),
    new(id: 2, email: 'editor@example.com', password: 'secretpassword', role: 'editor', token: 'tok-editor')
  ]

  def self.find_by_id(id)
    ACCOUNTS.find { |a| a.id.to_s == id.to_s }
  end

  def self.find_by_token(token)
    return nil if token.nil? || token.empty?
    ACCOUNTS.find { |a| Rack::Utils.secure_compare(a.token.to_s, token) }
  end

  def self.authenticate(email, password)
    account = ACCOUNTS.find { |a| a.email.casecmp?(email.to_s) }
    return account if account&.has_password?(password)
    @dummy ||= BCrypt::Password.create('dummy-password')
    @dummy == password unless account
    nil
  end
end
```

Register `Padrino::Auth` in your application, enable sessions, and declare
your role rules. The session secret comes from `SESSION_SECRET` (generate one
with `bundle exec rake secret`), so it never sits in your source:

```ruby
# app/app.rb
require 'padrino-admin/auth'

class WebApp < Padrino::Application
  register Padrino::Auth
  enable :sessions
  set :session_secret, ENV.fetch('SESSION_SECRET')
  enable :protect_from_csrf

  set :login_page, '/login'
  set :store_location, true

  access_control.roles_for :any do |role|
    role.protect '/'
    role.allow '/login'
    role.allow '/up'
  end

  access_control.roles_for :admin do |role|
    role.allow '/settings'
  end

  access_control.roles_for :editor do |role|
    role.allow '/posts'
  end

  get('/up') { 'OK' }
  get('/login') { 'Sign in' }

  post '/login' do
    account = Account.authenticate(params[:email], params[:password])
    if account
      set_current_account(account)
      redirect_back_or_default '/dashboard'
    else
      halt 401, 'Invalid credentials'
    end
  end

  post '/logout' do
    set_current_account(nil)
    redirect '/login'
  end

  get('/dashboard') { "Hello #{current_account.email}" }
  get('/posts') { "Posts for #{current_account.email}" }
  get('/settings') { "Settings for #{current_account.email}" }
end
```

### Login, Logout, and Redirect Helpers

- `set_current_account(account)` writes `account.id` into
  `session[settings.session_id]`. When that changes the signed-in account, it
  also requests a fresh session ID (`request.session_options[:renew] = true`)
  and rotates `session[:csrf]` when present. Pass `nil` to log out and delete
  the account key while keeping other session data.
- With `protect_from_csrf` on, the sign-in and sign-out forms must send the
  CSRF token in an `authenticity_token` field. padrino-helpers' `form_tag` and
  `csrf_token_field` add it; without padrino-helpers, render a hidden
  `authenticity_token` field whose value is
  `Rack::Protection::AuthenticityToken.token(session)`.
- When `set :login_page, '/login'` is configured, denied requests redirect to
  `url(login_page)`. When `:login_page` is not set, denied requests halt with
  `401` for visitors and `403` for logged-in accounts lacking permission.
- When `set :store_location, true` is enabled, `login_required` calls
  `store_location!` to save `request.fullpath` in `session[:return_to]`. After
  login, `redirect_back_or_default('/dashboard')` redirects back only if the
  saved path is a local path on the same site.
- `logged_in?` returns `true` when `current_account` is present.
- `access_control.allowed?(current_account, '/settings')` checks an unmounted
  path inside the app (useful for hiding navigation links).

## Protecting Routes and Roles

`access_control.roles_for` accepts one or more Symbol role names (passing a
non-Symbol or mixing `:any` with other roles raises `Padrino::Auth::Error`):

- `roles_for :any` applies to visitors who are not logged in; logged-in
  accounts skip `:any`'s `protect` rules, while `:any`'s `allow` rules remain
  open to everyone.
- Paths allowed in one named role (such as `:admin`) are denied to logged-in
  accounts of other roles (such as `:editor`) unless also allowed for that role
  or for `:any`.
- Paths not listed by any role (such as `/dashboard` above) are open to any
  logged-in account once `:any` protects `'/'`.
- Paths are checked without the app's mount point, after percent-decoding.
  String `allow` rules match on path boundaries (`'/posts'` allows `'/posts'`,
  `'/posts/1'`, and `'/posts.json'`, not `'/posts_admin'`). String `protect`
  rules match by prefix, and so does the denial that a named role's `allow`
  rule means for other roles: an editor's `allow '/posts'` also keeps an admin
  out of `'/posts_admin'`. Regexp rules match from the start of the path; end
  them with `\z` to match the full path.
- Access rules are checked on every route a request is tried on: if a route or
  controller `before` filter rewrites `request.path_info` and calls `pass`, the
  new path is checked too. A protected path that no route serves is refused
  instead of returning `404`.

## Pluggable Account Lookup with `current_account_from`

For APIs or custom authentication stores, define `current_account_from` instead
of relying on sessions. The block runs in the request context (with access to
`env`, `request`, and `params`), is memoized once per request, and must return
either `nil` or an object that responds to `:role` (otherwise `Padrino::Auth`
raises `Padrino::Auth::Error`):

```ruby
# app/app.rb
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

  # Return nil when the header is missing so finders are never called with nil.
  current_account_from do
    token = env['HTTP_AUTHORIZATION'].to_s[/\ABearer (.+)\z/, 1]
    Account.find_by_token(token) if token
  end

  get('/up') { 'OK' }
  get('/me') { "#{current_account.email} (#{current_account.role})" }
  get('/admin/stats') { 'stats' }
end
```

Because `:login_page` is not set:

- `GET /up` returns `200 OK`.
- `GET /me` without a token returns `401 Unauthorized`.
- `GET /me` with an editor token returns `200 OK`.
- `GET /admin/stats` with an editor token returns `403 Forbidden`.
- `GET /admin/stats` with an admin token returns `200 OK`.

If sessions are off and no `current_account_from` block is defined,
`Padrino::Auth` treats every request as logged out and prints a warning once on
the first request.

## Subclass Apps Inheriting Rules

A subclass of an app that registered `Padrino::Auth` (or
`Padrino::Admin::AccessControl`) inherits its parent's `access_control` rules
and `current_account_from` block. Parent rules are read dynamically on each
request, so rules added to the parent later or after a reload apply to the
subclass as well.

Rules declared on the subclass extend the parent's rules for the subclass only:

```ruby
class SubApiApp < ApiApp
  register Padrino::Auth

  access_control.roles_for :editor do |role|
    role.allow '/reports'
  end

  get('/reports') { "reports for #{current_account.email}" }
end
```

- `SubApiApp` inherits `ApiApp`'s `current_account_from` block and its `:any`
  and `:admin` rules, and adds `/reports` for `:editor`.
- Register `Padrino::Auth` in the subclass as well if you want it to remain
  protected while the parent app's file fails to reload in development.
- To start a subclass with blank rules instead of inheriting the parent's,
  assign `self.access_control = Padrino::Auth::Rules.new` (or
  `Padrino::Admin::AccessControl::Base.new` in an admin subclass).
- If the parent app's `access_control` is `nil`, replaced with another class,
  or altered with `extend` or singleton methods, accessing rules on the
  subclass raises `Padrino::Auth::Error` until the subclass assigns its own.

## Relation to `Padrino::Admin::AccessControl`

`Padrino::Admin::AccessControl` is built on top of `Padrino::Auth`:

- `Padrino::Admin::AccessControl::Base` subclasses `Padrino::Auth::Rules` and
  adds `project_module` / `project_modules` for the admin navigation bar.
- `Padrino::Admin::AccessControl` also registers `Padrino::Admin`, sets
  `:admin_model`, and includes the admin view helpers.
- `Padrino::Admin::AccessControlError` is an alias for `Padrino::Auth::Error`.
- Register either `Padrino::Auth` or `Padrino::Admin::AccessControl`, not both:
  registering `Padrino::Admin::AccessControl` after `Padrino::Auth` raises
  `Padrino::Auth::Error` at boot. Re-registering the same extension (or
  registering `Padrino::Auth` after `Padrino::Admin::AccessControl`) is a no-op
  that keeps the rules already declared. To clear rules, assign
  `self.access_control = Padrino::Auth::Rules.new` (or
  `Padrino::Admin::AccessControl::Base.new` for the admin).

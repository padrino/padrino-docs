---
chapter: Advanced Usage
title: Rodauth with Padrino
---

# Rodauth with Padrino

[Rodauth](https://rodauth.jeremyevans.net) is an authentication framework that
runs as Rack middleware in front of your app. Use it when you need more than
the login and roles of
[`Padrino::Auth`](/guides/features/authentication-without-the-admin "Authentication Without the Admin").

This guide builds an app with sign-up and email verification, login and logout,
password reset by email, "remember me", and two-factor login with an
authenticator app. Rodauth supplies the pages and the emails. Your app supplies
the layout and the database.

## 1. Create the Project

Rodauth talks to the database through Sequel, so start with a Sequel project:

```shell
$ padrino g project shop -d sequel -a sqlite -e erb -t minitest
$ cd shop
```

Add the gems. `bcrypt` hashes passwords, `rotp` and `rqrcode` are for two-factor
login, and `dotenv` loads settings from a `.env` file:

```ruby
# Gemfile
gem 'rodauth', '~> 2.52'
gem 'bcrypt'
gem 'rotp'
gem 'rqrcode'
gem 'dotenv', require: 'dotenv/load'
```

```shell
$ bundle install && bundle binstubs --all
```

Then write the two settings Rodauth needs to `.env`, which the project's
`.gitignore` already leaves out of Git:

```shell
$ echo "APP_URL=http://localhost:3000" >> .env
$ echo "RODAUTH_SECRET=$(bundle exec padrino rake secret | tail -1)" >> .env
```

- `APP_URL` is the address used in email links. By default, Rodauth takes it from
  the request's `Host` header, which lets an attacker make your app email a
  password reset link that points to their own site.
- `RODAUTH_SECRET` signs email links, remember cookies and authenticator keys.
  Keep it out of your source and don't change it: a new secret breaks every
  authenticator app and remember cookie your users have set up.

## 2. Create the Tables

Generate the `Account` model:

```shell
$ bundle exec padrino g model Account email:string
```

Replace the migration it created with the tables Rodauth uses:

```ruby
# db/migrate/001_create_accounts.rb
Sequel.migration do
  up do
    create_table :accounts do
      primary_key :id
      String :email, null: false, unique: true
      Integer :status_id, null: false, default: 1 # 1 unverified, 2 verified, 3 closed
      String :password_hash
    end

    create_table :account_verification_keys do
      foreign_key :id, :accounts, primary_key: true
      String :key, null: false
      DateTime :requested_at, null: false, default: Sequel::CURRENT_TIMESTAMP
      DateTime :email_last_sent, null: false, default: Sequel::CURRENT_TIMESTAMP
    end

    create_table :account_password_reset_keys do
      foreign_key :id, :accounts, primary_key: true
      String :key, null: false
      DateTime :deadline, null: false
      DateTime :email_last_sent, null: false, default: Sequel::CURRENT_TIMESTAMP
    end

    create_table :account_remember_keys do
      foreign_key :id, :accounts, primary_key: true
      String :key, null: false
      DateTime :deadline, null: false
    end

    create_table :account_otp_keys do
      foreign_key :id, :accounts, primary_key: true
      String :key, null: false
      Integer :num_failures, null: false, default: 0
      DateTime :last_use, null: false, default: Sequel::CURRENT_TIMESTAMP
    end

    create_table :account_recovery_codes do
      foreign_key :id, :accounts
      String :code
      primary_key [:id, :code]
    end
  end

  down do
    drop_table :account_recovery_codes, :account_otp_keys, :account_remember_keys,
               :account_password_reset_keys, :account_verification_keys, :accounts
  end
end
```

```shell
$ bundle exec padrino rake sq:migrate
```

## 3. Configure Mail

Rodauth sends its emails with the [Mail](https://github.com/mikel/mail) gem that
Padrino's mailer uses, but not through the app's `:delivery_method` setting. Set
the gem's own defaults. In development, this writes each email to a file in
`tmp/mail`:

```ruby
# config/initializers/mail.rb
require 'mail'

Mail.defaults do
  case Padrino.env
  when :production
    delivery_method :smtp, address: ENV.fetch('SMTP_HOST'), port: 587,
                           user_name: ENV.fetch('SMTP_USER'), password: ENV.fetch('SMTP_PASSWORD')
  when :test
    delivery_method :test
  else
    delivery_method :file, location: Padrino.root('tmp/mail')
  end
end
```

## 4. Configure Rodauth

Rodauth runs inside a small [Roda](https://roda.jeremyevans.net) app. Create it
in `lib/`:

```ruby
# lib/rodauth_app.rb
class RodauthApp < Roda
  # Render Rodauth's pages in the Padrino layout, with Padrino's helpers.
  include Padrino::Helpers
  plugin :render, views: Padrino.root('app/views'), layout: 'layouts/application',
                  engine_opts: { 'erb' => Padrino::Rendering.engine_configurations[:erb] }
  plugin :middleware, forward_response_headers: true

  plugin :rodauth, csrf: false do
    enable :create_account, :verify_account, :login, :logout, :reset_password,
           :remember, :otp, :recovery_codes

    db Sequel::Model.db
    account_password_hash_column :password_hash
    set_deadline_values? true
    hmac_secret ENV.fetch('RODAUTH_SECRET')

    base_url ENV.fetch('APP_URL')
    domain URI(ENV.fetch('APP_URL')).host
    email_from { "Shop <no-reply@#{domain}>" }

    # Padrino checks this token on every POST, before the request gets here.
    csrf_tag { |*| scope.csrf_token_field }

    login_label 'Email'
    password_minimum_length 8

    # After login, go to the page the visitor asked for, or to /account.
    login_redirect '/account'
    login_return_to_requested_location? true
    two_factor_auth_return_to_requested_location? true
    already_logged_in { redirect login_redirect }

    # Give the session a new id at login, for server-side session stores.
    update_session { super(); request.session_options[:renew] = true }

    # Remember me: a checkbox on the login form, for 14 days.
    login_additional_form_tags do
      '<label><input type="checkbox" name="remember" value="1"> Remember me</label>'
    end
    after_login { remember_login if param_or_nil('remember') }
    remember_cookie_options same_site: :lax, secure: Padrino.env == :production

    # Recovery codes come and go with the authenticator app.
    auto_add_recovery_codes? true
    auto_remove_recovery_codes? true
  end

  route do |r|
    env['rodauth'] = rodauth
    rodauth.load_memory
    r.rodauth
  end
end
```

`csrf: false` turns off Rodauth's own CSRF check, because Padrino's
`protect_from_csrf` already covers these forms. Generated projects turn it on in
`config/apps.rb`. Leave it on. For webhooks, leave out their paths with
`set :protect_from_csrf, except: %r{\A/webhooks/}`. Don't use
`allow_disabled_csrf`, which would leave Rodauth's forms unchecked.

Restart the server after you change this file.

## 5. Connect It to the App

Add the middleware to `app/app.rb`, below the `set :sessions` line:

```ruby
# app/app.rb
use RodauthApp
```

Inside the app, Padrino runs its session and CSRF middleware first, so Rodauth
shares the app's session.

Add two helpers:

```ruby
# app/helpers/rodauth_helper.rb
Shop::App.helpers do
  def rodauth
    env['rodauth']
  end

  def current_account
    @current_account ||= Account[rodauth.session_value] if rodauth.authenticated?
  end
end
```

Use `rodauth.authenticated?` to decide what someone may see.
`rodauth.logged_in?` is already true after the password, before the two-factor
code.

Create the layout, `app/views/layouts/application.erb`. Padrino and Rodauth both
render it:

```erb
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>Shop</title>
</head>
<body>
  <nav>
    <% if rodauth.logged_in? %>
      <%= link_to 'Account', '/account' %>
      <%= button_to 'Sign out', rodauth.logout_path, method: :post %>
    <% else %>
      <%= link_to 'Sign in', rodauth.login_path %>
      <%= link_to 'Create an account', rodauth.create_account_path %>
    <% end %>
  </nav>
  <%= flash_tag :notice, :error %>
  <%== yield %>
</body>
</html>
```

The `<%==` matters: Rodauth's pages are plain strings, and `<%= yield %>` would
escape their HTML. Rodauth's pages use this layout outside your app, so some
things don't work in it:

- The app's own helpers, `current_account` included, and `settings`, `params` and
  `partial`.
- Helpers that take a block written with `<% %>`, such as `<% form_tag ... do %>`.
  Write the tag in HTML, with `<%= csrf_token_field %>` inside a form that posts.
- `url(:account, :index)`. Call `Shop::App.url(:account, :index)` instead.

## 6. Protect a Controller

`rodauth.require_account` sends visitors to the login page, and asks for the
two-factor code when the account uses one:

```ruby
# app/controllers/account.rb
Shop::App.controllers :account do
  before { rodauth.require_account }

  get :index do
    render 'account/index'
  end
end
```

```erb
<%# app/views/account/index.erb %>
<h1>Hello <%= current_account.email %></h1>
<p><%= link_to 'Two-factor login', rodauth.two_factor_manage_path %></p>
```

Rodauth returns to `/` after sign-up and password reset, so the app needs a home
page too:

```ruby
# app/controllers/home.rb
Shop::App.controllers do
  get :index do
    render 'home/index'
  end
end
```

```erb
<%# app/views/home/index.erb %>
<h1>Welcome to the shop</h1>
```

The filter covers the routes in its own `controllers` block, so add it to every
block that needs it.

Protect pages in the controller, as above, and not by path in `RodauthApp`.
Padrino's router decodes a path before matching it and Roda doesn't, so
`/%61ccount` would get past a check on `/account`.

## 7. Try It

```shell
$ bundle exec padrino start
```

1. Open `http://localhost:3000/account`. You land on `/login`.
2. Choose **Create an account** and enter your email. The verification email is
   in `tmp/mail`, in a file named after your address. Open its link and choose a
   password. You are signed in.
3. Sign out, then sign in with **Remember me** ticked. Close and reopen the
   browser: you are still signed in.
4. Sign out and follow **Forgot Password?** on the login page. The reset link is
   at the end of the same file. It works once, for one day.
5. Sign in, open **Two-factor login** on the account page, scan the QR code with
   an authenticator app and enter your password and the code. The next login asks
   for a code after the password.
6. Open **Two-factor login** again to see your recovery codes. Each one works
   once in place of a code, for when the phone is lost.

## 8. Go to Production

Set these on the server:

- `SESSION_SECRET` and `RODAUTH_SECRET`, each from its own run of
  `padrino rake secret`.
- `APP_URL`, your site's `https://` address.
- `SMTP_HOST`, `SMTP_USER` and `SMTP_PASSWORD`.

Serve the site over HTTPS. In production the session and remember cookies are
sent over HTTPS only, so nobody can sign in over plain HTTP. Behind a proxy that
handles TLS, have it send `X-Forwarded-Proto: https`.

## Going Further

- **Active Record:** keep your project's ORM and let Rodauth share its
  connection. Add `gem 'sequel'` and `gem 'sequel-activerecord_connection'`, set
  `db Sequel.sqlite(extensions: :activerecord_connection)` (or `Sequel.postgres`)
  in `RodauthApp`, create the same tables in an Active Record migration, and load
  the account with `Account.find_by(id: rodauth.session_value)`.
- **An app mounted at `/shop`:** set `prefix '/shop'`, `default_redirect '/shop'`
  and `login_redirect '/shop/account'` in `RodauthApp`. In the layout, use
  `Shop::App.url(:account, :index)` for the account link. Leave `APP_URL` without
  the path.
- **A project with the Padrino admin:** the admin already has an `Account` model
  and an `accounts` table. Name Rodauth's `User` and `users`, and add
  `accounts_table :users`.
- **Change a page:** Rodauth uses your template when one exists in `app/views`
  under its name, such as `login.erb` or `reset-password-email.erb`. Start from
  the original in the gem's `templates` folder, such as `login.str`, wrap each
  `#{...}` as `<%== "#{...}" %>`, and restart the server. The built-in pages use
  Bootstrap's class names.
- **Sign out everywhere:** enable `:active_sessions`, create its table, and add
  `rodauth.check_active_session` after `rodauth.load_memory`. Without that line,
  the other sessions stay signed in. The choice is on the `/logout` page, so link
  to it instead of posting straight to it.
- **Change the email address:** enable `:change_login` together with
  `:verify_login_change`, and create the table for the second one. Without it,
  people can switch to an address that isn't theirs.
- **More features:** `:lockout` stops password guessing, and `:change_password`
  and `:close_account` let people manage the account. The
  [Rodauth documentation](https://rodauth.jeremyevans.net/documentation.html)
  lists each feature's settings and tables.

---
chapter: Advanced Usage
title: Padrino and OmniAuth Overview
---

# Padrino and OmniAuth Overview

This guide shows how to combine Padrino's access control (`Padrino::Auth` or
`Padrino::Admin::AccessControl`, described in the
[Padrino Admin](/guides/features/padrino-admin "Padrino Admin") guide; see
[Authentication Without the Admin](/guides/features/authentication-without-the-admin "Authentication Without the Admin")
for using it on its own) with [OmniAuth 2](https://github.com/omniauth/omniauth) Rack middleware.

To sign people in with an email and password instead, with password reset and
two-factor login, see
[Rodauth with Padrino](/guides/advanced-usage/rodauth-with-padrino "Rodauth with Padrino").

## 1. Create the Project and Account Model

Start by creating a project with Active Record and ERB:

```shell
$ padrino g project foo --orm activerecord --tiny --renderer erb -t minitest
$ cd foo
```

Add `omniauth` and a provider gem (such as `omniauth-github`) to your `Gemfile`:

```ruby
# Gemfile
gem 'omniauth', '~> 2.2'
gem 'omniauth-github', '~> 2.0'
```

Install the bundle, generate the `Account` model, and run the migration:

```shell
$ bundle install && bundle binstubs --all
$ bundle exec padrino g model Account name:string email:string role:string uid:string provider:string
$ bundle exec padrino rake ar:create ar:migrate
```

Add a helper on `models/account.rb` to create an account from the OmniAuth auth
hash:

```ruby
# models/account.rb
class Account < ActiveRecord::Base
  def self.create_with_omniauth(auth)
    create! do |account|
      account.provider = auth['provider']
      account.uid      = auth['uid'].to_s
      account.name     = auth.dig('info', 'name')
      account.email    = auth.dig('info', 'email')
      account.role     = 'users'
    end
  end
end
```

## 2. Configure OmniAuth 2 and Access Control

OmniAuth 2 accepts only `POST` requests on its request phase (`/auth/:provider`)
and validates the CSRF token using `OmniAuth::AuthenticityTokenProtection`,
which subclasses `Rack::Protection::AuthenticityToken`.

You do **not** need `omniauth-rails_csrf_protection` (that gem is Rails-only
and depends on ActionPack). Padrino's built-in `protect_from_csrf` uses the
same `session[:csrf]` token and `authenticity_token` form field that OmniAuth 2
expects, and `form_tag` / `button_to` include that token automatically.

Configure `OmniAuth::Builder`, sessions and access rules in `app/app.rb`:

```ruby
# app/app.rb
OmniAuth.config.allowed_hosts = ['localhost', '127.0.0.1']

module Foo
  class App < Padrino::Application
    use ConnectionPoolManagement
    register Padrino::Mailer
    register Padrino::Helpers
    register Padrino::Auth

    # As generated. CSRF protection is already on outside the test environment
    # (config/apps.rb sets protect_from_csrf).
    set :sessions, same_site: :lax, secure: Padrino.env == :production

    use OmniAuth::Builder do
      provider :developer if Padrino.env == :development
      provider :github, ENV['GITHUB_KEY'], ENV['GITHUB_SECRET']
    end

    set :login_page, '/'

    access_control.roles_for :any do |role|
      role.protect '/profile'
      role.protect '/admin'
    end

    access_control.roles_for :users do |role|
      role.allow '/profile'
    end
  end
end
```

Notes on middleware placement and host configuration:

- **Allowed hosts:** OmniAuth 2.2+ warns when building callback URLs from the
  request's `Host` header unless `OmniAuth.config.allowed_hosts` (or
  `OmniAuth.config.full_host = 'https://example.com'` in production) is set.
  `allowed_hosts` also limits sign-in to the hosts it lists: a request for any
  other host fails with `invalid_host`, so list your production host there or
  set `full_host`.
- **Sessions before OmniAuth:** inside the app, Padrino puts its session and
  CSRF middleware before anything added with `use`, so `env['rack.session']` is
  available for OmniAuth's CSRF and OAuth `state` checks. In a multi-app project where you mount
  `Padrino.use OmniAuth::Builder` in `config/boot.rb`, make sure a Rack session
  middleware is mounted above it.
- **Callbacks:** GitHub redirects back with `GET /auth/github/callback`, and
  the `:developer` strategy's form submits with `GET` to
  `/auth/developer/callback`, so neither needs a CSRF exemption. A provider
  that posts its callback from another site needs an `except:` entry for that
  path in `protect_from_csrf`.

## 3. Add Login Buttons, Callback, and Logout Routes

In `app/controllers.rb`, use `button_to` (or `form_tag(..., method: :post)`) so
the browser submits a `POST` request carrying the `authenticity_token` hidden
input:

```ruby
# app/controllers.rb
Foo::App.controllers do
  get :index do
    <<~HTML
      #{button_to 'Sign in with GitHub', '/auth/github', method: :post}
      #{button_to('Sign in with Developer', '/auth/developer', method: :post) if Padrino.env == :development}
    HTML
  end

  get :profile do
    content_type :text
    "Signed in as #{current_account.name} <#{current_account.email}> (#{current_account.provider}:#{current_account.uid})"
  end

  post :logout do
    set_current_account(nil)
    redirect url(:index)
  end

  get :auth_callback, map: '/auth/:provider/callback' do
    auth = request.env['omniauth.auth']
    halt 404 unless auth
    account = Account.find_by(provider: auth['provider'], uid: auth['uid'].to_s) ||
              Account.create_with_omniauth(auth)
    set_current_account(account)
    redirect url(:profile)
  end

  # OmniAuth sends a failed or cancelled sign-in here (outside development, where it raises).
  get :auth_failure, map: '/auth/failure' do
    redirect url(:index)
  end
end
```

If you render an ERB or Haml template, write the same `button_to` or `form_tag`
helper in the view:

```erb
<%= button_to 'Sign in with GitHub', '/auth/github', method: :post %>
```

```haml
= button_to 'Sign in with GitHub', '/auth/github', method: :post
```

Avoid `link_to 'Sign in with GitHub', '/auth/github'`: OmniAuth 2 rejects `GET`
requests to `/auth/:provider` with `404`. Likewise, use `POST` (for example
`button_to 'Sign out', url(:logout), method: :post`) for logging out so logout
is protected against CSRF.

## 4. Run and Verify

Start the server with your GitHub OAuth credentials (or try the `:developer`
strategy locally in development):

```shell
$ GITHUB_KEY=your_client_id GITHUB_SECRET=your_client_secret bundle exec padrino start
```

1. Visiting `http://localhost:3000/profile` while signed out redirects to `/`
   (`login_page`).
2. Clicking **Sign in with GitHub** sends `POST /auth/github` with
   `authenticity_token` and redirects to GitHub's authorization page. A `GET`
   request to `/auth/github` returns `404`, and a `POST` without a valid
   `authenticity_token` returns `403`.
3. In development, clicking **Sign in with Developer** opens OmniAuth's
   developer form, submits to `/auth/developer/callback`, creates the `Account`
   record, signs you in with `set_current_account`, and redirects to
   `/profile`.
4. Posting to `/logout` clears the session account and redirects back to `/`.

---
chapter: Controllers
title: CSRF Protection
---

# CSRF Protection

Cross-site request forgery (CSRF) protection stops other sites from submitting
forms to your app on behalf of a logged-in user. Padrino adds
`Rack::Protection::AuthenticityToken` to an app when `protect_from_csrf` is on.
Every request that is not a GET, HEAD, OPTIONS or TRACE must then carry a token
that matches the one stored in the session, or it is rejected with
`403 Forbidden`.

## Turning it on

Protection is off in a bare `Padrino::Application`. New projects turn it on for
every app in `config/apps.rb`:

```ruby
Padrino.configure_apps do
  set :session_secret, ENV.fetch('SESSION_SECRET') { '...' }
  set :protection, except: :path_traversal
  set :protect_from_csrf, Padrino.env != :test
end
```

You can also set it per app:

```ruby
module Demo
  class App < Padrino::Application
    enable :sessions
    enable :protect_from_csrf
  end
end
```

The token lives in the session, so CSRF protection needs sessions. Generated
apps turn them on with
`set :sessions, same_site: :lax, secure: Padrino.env == :production`. If
sessions are off, Padrino prints a warning and every request, GETs included, is
rejected with `403 Forbidden`.

Conversely, an app that enables `sessions` without setting `protect_from_csrf`
prints a deprecation warning once when its middleware is first built: in
Padrino 1.0, CSRF protection will be on whenever sessions are enabled. Set
`enable :protect_from_csrf` to turn it on now, or `disable :protect_from_csrf`
(in the app or `Padrino.configure_apps`) to keep it off and silence the
warning.

To use another session store, pass it to the `sessions` setting so that Padrino
adds it before the CSRF check:

```ruby
set :sessions, use: Rack::Session::Pool, config: { same_site: :lax, expire_after: 2592000 }
```

Middleware added with `use` inside the app runs after the CSRF check, so every
request is rejected. If you add the session middleware outside Padrino, in
`config.ru`, silence the warning in `config/boot.rb`:

```ruby
Padrino::IGNORE_CSRF_SETUP_WARNING = true
```

## Forms

The form helpers add the token for you. `form_tag`, `form_for` and `button_to`
render a hidden `authenticity_token` field in every form that does not use the
GET method:

```erb
<% form_tag '/register' do %>
  <%= text_field_tag :email %>
  <%= submit_tag 'Sign up' %>
<% end %>
```

```html
<form action="/register" accept-charset="UTF-8" method="post">
  <input type="hidden" name="authenticity_token" value="..." />
  ...
</form>
```

Use `button_to` for links that change data, such as a delete link. It renders a
small form with the token.

To leave the token out of one form, pass `protect_from_csrf: false`:

```erb
<% form_tag '/search', protect_from_csrf: false do %>
```

If you write a form by hand, add the field with `csrf_token_field`.

## JavaScript requests

Put the token in your layout with `csrf_meta_tags`:

```erb
<head>
  <%= csrf_meta_tags %>
</head>
```

It renders `csrf-param` and `csrf-token` meta tags. Send the token back in the
`X-CSRF-Token` header:

```javascript
const token = document.querySelector('meta[name="csrf-token"]').content
fetch('/items', { method: 'POST', headers: { 'X-CSRF-Token': token } })
```

## Skipping routes

To skip the check for some paths, such as a webhook, pass `except`. It takes a
string, a regular expression, an array of them, or a proc that receives the Rack
env. Paths are matched inside the app, without its mount point:

```ruby
set :protect_from_csrf, except: %r{\A/webhooks/}
```

To opt out route by route, enable `allow_disabled_csrf` and pass
`csrf_protection: false` to the route:

```ruby
enable :allow_disabled_csrf

post :callback, csrf_protection: false do
  # no token needed
end
```

Without `allow_disabled_csrf`, `csrf_protection: false` has no effect.

With `allow_disabled_csrf` (or `report_csrf_failure`, which does the same), the
middleware only flags a failed check and each route rejects it with a 403. The
response body is `Forbidden`, or the `message` you set:

```ruby
set :protect_from_csrf, message: 'Invalid form token'
enable :allow_disabled_csrf
```

Set these before your routes are defined, for example in `app/app.rb` or
`config/apps.rb`. Routes defined before `allow_disabled_csrf` is enabled are
not checked at all.

A hash value for `protect_from_csrf` turns protection on in every environment,
replacing the generated `Padrino.env != :test`. To keep tests free of tokens,
choose the value by environment:

```ruby
set :protect_from_csrf, Padrino.env == :test ? false : { except: %r{\A/webhooks/} }
```

## Testing

The generated `config/apps.rb` turns protection off in the test environment, so
test requests don't need a token and forms are rendered without the hidden
field.

The app reads `protect_from_csrf` when it builds its middleware, on its first
request, so turning it on inside one test does nothing if an earlier test has
already made a request. To test the protection itself, turn it on before the
app is loaded and run those tests in their own process. For example, use
`set :protect_from_csrf, Padrino.env != :test || ENV['CSRF'] == '1'` in
`config/apps.rb`, and run the CSRF tests with `CSRF=1`. Get the form, then post
the `authenticity_token` back with the session cookie.

`rake test` loads every test file, so skip the CSRF tests when `CSRF` isn't set:

```ruby
before { skip 'run with CSRF=1' unless ENV['CSRF'] == '1' }
```

Run them on their own, since `CSRF=1` turns protection on for every test in the
process:

```bash
$ CSRF=1 bundle exec ruby -Itest test/app/csrf_test.rb
```

## Host authorization

Sinatra 4.1+ includes `Rack::Protection::HostAuthorization` to reject requests
whose `Host`, `X-Forwarded-Host` or `Forwarded` header is not on an allowed
list. In a bare Sinatra app, that check is enabled by default in development
(allowing only `localhost`, `.localhost`, `.test` and IP addresses) and off in
production and test.

In Padrino, the check is applied only when `host_authorization` is explicitly
set to a Hash—on the app class, on a `Padrino::Application` it inherits from,
or in `Padrino.configure_apps`. Apps that do not set `host_authorization` answer
any host in every environment, including both development and production.

To restrict which hosts an app accepts, set `host_authorization` with
`permitted_hosts:` (for example, in `config/apps.rb` or in a specific app):

```ruby
class MyApp < Padrino::Application
  set :host_authorization, { permitted_hosts: ['example.com', '.example.org'] }

  get '/' do
    'ok'
  end
end
```

Or configure it for every app in `config/apps.rb`, scoped to production if you
want any host allowed in development and test:

```ruby
Padrino.configure_apps do
  configure :production do
    set :host_authorization, { permitted_hosts: ['example.com', '.example.org'] }
  end
end
```

- A string without a leading dot (`'example.com'`) matches that exact hostname
  (case-insensitively).
- A string with a leading dot (`'.example.org'`) matches that domain and any of
  its subdomains (`example.org` and `sub.example.org`).
- An `IPAddr` value matches a specific IP address or CIDR range.
- A request with an unrecognized host is rejected with `403 Forbidden`,
  `Content-Type: text/plain`, and the body `Host not permitted`.
- Setting `disable :host_authorization` (or any non-Hash value) leaves host
  authorization off.

## Protection defaults

Every `Padrino::Application` and generated `config/apps.rb` defaults to:

```ruby
set :protection, except: :path_traversal
```

This keeps Sinatra's default `Rack::Protection` middlewares active while
excluding `Rack::Protection::PathTraversal`.

`Rack::Protection::PathTraversal` decodes `%2F` into `/` (and collapses `..`) in
`PATH_INFO` before routing. With it enabled, a route parameter carrying an
encoded slash—such as `GET /files/a%2Fb` for `get '/files/:name'`—becomes
`/files/a/b` and stops matching that route (returning `404`). With Padrino's
default `except: :path_traversal`, the route matches and receives
`params[:name] == 'a/b'` (decoded once, matching Sinatra 4, so
`GET /files/a%252Fb` receives `'a%2Fb'`):

```ruby
class FilesApp < Padrino::Application
  get '/files/:name' do
    params[:name]
  end
end
```

Static files remain protected without `Rack::Protection::PathTraversal`:
Padrino serves static files only from inside `public_folder` (or the shared
`public/` folder for an app mounted under a sub-path) and refuses paths that
escape it (such as `/../secret.txt` or `/..%2Fsecret.txt`, which return
`404`).

Because route parameters can still contain `..` or `/` segments, any route that
builds a filesystem path from `params` must expand it and verify it stays inside
a fixed base directory before reading or writing:

```ruby
class DownloadsApp < Padrino::Application
  get '/download/:name' do
    base = File.expand_path(settings.uploads_dir)
    path = File.expand_path(params[:name], base)
    halt 403, 'Forbidden' unless path.start_with?("#{base}/") && File.file?(path)

    send_file path, disposition: :attachment
  end
end
```

If your app does not pass encoded slashes in single route parameters and you
want `Rack::Protection::PathTraversal` enabled, set `:protection` to `true` (in
the app, or in `config/apps.rb` in place of `set :protection, except: :path_traversal`):

```ruby
class StrictApp < Padrino::Application
  set :protection, true

  get '/files/:name' do
    params[:name]
  end
end
```

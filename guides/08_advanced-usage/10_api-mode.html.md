---
chapter: Advanced Usage
title: API Mode
---

# API Mode

Pass `--api` to `padrino g project` to generate a minimal project for JSON or
HTTP APIs without views, helpers, mailers, sessions, or CSRF protection enabled
by default:

```shell
$ padrino g project my_api --api
$ cd my_api
$ bundle install && bundle binstubs --all
```

You can combine `--api` with an ORM, a test framework, a mock library, or a
server option:

```shell
$ padrino g project my_api --api -d sequel -t minitest --server=puma
```

## What `--api` Changes

Compared with a full Padrino project, `--api` produces a smaller stack:

- **Minimal `Gemfile`:** Lists `padrino-core` and `padrino-gen` instead of the
  full `padrino` metagem (so `padrino-helpers`, `padrino-mailer`,
  `padrino-cache`, and `padrino-admin` are not bundled unless you add them).
- **No sessions or CSRF by default:** In `config/apps.rb`, `enable :sessions`
  is commented out and `set :protect_from_csrf` is wired to
  `proc { sessions? && Padrino.env != :test }`. While sessions stay off, CSRF
  protection stays off too; if you later enable sessions, CSRF protection turns
  on automatically outside the `test` environment.
- **Minimal app class:** `app/app.rb` does not register `Padrino::Mailer` or
  `Padrino::Helpers`. It includes the `GET /up` health check route.
- **Recorded in `.components`:** The generator writes `:api: true` to
  `.components` so later generator commands know the project is in API mode.

## How Generators Behave in API Mode

Padrino's generators enforce API mode (later commands read `:api: true` from
`.components`):

- `padrino g app v2` generates an API sub-application (no `Padrino::Mailer` or
  `Padrino::Helpers` registration, and `protect_from_csrf` tied to `sessions?`).
- `padrino g project my_api --api -e erb` (or any renderer other than `none`)
  stops with an error before writing files.
- `padrino g component -e haml` stops with an error in an API project. Script
  and stylesheet components still apply if you request them.
- `padrino g admin` stops with an error because the admin requires sessions,
  views, and `padrino-helpers`.
- `padrino g mailer` stops until both `padrino-mailer` and `padrino-helpers`
  are added to the `Gemfile` (after which you also add `register Padrino::Mailer`
  to the app).

### Switching to a Full Project Later

If an API project later needs views, mailers, or an admin panel:

1. Change `:api: true` to `:api: false` in `.components`.
2. Add the gems you need to the `Gemfile` and run `bundle install`:
    - `padrino-helpers` for views
    - `padrino-helpers` and `padrino-mailer` for mailers
    - `padrino-helpers`, `padrino-mailer`, and `padrino-admin` for the admin
3. Register the extensions you added in each existing app (`register Padrino::Helpers`
   and, if bundled, `register Padrino::Mailer`). Apps generated afterwards
   register them automatically.
4. Enable sessions in each existing app that needs them, for logins or flash
   messages for example. This also turns on CSRF protection:
   `set :sessions, same_site: :lax, secure: Padrino.env == :production`.

## Minimal JSON API Walkthrough

Start by configuring JSON error handlers in `app/app.rb` so unmatched paths and
server errors return JSON instead of HTML (in development, Padrino shows the
backtrace for a server error instead):

```ruby
# app/app.rb
require 'json'

module MyApi
  class App < Padrino::Application
    set :protect_from_csrf, proc { sessions? && Padrino.env != :test }

    get '/up' do
      request.session_options[:skip] = true
      content_type :text
      'OK'
    end

    error 404 do
      content_type :json
      { error: 'Not found' }.to_json
    end

    error 500 do
      content_type :json
      { error: 'Internal server error' }.to_json
    end
  end
end
```

Next, add a controller with `provides :json`, route `params:` whitelisting, and
explicit HTTP status codes:

```ruby
# app/controllers/notes.rb
MyApi::App.controllers :notes, provides: :json do
  NOTES = [
    { id: 1, title: 'First note', body: 'Hello from Padrino API mode' }
  ]

  get :index do
    { notes: NOTES }.to_json
  end

  get :show, map: '/notes/:id' do
    note = NOTES.find { |n| n[:id] == params[:id].to_i }
    halt 404 unless note
    note.to_json
  end

  post :create, map: '/notes', params: [:title, :body] do
    payload =
      if request.media_type == 'application/json'
        JSON.parse(request.body.read)
      else
        params
      end
    halt 400, { error: 'Invalid JSON' }.to_json unless payload.is_a?(Hash)
    title = payload['title'].to_s.strip
    halt 422, { error: 'title is required' }.to_json if title.empty?

    note = { id: NOTES.size + 1, title: title, body: payload['body'].to_s }
    NOTES << note
    status 201
    note.to_json
  rescue JSON::ParserError
    halt 400, { error: 'Invalid JSON' }.to_json
  end
end
```

Start the server:

```shell
$ bundle exec padrino start -h 127.0.0.1 -p 3000
```

Test the endpoints with `curl`:

```shell
$ curl -sS -i -H "Accept: application/json" http://127.0.0.1:3000/notes
HTTP/1.1 200 OK
content-type: application/json

{"notes":[{"id":1,"title":"First note","body":"Hello from Padrino API mode"}]}

$ curl -sS -i -H "Accept: application/json" http://127.0.0.1:3000/notes/1
HTTP/1.1 200 OK
content-type: application/json

{"id":1,"title":"First note","body":"Hello from Padrino API mode"}

$ curl -sS -i -H "Accept: application/json" http://127.0.0.1:3000/notes/999
HTTP/1.1 404 Not Found
content-type: application/json

{"error":"Not found"}

$ curl -sS -i -X POST \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"title":"Second","body":"Created via curl"}' \
  http://127.0.0.1:3000/notes
HTTP/1.1 201 Created
content-type: application/json

{"id":2,"title":"Second","body":"Created via curl"}

$ curl -sS -i -X POST \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"title":""}' \
  http://127.0.0.1:3000/notes
HTTP/1.1 422 Unprocessable Content
content-type: application/json

{"error":"title is required"}
```

When a client sends form-encoded parameters (`-d 'title=Third&body=From+form'`),
the route's `params: [:title, :body]` option drops any unlisted keys. See
[Params Whitelisting](/guides/controllers/params-whitelisting "Params Whitelisting")
and [Provides Formats](/guides/controllers/provides-formats "Provides Formats")
for more detail.

## Bearer-Token Authentication (Core-Only)

For simple token-authenticated endpoints without adding extra gems, check the
`Authorization` header in a `before` filter with `Rack::Utils.secure_compare`
and return `401` with a `WWW-Authenticate` header on failure:

```ruby
# app/controllers/secrets.rb
MyApi::App.controllers :secrets, provides: :json do
  before do
    expected = ENV['API_TOKEN'].to_s
    auth = request.env['HTTP_AUTHORIZATION'].to_s
    token = auth[/\ABearer (.+)\z/i, 1].to_s

    if expected.empty? || !Rack::Utils.secure_compare(token, expected)
      content_type :json
      headers 'WWW-Authenticate' => 'Bearer realm="API"'
      halt 401, { error: 'Unauthorized' }.to_json
    end
  end

  get :index do
    { message: 'secret data' }.to_json
  end
end
```

Notice the `content_type :json` call before `halt 401`: `before` filters run
before `provides :json` sets the response content type, so setting it
explicitly ensures error responses from the filter are served as
`application/json`.

Start the server with `API_TOKEN` set and test with `curl`:

```shell
$ API_TOKEN=s3cret-token-123 bundle exec padrino start -h 127.0.0.1 -p 3000
```

```shell
$ curl -sS -i -H "Accept: application/json" http://127.0.0.1:3000/secrets
HTTP/1.1 401 Unauthorized
content-type: application/json
www-authenticate: Bearer realm="API"

{"error":"Unauthorized"}

$ curl -sS -i -H "Accept: application/json" \
  -H "Authorization: Bearer s3cret-token-123" \
  http://127.0.0.1:3000/secrets
HTTP/1.1 200 OK
content-type: application/json

{"message":"secret data"}
```

For role-based access rules or session/account-backed authentication without
the admin UI, see `Padrino::Auth` in the
[Padrino Admin](/guides/features/padrino-admin "Padrino Admin") guide.

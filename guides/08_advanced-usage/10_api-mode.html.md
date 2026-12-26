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
- **Minimal app class:** `app/app.rb` registers `Padrino::Api` (see
  [below](#what-padrino-api-does)) instead of `Padrino::Mailer` and
  `Padrino::Helpers`. It includes the `GET /up` health check route.
- **Recorded in `.components`:** The generator writes `:api: true` to
  `.components` so later generator commands know the project is in API mode.

## How Generators Behave in API Mode

Padrino's generators enforce API mode (later commands read `:api: true` from
`.components`):

- `padrino g app v2` generates an API sub-application: it registers `Padrino::Api`
  in place of `Padrino::Mailer` and `Padrino::Helpers`, and `protect_from_csrf` is
  tied to `sessions?`.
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

## What Padrino::Api Does

`register Padrino::Api` in an app gives it what a JSON API needs. New `--api`
projects have it; add the line to any other app that answers with JSON:

- **JSON bodies in `params`:** the fields of a JSON object arrive in `params`,
  so a route's `params:` list filters and converts them as it does for a form. An
  array or another JSON value is `params[:_json]`. A body that isn't valid JSON
  gets a `400`.
- **Errors as JSON:** every 4xx and 5xx answer is JSON. `halt 404` gives
  `{"error":"Not Found"}`, `halt 422, 'title is required'` gives
  `{"error":"title is required"}`, and a body that is JSON already stays as it is.
  The app's own `error` blocks run first, in development too. An exception that no
  block takes shows its backtrace in development.
- **A Hash is its JSON** when a route returns it or halts with it:
  `halt 422, error: 'title is required', field: 'title'`.
- **`json(object)`** answers with the object as JSON. Use it for an Array, and in a
  route with `cache: true`. Options go to the object's `to_json`, such as
  `json note, include: :comments` for a model. Active Record models give their JSON
  as they are; Sequel's need `Sequel::Model.plugin :json_serializer`, which a new
  `--api` project has in `config/database.rb`.
- **`bearer_token`** is the token of the `Authorization: Bearer` header, or `nil`.
- **`bearer_token?(expected)`** compares it in constant time, and is false when
  either of the two is missing.

A plain Sinatra app can use it too, after
`require 'padrino-core/application/api'`.

## Minimal JSON API Walkthrough

Add a controller with `provides: :json` and a list of the params each route takes:

```ruby
# app/controllers/notes.rb
MyApi::App.controllers :notes, provides: :json do
  NOTES = [
    { id: 1, title: 'First note', body: 'Hello from Padrino API mode' }
  ]

  get :index do
    json notes: NOTES
  end

  get :show, map: '/notes/:id' do
    json NOTES.find { |note| note[:id] == params[:id].to_i } || halt(404)
  end

  post :create, map: '/notes', params: [:title, :body] do
    halt 422, 'title is required' if params[:title].to_s.empty?

    NOTES << { id: NOTES.size + 1, title: params[:title], body: params[:body].to_s }
    status 201
    json NOTES.last
  end
end
```

When the data comes from a model, an `error` block turns the errors of your ORM
into answers, so that the routes don't check for them. With Sequel:

```ruby
# app/app.rb, in the class
error(Sequel::NoMatchingRow) { halt 404 }
error(Sequel::ValidationFailed) { |failed| halt 422, errors: failed.errors }
```

A generated Sequel project returns `nil` or `false` when a save fails. For the
second block, let it raise instead: set `Sequel::Model.raise_on_save_failure = true`
in `config/database.rb`.

A type in a `params:` list drops a value it can't convert, such as `null` for a
`String`. For a model's fields, list plain names and let the model check them, so
that the client hears what is wrong.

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

{"error":"Not Found"}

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

The same route takes a form (`-d 'title=Third&body=From+form'`), and
`params: [:title, :body]` drops any other key from either kind of body. See
[Params Whitelisting](/guides/controllers/params-whitelisting "Params Whitelisting")
and [Provides Formats](/guides/controllers/provides-formats "Provides Formats")
for more detail.

## Bearer-Token Authentication

To protect endpoints with one shared token, compare it in a `before` filter:

```ruby
# app/controllers/secrets.rb
MyApi::App.controllers :secrets, provides: :json do
  before { halt 401 unless bearer_token?(ENV['API_TOKEN']) }

  get :index do
    json message: 'secret data'
  end
end
```

With a token per user, look the user up instead, here with Sequel (with Active
Record, `User.find_by(api_token: bearer_token)`):

```ruby
before do
  @user = User.first(api_token: bearer_token) if bearer_token
  halt 401 unless @user
end
```

Start the server with `API_TOKEN` set and test with `curl`:

```shell
$ API_TOKEN=s3cret-token-123 bundle exec padrino start -h 127.0.0.1 -p 3000
```

```shell
$ curl -sS -i -H "Accept: application/json" http://127.0.0.1:3000/secrets
HTTP/1.1 401 Unauthorized
content-type: application/json
www-authenticate: Bearer

{"error":"Unauthorized"}

$ curl -sS -i -H "Accept: application/json" \
  -H "Authorization: Bearer s3cret-token-123" \
  http://127.0.0.1:3000/secrets
HTTP/1.1 200 OK
content-type: application/json

{"message":"secret data"}
```

For accounts and role-based access rules, see
[Authentication without the Admin](/guides/features/authentication-without-the-admin "Authentication without the Admin").

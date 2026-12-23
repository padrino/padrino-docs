---
chapter: Advanced Usage
title: Rack 3 and Sinatra 4
---

# Rack 3 and Sinatra 4

Padrino 0.16 and later run on Rack 3 and Sinatra 4 (Padrino 0.19 requires
Rack 3.1 or later). Most routes, controllers, helpers and models work without
changes. This guide lists what changes in application code, tests, `config.ru`
and custom middleware when upgrading an existing app or writing Rack-level code.

## Lowercase response headers

Rack 3 requires every response header key to be lowercase, every value to be a
`String` or an `Array` of `String`s, and the status to be an `Integer` (`>= 100`).

Inside a Padrino route, `response.headers` is a `Rack::Headers` instance, so
mixed-case writes and lookups continue to work and are stored lowercase:

```ruby
get '/example' do
  headers['X-Custom'] = 'ok'
  headers['Set-Cookie'] = ['a=1; path=/', 'b=2; path=/']
  'done'
end
```

Watch for three places where older code breaks:

- **Inspecting header hashes in tests or helpers:** `last_response.headers['Content-Type']`
  still works because `Rack::Headers` is case-insensitive, but
  `last_response.headers.keys` returns lowercase names (`'content-type'`), and
  `last_response.headers.to_h['Content-Type']` returns `nil`.
- **Multi-value headers joined with `"\n"`:** Rack 3 rejects newline characters
  in header values (`Rack::Lint::LintError: invalid header value`). Without
  `Rack::Lint` it can still go wrong: in an app with sessions on, Puma drops
  cookies joined this way when the session cookie is sent too. Pass an `Array`
  of strings (as with `Set-Cookie` above) or use `response.set_cookie`.
- **Plain header hashes in custom middleware:** Returning a plain `Hash` with
  uppercase keys (such as `headers.to_h.merge('X-Legacy' => '1')`) or a
  non-string value (such as an integer `content-length`) violates the Rack 3
  spec and fails under `Rack::Lint`. Use lowercase keys or `Rack::Headers`, and
  convert values to strings.

## Streaming and `Rack::Response` bodies

Rack 3 adds **callable streaming bodies** (a `Proc` or another object with
`#call(stream)` instead of `#each`) alongside traditional enumerable bodies.

Inside Padrino routes:

- Sinatra's `stream` helper continues to work as before (`Sinatra::Helpers::Stream`
  responds to `#each`):

    ```ruby
    get '/events' do
      content_type 'text/plain'
      stream do |out|
        out << "first\n"
        out << "second\n"
      end
    end
    ```

- You can also return a Rack 3 callable body directly with `body`:

    ```ruby
    get '/stream' do
      content_type 'text/plain'
      body(proc { |out| out.write("first\n"); out.write("second\n"); out.close })
    end
    ```

- Do not return `Rack::Response#finish { |out| ... }` from a Padrino route:
  Sinatra unpacks the returned `[status, headers, response]` tuple and reads
  `response.body` (which is still `[]`), resulting in an empty `200` response.
  Use `stream` or `body(proc { ... })` instead.

When using `Rack::Response` directly (for example in middleware or mounted Rack
apps):

- `Rack::Response.new('hello')` wraps the string into `['hello']` and sets
  `content-length`, while `Rack::Response.new(proc { |s| ... })` preserves the
  `Proc` as a callable body (it responds to `#call`, not `#each`).
- `204 No Content` and `304 Not Modified` responses must not include
  `content-type` or `content-length` headers. Sinatra's `Sinatra::Response#finish`
  strips them automatically for Padrino routes, but custom middleware building
  raw Rack tuples must omit them.

## `rackup` and `rack-session` are separate gems

Rack 3 moved server and session classes out of the `rack` gem:

- `Rack::Server` and `Rack::Handler` were removed from `rack` and moved to the
  `rackup` gem as `Rackup::Server` and `Rackup::Handler`. `padrino-core`
  already depends on `rackup` and `Padrino::Server` inherits from
  `Rackup::Server`, so `padrino start` works out of the box. Any app code,
  Rake task or test helper referencing `Rack::Server` or `Rack::Handler` will
  raise `NameError`; `require 'rackup'` and use `Rackup::Server` or
  `Rackup::Handler` instead.
- `Rack::Session::*` moved to the `rack-session` gem. Sinatra depends on
  `rack-session`, so Padrino apps already have it; standalone scripts or gems
  that only depend on `rack` must add `rack-session`.

## `config.ru`

A standard Padrino `config.ru` (`require File.expand_path('config/boot.rb', __dir__)`
followed by `run Padrino.application`) works unchanged. Two Rack 2 patterns no
longer work:

- **Option comment lines (`#\ ...`):** Rack 3 removed support for server option
  comments on the first line of `config.ru` (such as `#\ -p 3000 -s puma`): the
  app stops with `Parsing options from the first comment line is no longer
  supported`. Remove the line and pass the options on the command line (`padrino start -p 3000 -a puma`,
  `bundle exec puma -p 3000`, `bundle exec rackup -p 3000`) or in the server's
  own config file. See [Deployment](/guides/advanced-usage/deployment "Deployment").
- **`Rack::Builder.parse_file` return value:** In Rack 3,
  `Rack::Builder.parse_file('config.ru')` returns the Rack app directly rather
  than `[app, options]`, so `Rack::Builder.parse_file('config.ru').first` (or
  `[0]`) raises `NoMethodError`. Remove the `.first` or `[0]`.

## Host authorization

Sinatra 4.1+ enables `Rack::Protection::HostAuthorization` by default in
development for bare Sinatra apps (only `localhost`, `.test` names and IP
addresses are allowed; other hosts get `403 Forbidden`). Padrino keeps host
authorization **off** in every environment unless you explicitly set
`host_authorization` to a `Hash` with `permitted_hosts:`. See
[CSRF and Request Protection](/guides/controllers/csrf-protection "CSRF Protection")
for how to configure it.

## Session secret length

Rack 3's `Rack::Session::Cookie` requires the session secret to be at least
**64 bytes** long. A shorter or empty secret (including an empty
`SESSION_SECRET=""`) raises `ArgumentError: invalid secret: <N>, must be >=64`
on the first request. See [Sessions](/guides/controllers/sessions "Sessions")
and [Deployment](/guides/advanced-usage/deployment "Deployment") for generating
and setting `SESSION_SECRET`.

## Middleware that breaks on Rack 3

Custom or third-party Rack 2 middleware commonly fails on Rack 3 in these ways:

- **Removed Rack 2 constants:** Replace `Rack::Utils::HeaderHash` with
  `Rack::Headers`, `Rack::File` with `Rack::Files`, and remove `Rack::Chunked`
  (Rack 3 web servers handle chunked transfer encoding themselves).
- **Uppercase headers, integer values or string statuses:** Wrap your app with
  `Rack::Lint` in a test to catch violations before deployment.
- **Calling `env['rack.input'].rewind` unconditionally:** Rack 3 no longer
  requires `rack.input` to be rewindable, and since Rack 3.1 it can be missing
  when a request has no body. Check `respond_to?(:rewind)`, and buffer the body
  if the middleware needs to read it more than once.
- **Assuming every response body responds to `#each`:** Middleware that calls
  `body.each` unconditionally raises `NoMethodError` on Rack 3 callable
  (`Proc`) streaming bodies. Guard with `body.respond_to?(:each)` or pass
  callable bodies through untouched.

## Other changed defaults

- `.js` maps to `text/javascript` since Rack 3.1. See
  [Provides Format](/guides/controllers/provides-formats "Provides Format").
- Since Padrino 0.19, route parameters are percent-decoded once, as in
  Sinatra 4. See [Routing](/guides/controllers/routing "Routing").

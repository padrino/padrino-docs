---
chapter: Advanced Usage
title: Deployment
---

# Deployment

A Padrino project is a Rack application, so any host that runs Ruby can run it:
a virtual machine, a container or a platform as a service. This guide covers
the steps most deployments share.

## The production environment

Run the app with `RACK_ENV=production`, or pass `-e production` to `padrino`
commands. In production:

- the log goes to `log/production.log` and only records warnings and errors;
- requests are not logged, and code is not reloaded;
- an unhandled error returns a plain `500 Internal Server Error` page and is
  written to the log.

Many platforms collect logs from standard output instead of files. To log
there, add this to `config/boot.rb` before `Padrino.load!`:

```ruby
Padrino::Logger::Config[:production][:stream] = :stdout
```

## Starting the server

New projects use Puma unless you chose another server with `--server` (`webrick`,
`thin` or `falcon`). Puma builds a native extension, so `bundle install` needs a C
compiler; where there is none, generate the project with `--server=webrick`. For
fiber-based concurrency, use `--server=falcon`.

Start the app with `padrino start`:

```bash
$ padrino start -e production -a puma -h 0.0.0.0 -p 3000
```

`padrino start` binds to `127.0.0.1:3000` by default, so pass `-h 0.0.0.0` when
the app must accept outside connections, as in a container.

You can also run the server's own command, which loads `config.ru`:

```bash
$ RACK_ENV=production bundle exec puma -p 3000
$ RACK_ENV=production bundle exec falcon serve --bind http://0.0.0.0:3000
```

For threads, workers and processes, see
[Concurrency](/guides/advanced-usage/asynchronous-concurrency-with-padrino). For a
worker process next to the server, see [Background Jobs](/guides/features/background-jobs/).

## Health check

New projects include a `GET /up` route (on the app mounted at `/`) that answers
`200 OK` without setting a session cookie, suitable for load balancer and
container health checks. It is omitted from `--lean` projects and apps created
with `padrino g app`. Existing projects can add it to `app/app.rb` directly:

```ruby
get '/up' do
  request.session_options[:skip] = true
  content_type :text
  'OK'
end
```

## Session secret

Anyone with the session secret can forge session cookies, so production needs
its own. Projects generated with Padrino 0.18.0 or later read it from the
`SESSION_SECRET` environment variable, and fall back to the value written into
`config/apps.rb` when the project was generated:

```ruby
set :session_secret, ENV.fetch('SESSION_SECRET') { '...' } # the generated value
```

Set `SESSION_SECRET` on the server to a value of its own. A production app
refuses to boot when its session secret appears as a quoted string in
`config/apps.rb` or the app file, or is empty. If it is shorter than 64 bytes,
every request fails. Older projects have only the random value in
`config/apps.rb`, so don't use that committed value in production. Read it
from the environment instead:

```ruby
Padrino.configure_apps do
  set :session_secret, '...' # the generated value, used in development

  configure :production do
    set :session_secret, ENV.fetch('SESSION_SECRET')
  end
end
```

The secret must be at least 64 bytes long. Generate one with:

```bash
$ ruby -rsecurerandom -e 'puts SecureRandom.hex(64)'
```

Generated apps mark the session cookie Secure in production, so the app must
see requests as HTTPS. Behind a proxy or load balancer that terminates TLS, have
it send the `X-Forwarded-Proto: https` header; a site served over plain HTTP
needs `secure: false`. See [Sessions](/guides/controllers/sessions "Sessions").

## Limiting login attempts

Padrino doesn't limit how often someone can try a password. In the action that
checks it, count the attempts of each address in `Padrino.cache` and stop after ten
in a minute. For the login of the admin:

```ruby
# admin/controllers/sessions.rb, in the controllers block
before :create do
  minute = Time.now.to_i / 60
  attempts = Padrino.cache.increment("logins/#{request.ip}/#{minute}", 1, expires: 60)
  halt 429, 'Too many attempts. Try again in a minute.' if attempts > 10
end
```

This slows down guessing from one address. Someone with many addresses gets ten
attempts from each, so long passwords still matter.

Behind a proxy, `request.ip` comes from headers that a visitor can write too. Have the
proxy that visitors reach first replace them. In nginx:

```nginx
proxy_set_header X-Forwarded-For $remote_addr;
proxy_set_header Forwarded "";
```

`Padrino.cache` is in the memory of each process. If you run several, count in Redis,
with `gem 'moneta'` and `gem 'redis'` in your `Gemfile`:

```ruby
# config/boot.rb
Padrino.before_load do
  Padrino.cache = Padrino::Cache.new(:Redis, url: ENV['REDIS_URL'])
end
```

The login then needs Redis: while it can't be reached, signing in answers with an error.

## Database

The generated `config/database.rb` has a production entry that points at a
local database. Most hosts give you a `DATABASE_URL` instead.

With Sequel, connect to it in the production branch:

```ruby
when :production then Sequel.connect(ENV.fetch('DATABASE_URL'), loggers: [logger])
```

Active Record reads `DATABASE_URL` itself, and it takes precedence over the
configuration for the current environment, so you only need to set the
variable.

Either way, make sure the `Gemfile` has the driver for the production database,
such as `pg` or `mysql2`.

Run the migrations on each deploy:

```bash
$ RACK_ENV=production bundle exec rake sq:migrate   # Sequel
$ RACK_ENV=production bundle exec rake ar:migrate   # Active Record
```

The rake tasks load the app, so they need the same environment variables as the
server, such as `SESSION_SECRET` and `DATABASE_URL`.

## Assets

If the project uses the Vite script component or the Tailwind, Sass or SCSS
stylesheet component, build the assets on each deploy:

```bash
$ RACK_ENV=production bundle exec rake assets:precompile
```

- Tailwind writes a minified `public/stylesheets/application.css`.
- Sass and SCSS compile each file in `app/stylesheets` to
  `public/stylesheets` (`rake sass:build`). Padrino doesn't compile them on
  request, so a deploy without this step serves the stylesheets last built
  there, or none.
- Vite runs `npm ci` and builds into `public/vite`. `npm ci` needs a
  `package-lock.json`, so run `npm install` once and commit the lock file. The
  build machine needs Node.js.

The Tailwind and Vite generators add their build outputs to `.gitignore`, so
they have to be built where you deploy, not committed.

## Docker

`padrino g project your_project --docker` adds a `Dockerfile` that fits the
project: it installs the database's client library, builds the assets if there
are any, and starts the server you chose as a user without root rights.

Run `bundle install` first so that `Gemfile.lock` exists. On macOS or Windows,
add the image's platform to it too:

```bash
$ bundle lock --add-platform x86_64-linux aarch64-linux
```

Then build the image and run it. The app listens on port 3000:

```bash
$ docker build -t your_project .
$ docker run -p 3000:3000 -e SESSION_SECRET="$(ruby -rsecurerandom -e 'puts SecureRandom.hex(64)')" your_project
```

In a real deployment, keep one `SESSION_SECRET` in your host's settings, so
people stay signed in when a container is replaced. Pass the database's address
the same way (see [Database](#database)). Run the migrations in a container of their own:

```bash
$ docker run --rm -e SESSION_SECRET=... -e DATABASE_URL=... your_project bundle exec rake sq:migrate
```

Files written inside a container go away with it. That includes
`log/production.log`, so log to standard output as shown
[above](#the-production-environment).

It includes a SQLite database too. To keep one, point the production entry in
`config/database.rb` at a file in `storage/`, a folder the image has for this:

```ruby
when :production then Sequel.connect('sqlite://storage/production.db', loggers: [logger])
```

Then add `-v your_project-storage:/app/storage` to each `docker run` command,
the one for the migrations included.

## Static files

Padrino serves the files in `public/` itself, in every environment. To let
browsers cache them, set a `Cache-Control` header:

```ruby
set :static_cache_control, [:public, max_age: 31536000]
```

Padrino's asset helpers (`stylesheet_link_tag`, `javascript_include_tag`,
`image_tag`, `favicon_tag` and `asset_path`) add the file's modification time to
the URL when you give them a name relative to their folder
(`image_tag 'logo.png'`, not `'/images/logo.png'`), and Vite puts a content hash
in its file names, so browsers fetch the new files after a deploy. Other files keep the
cached copy until `max_age` runs out: helper calls given a path starting with `/`
or a full URL, images referenced from CSS, the `/favicon.ico` browsers request on
their own, and links you write by hand. Use a shorter `max_age` if those change
often. If a web server such as nginx sits in front of the app, you can let it
serve `public/` directly instead.

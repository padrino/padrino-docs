---
chapter: Getting Started
title: Upgrading to 1.0
---

# Upgrading to 1.0

This guide walks through upgrading a Padrino `0.19` application to `1.0`. The
steps follow the order you encounter them: updating your `Gemfile`, booting the
app, running migrations, and running your test suite.

--------------------------------------------------------------------------------

## Coming from 0.16, 0.17, or 0.18

Upgrade to **`0.19.0` first**, then move to `1.0`. Padrino `0.19` prints a
one-time warning for each deprecation that `1.0` removes.

1. Read the upgrade notes in the release posts for the versions you are
   crossing: [Padrino 0.17.0](/blog/padrino-0-17-0/ "Padrino 0.17.0"),
   [Padrino 0.18.0](/blog/padrino-0-18-0/ "Padrino 0.18.0"), and
   [Padrino 0.19.0](/blog/padrino-0-19-0/ "Padrino 0.19.0").
2. Set `gem 'padrino', '~> 0.19.0'` (and `gem 'rack', '~> 3.1'` if your
   `Gemfile` pins Rack `3.0`) and run `bundle update padrino rack`.
3. Boot the app, run your full test suite, and fix every Padrino deprecation
   warning before continuing below.

--------------------------------------------------------------------------------

## 1. Update Your Gemfile and Dependencies

Padrino `1.0` requires Ruby `>= 2.7.8`, Rack `>= 3.1`, Sinatra `~> 4`, and
Rackup `~> 2.1`. Check these dependency floors before updating:

- **Active Record and Mongoid:** upgrade to `activerecord >= 6.0` (`>= 7.1`
  with Trilogy), `activesupport >= 6.0`, and `mongoid >= 7.0`. Sequel has no
  minimum pin.
- **Haml 5 is removed:** upgrade to `haml >= 6`, or remove `haml` from your
  `Gemfile`. Loading `padrino-helpers` with Haml `< 6` in the bundle raises an
  error at boot, even if your app does not render Haml views.
- **`padrino-flash` no longer loads:** remove `gem 'padrino-flash'` from your
  `Gemfile`. Flash messages are built into `padrino-core` (see
  [Removed Helpers and Constants](#4-removed-helpers-constants-and-logger) below
  for helper changes).
- **`moneta` is now optional for `padrino-cache`:** `:LRUHash`, `:Memory`, and
  `:File` are built in. Add `gem 'moneta'` if you use another adapter
  (`:Redis`, `:Memcached`, `:Mongo`, and so on) or Moneta-only options and
  methods (see [Caching](#7-caching) below).

Update your `Gemfile` and bundle:

```ruby
# Before
gem 'padrino', '~> 0.19.0'
gem 'haml', '~> 5.2'
```

```ruby
# After
gem 'padrino', '~> 1.0'
gem 'haml', '>= 6'
```

```shell
$ bundle update padrino haml
```

If your `Gemfile` lists individual `padrino-*` gems instead of `padrino`, update
each of them to `'~> 1.0'` and pass their names to `bundle update`.

--------------------------------------------------------------------------------

## 2. Boot-Time Changes

Boot your app (`bundle exec padrino rake routes` or your test suite) and fix any
startup errors.

### Replace `PADRINO_ENV` with `RACK_ENV`

Padrino `1.0` no longer reads the `PADRINO_ENV` environment variable or
constant. If `RACK_ENV` is not set and `PADRINO_ENV` names an environment other
than `development`, Padrino refuses to start.

```shell
# Before
$ PADRINO_ENV=production bundle exec padrino start

# After
$ RACK_ENV=production bundle exec padrino start
```

Check `config/boot.rb`, deploy scripts, systemd units, and CI config, and
replace `PADRINO_ENV` with `RACK_ENV`.

### Remove `Padrino.set_encoding` and `AS_VERSION`

Delete any `Padrino.set_encoding` call (commonly found in older `config/boot.rb`
files):

```ruby
# Before (config/boot.rb)
Padrino.set_encoding
Padrino.load!

# After (config/boot.rb)
Padrino.load!
```

Padrino also no longer loads ActiveSupport extensions via the `AS_VERSION`
environment variable. Remove `AS_VERSION` and explicitly `require` any
ActiveSupport core extensions your app relies on before loading Padrino:

```ruby
# config/boot.rb
require 'active_support/core_ext/string/inflections'
```

### Remove `require 'padrino-mailer/ext'`

`padrino-mailer/ext` has been removed and raises `LoadError`. Delete the
`require`:

```ruby
# Before
require 'padrino-mailer/ext'

# After
# remove the line; require 'padrino-mailer' is enough
```

### Reloading Outside Development

Outside development, apps that do not reload now load their files without
reloader tracking. Calling `MyApp.reload!` logs a warning and leaves the app
unchanged.

If you intentionally reload an app outside development, opt in explicitly:

```ruby
# Option A: on the application class
class MyApp < Padrino::Application
  set :reload, true
end

# Option B: globally in config/boot.rb before Padrino.load!
Padrino::Reloader.enabled = true
Padrino.load!
```

Both options add a per-request lock so requests wait for reloads, and
`set :reload, true` also checks files for changes (at most once a second).

Also, outside development, when a file fails partway while loading and is
retried later because of a load-order dependency, only constants defined in that
file are removed before the retry; files it already `require`d stay loaded and
constants created elsewhere (such as via `const_set`) remain, which can raise
`superclass mismatch`. `require` dependencies explicitly in order, or enable
`set :reload, true` on that app.

--------------------------------------------------------------------------------

## 3. Migrations and Rake Tasks

Migration tasks that accept a target version no longer read `VERSION`. Passing
an integer in `VERSION` without `MIGRATION_VERSION` aborts the task instead of
migrating to the latest version.

This applies to `ar:migrate`, `ar:migrate:up`, `ar:migrate:down`,
`ar:migrate:redo`, `ar:migrate:reset`, `db:migrate` under Active Record, and
`sq:migrate:to` when called without an argument.

```shell
# Before
$ bundle exec padrino rake ar:migrate VERSION=2
$ bundle exec padrino rake sq:migrate:to VERSION=2

# After
$ bundle exec padrino rake ar:migrate MIGRATION_VERSION=2
$ bundle exec padrino rake sq:migrate:to MIGRATION_VERSION=2
```

--------------------------------------------------------------------------------

## 4. Removed Helpers, Constants, and `logger`

Run your test suite (`bundle exec rake test`) to catch removed methods and
constants.

### `Kernel#logger` Is Now Private

Calling bare `logger` still works inside apps, models, and classes.
`MyApp.logger`, `settings.logger`, and Active Record `Model.logger` also keep
working. Calling `.logger` on an object that does not define its own `logger` —
notably Sequel models — now raises `NoMethodError` (and `respond_to?(:logger)`
is `false`). Call `Padrino.logger` instead:

```ruby
# Before
Post.logger.info('listing posts')

# After
Padrino.logger.info('listing posts')
```

### Replace `settings.images_path`

The default `images_path` setting is removed. Build the path from
`settings.public_folder`, or set `:images_path` yourself in your app:

```ruby
# Before
dir = settings.images_path

# After
dir = File.join(settings.public_folder, 'images')
```

### Replace Removed Constants, Core Extensions, and `sanitize_html`

Update any references to top-level Padrino constants or removed helpers:

```ruby
# Before
SafeBuffer.new('<b>hi</b>')
FileSet.glob_require('lib/*.rb', __FILE__)
'ok'.colorize(:green)
MyApp._orig_klass_name
sanitize_html(user_input)

# After
Padrino::SafeBuffer.new('<b>hi</b>')
Padrino::FileSet.glob_require('lib/*.rb', __FILE__)
Padrino::Colorizer.colorize('ok', :green)
MyApp.name # or Module.instance_method(:name).bind(mod).call
escape_html(user_input) # or h(user_input)
```

If your app previously used the removed `padrino-flash` gem:

- Add `enable :sessions` if `padrino-flash` was what enabled sessions.
- Replace `flash_message` and `flash_messages` with `flash_tag :notice, :error`
  (naming each flash key to render; the tag uses the type as a CSS class and has
  no `id` or `title`).
- Translate symbol messages before assigning them (`flash[:notice] = t(:saved)`;
  `redirect` still translates symbols for you).
- Use `flash.key?` instead of `flash.has_key?` or `flash.include?`.
- Read a value before calling `flash.delete`, which returns the flash hash
  rather than the deleted value.

--------------------------------------------------------------------------------

## 5. Haml 6 and 7 Views

After upgrading `haml` to `>= 6`, check your `.haml` templates for two breaking
changes from Haml 5.

### Replace Removed Haml 5 Helpers

`haml_tag`, `haml_concat`, `capture_haml`, `list_of`, `surround`, `precede`,
`succeed`, and `find_and_preserve` are not available on Haml 6 or later and
raise `NoMethodError`. Use Padrino's `capture_html` and `content_tag` instead,
and write the remaining helpers out in Haml directly:

```haml
-# Before (Haml 5)
- box = capture_haml do
  %span Hello
- haml_tag :div, class: 'greeting' do
  = box
```

```haml
-# After (Haml 6+)
- box = capture_html do
  %span Hello
= content_tag(:div, box, class: 'greeting')
```

### Keep User Input Out of Haml Filters

Haml 5 HTML-escaped `#{...}` interpolation inside filters such as `:javascript`,
`:plain`, and `:markdown`. Haml 6 and later only escape interpolation inside
`:escaped`. Any interpolated value inside other filters reaches the page raw.

Put text in normal Haml (`%p= @name`) and pass values to JavaScript through a
`data-` attribute:

```haml
-# Before (Haml 5)
:javascript
  var user = "#{@name}";
```

```haml
-# After (Haml 6+)
#profile{ 'data-name' => @name }
:javascript
  var user = document.getElementById('profile').dataset.name;
```

See [Template Rendering](/guides/controllers/rendering "Template Rendering") for
more details.

--------------------------------------------------------------------------------

## 6. Mailer Changes

Mail built with `mailer`, `email`, and `deliver` keeps working. Padrino's
methods now live on `Padrino::Mailer::Message` (a subclass of `Mail::Message`)
and `Padrino::Mailer::Part` (a subclass of `Mail::Part`, used by `text_part`,
`html_part`, `part`, and `provides`) instead of monkey-patching `Mail::Message`
and `Mail::Part`.

Check these cases if you customize mailers or build `Mail` objects directly:

- **Class checks:** `message.class` is `Padrino::Mailer::Message`, so use
  `is_a?`:

```ruby
# Before
message.class == Mail::Message

# After
message.is_a?(Mail::Message)
```

- **Overriding Padrino helpers in mailers:** a method defined on `Mail::Message`
  or `Mail::Part` to override a Padrino helper (such as `asset_path`) no longer
  takes effect and silently falls back to Padrino's helper. Put the override in
  a module and include it in both `Padrino::Mailer::Message` and
  `Padrino::Mailer::Part`. (New helper methods you added to `Mail::Message` that
  do not override a Padrino helper still reach mailer templates.)

```ruby
# Before
class Mail::Message
  def asset_path(kind, source = nil)
    "/cdn/#{kind}/#{source}"
  end
end

# After
module CustomMailerHelpers
  def asset_path(kind, source = nil)
    "/cdn/#{kind}/#{source}"
  end
end

Padrino::Mailer::Message.include(CustomMailerHelpers)
Padrino::Mailer::Part.include(CustomMailerHelpers)
```

- **Constructing messages or parts directly:** replace `Mail::Message.new(app)`
  with `Padrino::Mailer::Message.new(app)`, and `Mail::Part.new` (when rendering
  a template or passing a symbol content type such as `:html`) with
  `Padrino::Mailer::Part.new`.
- **Mail built or read directly with the `mail` gem:** attachments, parts made
  by `mail`, and messages read with `Mail.read` or `Mail.new` return the header
  string from `content_type`, not a symbol; compare `mime_type` against
  `'text/plain'` or `'text/html'`. In mail built with `Mail.new` or
  `Mail.deliver`, `content_type :html` silently sends `text/plain` without an
  error — pass a full header string instead:

```ruby
# Before
Mail.new { content_type :html; body '<p>Hello</p>' }

# After
Mail.new { content_type 'text/html; charset=UTF-8'; body '<p>Hello</p>' }
```

- **Logging:** mail sent directly with `Mail.deliver` is no longer written to
  Padrino's log.

--------------------------------------------------------------------------------

## 7. Caching

`padrino-cache` ships built-in `:LRUHash` (default), `:Memory`, and `:File`
stores and no longer depends on `moneta`.

- **Clear existing `:File` caches on deploy:** the built-in `:File` store names
  its files differently, so entries written by `0.19` are not read. Run
  `cache.clear` once when you deploy, or delete your app's cache folder (for
  example `tmp/<app>/cache`).
- **Add `gem 'moneta'` if you need another adapter or Moneta-only features:**
  use `gem 'moneta'` for `:Redis`, `:Memcached`, `:Mongo`, or other adapters, or
  if you pass Moneta options such as `:serializer`. Built-in stores also do not
  implement `values_at`, `merge!`, `with`, or per-call `:prefix` (which raises
  `ArgumentError`). If you rely on those, instantiate Moneta directly:

```ruby
# Before (relied on Moneta through Padrino::Cache)
set :cache, Padrino::Cache.new(:File, dir: Padrino.root('tmp', 'cache'))

# After (when using Moneta-only methods or per-call :prefix)
set :cache, Moneta.new(:File, dir: Padrino.root('tmp', 'cache'), expires: true)
```

- **Counters and `raw: true` values now expire with the store:** `increment`,
  `decrement`, and `store(..., raw: true)` now follow the store's or call's
  `:expires` limit instead of staying permanently. Pass `expires: false` on the
  call that creates the entry to keep it forever:

```ruby
# Before (stayed forever in 0.19 even on an expiring store)
cache.increment('hits')

# After (explicitly never expires)
cache.increment('hits', 1, expires: false)
```

- **Store `:expires` validation and `each_key`:** `:expires` on a store must be
  a number of seconds (for example `3600` or `1.hour.to_i`), `true`, or `false`;
  other values now raise `ArgumentError` instead of being ignored. `each_key`
  now yields the plain keys instead of their marshaled form.

--------------------------------------------------------------------------------

## 8. Routing and Cascade Behavior

### Content Type Does Not Carry Across `pass`

A `content_type` set by a route that then calls `pass` — or by its `provides:`,
conditions, or controller `before` / `after` filters — no longer carries over to
the next route, the `404` / `405` page, or the block passed to `pass` (an
app-level `before` filter still carries over). Set `content_type` in the route
that answers:

```ruby
# Before (relied on :json carrying across pass)
get '/items' do
  content_type :json
  pass
end

get '/items' do
  '{"items":[]}'
end

# After
get '/items' do
  content_type :json
  pass
end

get '/items' do
  content_type :json
  '{"items":[]}'
end
```

### Error Handlers in Cascaded Apps

When a request reaches a mounted app through `cascade` (or a Sinatra app wrapped
around Padrino's router), that app's `not_found` and `error` blocks now run
after `halt` or `status` sets a status they handle (`404`, `403`, `405`, `422`,
and so on), matching how the app behaves when mounted alone. That means an
`error(403)` block replaces a body the route gave, such as JSON:

```ruby
# Before (in 0.19, halt 403 skipped error(403) when reached via cascade)
error(403) { 'HTML forbidden page' }
get('/secret') { halt 403, '{"error":"denied"}' }

# After (keep a route-supplied body when present)
error(403) { response.body.empty? ? 'HTML forbidden page' : response.body }
get('/secret') { halt 403, '{"error":"denied"}' }
```

Exceptions raised in an `after` filter of a cascaded app now answer `500`
instead of `200`.

--------------------------------------------------------------------------------

## 9. Existing Admin Panels

Existing `0.18` and `0.19` admins continue to work on Padrino `1.0`, including
Haml and Slim admin views as long as their template gem remains in your
`Gemfile`. You do not have to regenerate your admin during the `1.0` upgrade.

### Fix Bulk Delete in Existing Active Record Admins

In `0.18` and `0.19` Active Record admins, "delete selected" (`destroy_many`)
reports success without deleting records or fails when one record is selected.
In each `admin/controllers/*.rb`, replace `Model.destroy records` with
`records.map(&:destroy).all?`:

```ruby
# Before (admin/controllers/posts.rb)
elsif Post.destroy posts

# After
elsif posts.map(&:destroy).all?
```

Apply the same change in `admin/controllers/accounts.rb` (`Account.destroy accounts`
to `accounts.map(&:destroy).all?`).

### New Admin Templates Are ERB-Only

New admins generated with `padrino g admin` always use ERB templates, even in a
Haml, Slim, or Liquid project (`padrino g admin -e haml` and `-e slim` stop with
a message). If your project overrides admin templates in
`generators/templates/`, those apply only to legacy admins; place overrides for
a `1.0` admin under `generators/templates/v2/`, mirroring the gem's
`templates/v2/` layout with `app/` and `assets/` copied whole.

--------------------------------------------------------------------------------

## Upgrading an Existing Admin

When you are ready to move an existing admin to the `1.0` Bootstrap 5.3 admin
(dashboard cards, list paging, sorting, and search, show pages, typed form
fields, and `/admin/profile`), use one of the two paths below on a git branch.

### Option 1: Upgrade in place

Use this path when your admin has few customizations.

1. Create a branch and remove the old admin directory and assets:

    ```shell
    $ git checkout -b admin-1-0
    $ git rm -r admin public/admin
    ```

2. Regenerate the admin and each model's admin page:

    ```shell
    $ bundle exec padrino g admin
    $ bundle exec padrino g admin_page post   # repeat for each model
    ```

    `padrino g admin` reuses your existing `models/account.rb`, `db/seeds.rb`,
    migrations, and `config/apps.rb` mount. If you edited `models/account.rb`
    or `db/seeds.rb`, answer `n` if prompted to overwrite them. New admin views
    are generated as ERB even if the rest of your project uses Haml or Slim.

    The first command may print `Problem loading config/boot.rb` because
    `config/apps.rb` still mounts the admin you just removed. It then creates
    the new one and finishes normally. Skip the `db:seed` step it suggests: your
    accounts are still in the database.

    In `.components`, remove `:admin_renderer:` if it is present.

3. Compare the new files with your old ones, and port any custom roles,
   filters, or controller logic:

    ```shell
    $ git add admin public/admin
    $ git diff --cached -- admin
    ```

4. Start the app and test `/admin`.

### Option 2: Upgrade side by side

Use this path when your admin has heavy customizations and you want to keep
`/admin` running while you port them.

1. Create a branch and generate the `1.0` admin under a temporary name:

    ```shell
    $ git checkout -b admin-1-0
    $ bundle exec padrino g admin -a AdminV2
    $ bundle exec padrino g admin_page post -a AdminV2   # repeat for each model
    ```

    As in option 1, answer `n` if prompted to overwrite `models/account.rb` or
    `db/seeds.rb`, and skip the `db:seed` step.

2. Start the app and compare `/admin` and `/admin_v2` side by side while
   porting your custom roles, views, and controller changes.

3. When you are ready to switch `/admin` to the new version, replace the old
   directories:

    ```shell
    $ git rm -r admin public/admin
    $ mv admin_v2 admin
    $ mv public/admin_v2 public/admin
    ```

4. Rename `AdminV2` to `Admin` in `admin/app.rb` and `admin/controllers/*.rb`,
   and remove the `AdminV2` mount line from `config/apps.rb`.

5. In `.components`, rename `admin_v2: 2` under `:admin_ui:` to `admin: 2`
   (and remove `:admin_renderer:` if present) so future `padrino g admin_page`
   commands generate `1.0` ERB views.

6. Start the app and verify `/admin`.

---
chapter: Getting Started
title: Upgrading to 1.0
---

# Upgrading to 1.0

This guide walks through upgrading a Padrino `0.19` application to `1.0`. The
steps follow the order you encounter them: updating your `Gemfile`, booting the
app, running migrations, and running your test suite.

--------------------------------------------------------------------------------

## Coming from 0.18 or Earlier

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

From `0.15`, two more things change on the way: Padrino needs Ruby `2.7.8` or
later and runs on Sinatra 4 and Rack 3 (see
[Rack 3 and Sinatra 4](/guides/advanced-usage/rack-3-and-sinatra-4 "Rack 3 and Sinatra 4")),
and your project needs a web server of its own. If its `Gemfile` has none,
`padrino start` stops with `Server handler (thin, puma, falcon, webrick) not
found`. Add one:

```ruby
# Gemfile
gem 'puma'
```

--------------------------------------------------------------------------------

## Changes That Give No Error

Nothing fails or warns when these change, so look for them before you deploy.

### Mail That Reaches Real People

```shell
$ grep -rnwE "mailer_defaults|defaults|via|delivery_method" app config lib
```

- **`mailer_defaults to: ...` no longer redirects mail.** In `email do ... end`, the
  message's own `to`, `cc` and `bcc` now win, as they already did in a mailer. If a
  staging server sends everything to a test address that way, change every message
  instead:

```ruby
# app/app.rb, in the class
configure :staging do
  require 'mail'

  Mail.register_interceptor(Class.new do
    def self.delivering_email(message)
      message.to  = 'staging@example.com'
      message.cc  = nil
      message.bcc = nil
    end
  end)
end
```

- **`via` in a mailer now counts.** It was ignored, and the app's `delivery_method` was
  used. Remove each `via` you don't want. An app set to `:test`, `:file` or `:logger`
  still sends nothing, whatever a message says. One set to another method that only
  keeps mail, such as `letter_opener`'s, does send a message with `via :smtp`.
- **The last `set :delivery_method` in an app now counts**, not the first one that has
  settings. With `file: { ... }` in `configure :development` and `smtp: { ... }` further
  down, development now sends real mail. Move the `configure` block below the general
  setting.

More on defaults and content types is in [Mailer Changes](#7-mailer-changes).

### Values Set on Your Classes

```shell
$ grep -rnE "^ *[A-Z][A-Za-z:]*\.[a-z_]+ *=" config/boot.rb config/initializers
```

In development, an edit to any code file now makes all your classes new. A value set
once on a class from `models` or `lib`, such as an API key in `config/initializers`, is
gone after the first edit. Set it in a block that also runs after each reload:

```ruby
# Before (config/initializers/pay.rb)
Pay.key = ENV['PAY_KEY']

# After
Padrino.after_load { Pay.key = ENV['PAY_KEY'] }
```

Settings of gems, such as `Stripe.api_key = '...'`, stay as they are. For more,
see [Reloading in Development](#10-reloading-in-development).

### `layout false`

```shell
$ grep -rn "layout false" app
```

`layout false` in an app or a controller was ignored: pages kept the application's
layout. Now they have none. Remove the line if you want the pages as they are.

### Yes/No Fields in Forms

```shell
$ grep -rnE "radio_button|, *false\]" app admin
```

- A choice such as `['No', false]` now submits `false`. It used to submit its caption,
  `No`. Write `['No', 'No']` if your code stores or compares the caption.
- On a field that holds `true` or `false`, `radio_button` no longer checks buttons with
  other values, such as `'yes'` and `'no'`. Use `value: true` and `value: false`, or
  pass `checked:`.

### Amounts in French, Italian, and Turkish

The number helpers now write what readers of these languages expect:

Language | Helper                             | 0.19         | 1.0
-------- | ---------------------------------- | ------------ | ------------
French   | `number_to_currency(1234.5)`       | `1234.50€`   | `1 234,50€`
French   | `number_with_delimiter(1234567)`   | `1.234.567`  | `1 234 567`
Italian  | `number_to_currency(1234.5)`       | `1,234.50 €` | `1.234,50 €`
Turkish  | `number_to_currency(1234.5)`       | `1,234.50TL` | `1.234,50TL`
Turkish  | `number_with_delimiter(1234567)`   | `1,234,567`  | `1.234.567`

Check code that reads such text back, such as an export or a script on the page. To
keep the old form, set `separator` and `delimiter` in a locale file of your app:

```yaml
# app/locale/numbers.yml
fr:
  number:
    currency:
      format:
        separator: "."
        delimiter: ""
```

### Two More With Their Own Sections

- Coming from Haml 5, `#{...}` in a filter such as `:javascript` is
  [no longer escaped](#5-haml-6-and-7-views).
- With Sequel's `nested_attributes`, saving a form
  [updates the children](#6-nested-forms-with-sequel) instead of adding them again.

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
- **Hamlit is removed:** replace `hamlit` with `haml` 6 or later, or remove it.
  Loading `padrino-helpers` with it in the bundle raises an error at boot. If your
  code names `HamlitHandler`, call it `HamlHandler`.
- **`padrino-flash` no longer loads:** remove `gem 'padrino-flash'` from your
  `Gemfile`. Flash messages are built into `padrino-core` (see
  [Removed Helpers and Constants](#4-removed-helpers-constants-and-logger) below
  for helper changes).
- **`moneta` is now optional for `padrino-cache`:** `:LRUHash`, `:Memory`, and
  `:File` are built in. Add `gem 'moneta'` if you use another adapter
  (`:Redis`, `:Memcached`, `:Mongo`, and so on) or Moneta-only options and
  methods (see [Caching](#8-caching) below).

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
$ bundle update padrino haml   # without haml if your Gemfile doesn't list it
```

If your `Gemfile` lists individual `padrino-*` gems instead of `padrino`, update
each of them to `'~> 1.0'` and pass their names to `bundle update`.

--------------------------------------------------------------------------------

## 2. Boot-Time Changes

Boot your app (`bundle exec padrino rake routes` or your test suite) and fix any
startup errors.

### Replace `PADRINO_ENV` with `RACK_ENV`

Padrino `1.0` no longer reads the `PADRINO_ENV` environment variable or
constant. An app that got its environment from it, because nothing set
`RACK_ENV` before Padrino loaded, refuses to start unless `PADRINO_ENV` names
`development`.

In an app whose `config/boot.rb` sets `RACK_ENV` itself, as Padrino generates
it, `PADRINO_ENV` had no effect in `0.19` either: without `RACK_ENV` the app
runs in `development`.

```shell
# Before
$ PADRINO_ENV=production bundle exec padrino start

# After
$ RACK_ENV=production bundle exec padrino start
```

Check `config/boot.rb`, deploy scripts, systemd units, and CI config, and
replace `PADRINO_ENV` with `RACK_ENV`.

### Set `SESSION_SECRET` in Production

In production, an app with sessions on refuses to boot when its session secret
appears as a quoted string in `config/apps.rb` or the app's file. Projects
generated by Padrino carry such a string as a fallback, so set the
`SESSION_SECRET` environment variable on your servers before you deploy `1.0`.
Use a new value, not the one in the file:

```shell
$ bundle exec rake secret
```

Signed-in users have to sign in again once.

If your file writes the secret without reading the variable, change only the
quoted value:

```ruby
# Before (config/apps.rb)
set :session_secret, 'current value'

# After
set :session_secret, ENV.fetch('SESSION_SECRET') { 'current value' }
```

If your apps keep sessions only in a store that needs no secret, such as
`Rack::Session::Pool`, delete the secret instead.

Do the same for `secret:` and `secrets:` in `set :sessions`. Remove older
secrets listed in `secrets:`, and `legacy_hmac_secret:`, since sessions made with
them would still be accepted. An app that keeps its sessions in a cookie also
refuses to boot in production when its secret is empty. Rake tasks and the
console still load the project. See
[Sessions](/guides/controllers/sessions "Sessions").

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

`padrino-mailer/ext` has been removed and raises `LoadError`. Load the mail gem
itself, if your code needs it before the first message:

```ruby
# Before
require 'padrino-mailer/ext'

# After
require 'mail'
```

### Load Files in Order Outside Development

When a file fails because it needs a class that isn't loaded yet, Padrino loads it again
later. Outside development, it now removes only the classes that file itself defined
first. Classes made elsewhere in the failed attempt stay, and the second attempt can
raise `superclass mismatch`. If a boot outside development stops with that error,
`require` at the top of the file what it needs, or add `set :reload, true` to the app to
load its files as before.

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

### Your Own Project Templates and Plugins

A template (`padrino g project -p`) or plugin (`padrino g plugin`) now stops with status
1 at the first `generate`, `rake` or `git` step that fails. For a step that may fail,
such as a commit with nothing to commit, use `system`:

```ruby
# Before
git :commit, '-m update'

# After
system('git commit -m update', chdir: destination_root)
```

--------------------------------------------------------------------------------

## 4. Removed Helpers, Constants, and logger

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

### Direct Calls to `logger.add`, `push` and `bench`

`info`, `warn` and the other level methods log as before. `Padrino.logger` now also
takes the calls that libraries make to a Ruby `Logger`, so `add` follows its rules:
nothing below the logger's level is written, and the level and time come first.
`push` and `bench` go through `add`:

```ruby
# Before
logger.add(1, 'a finished line')
logger.bench('Import', started_at, 'done')

# After
logger << 'a finished line'
logger.bench('Import', started_at, 'done', :warn) # a level that production logs
```

If you have a subclass of `Padrino::Logger` with an `add` of its own, it now gets the
message instead of the finished line.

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

## 6. Nested Forms with Sequel

If your app uses Sequel's `nested_attributes` plugin, `f.fields_for` now sends
the primary key of each saved child, so saving the form updates the children. In
`0.19` it added them all again unless your form had its own field for the key.

- Take out a `hidden_field :id` that only repeats the key. A key field you wrote
  without the form builder has to go too, or pass `include_id: false`.
- Pass `include_id: false` if the action deletes the old children and lets the
  form add them again, if it saves the children itself, or if the form copies the
  children of another record: `f.fields_for :comments, include_id: false`.
- The fields of a single child, such as a `one_to_one` association, are no longer
  numbered. If your code takes them out of `'0'`, read them directly.

See
[Nested Object Form Support](/guides/application-helpers/nested-object-form-support "Nested Object Form Support").

--------------------------------------------------------------------------------

## 7. Mailer Changes

### Defaults and Content Types

- **Settings in `mailer_defaults` and in a mailer's `defaults` now apply**, also to
  mail sent with `email`. `via`, `locals`, `views`, `charset`, `add_file` and
  `perform_deliveries` used to be sent as headers and did nothing. Remove the ones you
  don't want. A `perform_deliveries: false` there now stops the mail.
- **A content type can be a name everywhere**: `:html` or `'html'`. In `defaults`,
  `'html'` was sent as plain text; now the email is HTML and `render 'hello'` uses
  `hello.html.erb`. Set `content_type :plain` before the body where you want plain text.
- **`via` with only the name of the app's own method** now uses the app's settings,
  also for `:sendmail` and `:file`. Give options to use others:
  `via :file, location: 'mails'`.
- Defaults are set before an `email` block runs, so a `content_type`, `provides`,
  `locals` or `views` among them now affects its `render`.
- Values in a `*.plain.erb` template are no longer HTML-escaped. Use such templates for
  plain text only, never for an email you send as HTML.

### Mail Classes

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
  takes effect and silently falls back to Padrino's helper. Define it
  with `Padrino::Mailer.helpers`. (New helper methods you added to `Mail::Message` that
  do not override a Padrino helper still reach mailer templates.)

```ruby
# Before
class Mail::Message
  def asset_path(kind, source = nil)
    "/cdn/#{kind}/#{source}"
  end
end

# After
Padrino::Mailer.helpers do
  def asset_path(kind, source = nil)
    "/cdn/#{kind}/#{source}"
  end
end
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
  error. Pass a full header string, then the body, then the files:

```ruby
# Before
Mail.new { content_type :html; body '<p>Hello</p>' }

# After
Mail.new { content_type 'text/html; charset=UTF-8'; body '<p>Hello</p>' }
```

- **Logging:** mail sent directly with `Mail.deliver` is no longer written to
  Padrino's log.

--------------------------------------------------------------------------------

## 8. Caching

`padrino-cache` ships built-in `:LRUHash` (default), `:Memory`, and `:File`
stores and no longer depends on `moneta`.

- **Clear existing `:File` caches on deploy:** the built-in `:File` store names
  its files differently, so entries written by `0.19` are not read. Clear
  the cache once when you deploy, with `bundle exec padrino runner
  'MyApp::App.cache.clear'`, or delete your app's cache folder (for example
  `tmp/<app>/cache`).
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

## 9. Requests and Routing

### CSRF Protection Follows Sessions

An app with sessions on now checks a token on POST, PUT, PATCH and DELETE
requests, unless the app or `config/apps.rb` sets `protect_from_csrf`. Generated
projects set it, so most apps don't change. If yours doesn't:

- Padrino's form helpers add the token. In a form written by hand, call
  `csrf_token_field`; for JavaScript, put `csrf_meta_tags` in the layout and send
  the token in the `X-CSRF-Token` header.
- Pass `protect_from_csrf: false` to a form helper for a form that posts to
  another site.
- Don't cache a page that holds a token.
- In an app mounted with `cascade`, a request without a token gets a `403`, also one the
  app would have left to the next app.
- For requests from other servers, such as webhooks, leave their paths out:
  `set :protect_from_csrf, except: %r{\A/webhooks/}`.

To keep protection off, add `disable :protect_from_csrf` to each app; a subclass
doesn't take it from its parent. See
[CSRF Protection](/guides/controllers/csrf-protection "CSRF Protection").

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

## 10. Reloading in Development

An edit to a code file now loads all of the project again, as new classes: `models`,
`lib`, `config/apps.rb` and the applications. The rest of `config` still runs once, at
the start. This changes nothing in production.

```shell
$ grep -rnE "alias_method|subscribe|Thread.new|Padrino.use|reload!|Padrino::Reloader" app config lib models
```

In your project                                             | What to do
----------------------------------------------------------- | ----------------------------------------------------------
A value set on one of your classes in `config`              | Set it in `Padrino.after_load { ... }`
An application's setting in `config/boot.rb`                | Move it to the app's file or `config/apps.rb`
A gem that keeps one of your classes, such as a user class  | Give it the new one in `Padrino.after_load { ... }`
An event subscriber, a thread or a connection in `lib`      | Move it to `config/initializers`, which run once
An `alias_method` chain on a class of Ruby or a gem         | Use `prepend`; the chain now calls itself after an edit
`Padrino.use` with middleware that keeps data in memory     | Put it in `config.ru` with `use`
A session secret made up at boot                            | Read it from `SESSION_SECRET`, or each edit logs you out
A list from `ActiveRecord::Base.descendants` or `Sequel::Model.subclasses` | Name the models; the list can hold old copies
A file that a line in `config` requires only once, when a request first needs it | Add its folder ahead of `Padrino.load!`: `Padrino.dependency_paths << Padrino.root('services/**/*.rb')`
A folder that Zeitwerk or another autoloader loads          | Add `Padrino::Reloader.exclude << Padrino.root('services')` ahead of `Padrino.load!`

Here is the `alias_method` chain rewritten:

```ruby
# Before (lib/bang.rb)
class String
  alias_method :old_center, :center
  def center(*args)
    old_center(*args) + '!'
  end
end

# After
module Bang
  def center(*args)
    super + '!'
  end
end
String.prepend Bang
```

[Development Reloader](/guides/features/development-commands#development-reloader "Development Reloader")
shows what goes where, with an example of `Padrino.after_load`.

If you call the reloader yourself:

- `MyApp.reload!` loads all the code of the project, not only that application, and
  `Padrino.reload!` no longer calls each application's `reload!`. If you override
  `reload!`, move what you added to `Padrino.after_load`.
- Outside development, `MyApp.reload!` only logs a warning unless the app has
  `set :reload, true`. That setting makes each request take a lock and check the files
  for changes, at most once a second.
- `Padrino::Reloader::Storage` and `Padrino::Reloader.remove_feature` are gone. Use
  `Padrino.reload!` to load changed files and `Padrino.clear!` to unload the code.
- What `config/boot.rb` loads before `Padrino.load!` stays, so it needs no
  `Padrino::Reloader.exclude_constants`.
- A route, filter or middleware that `config/apps.rb` or `lib` adds to an application
  that doesn't reload (one from a gem, or with `disable :reload`) is added again on each
  edit. Add it in the application's own file, or in `config/initializers`.

--------------------------------------------------------------------------------

## 11. Existing Admin Panels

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
if Post.destroy posts

# After
if posts.map(&:destroy).all?
```

In `admin/controllers/accounts.rb` the line starts with `elsif`: change
`elsif Account.destroy accounts` to `elsif accounts.map(&:destroy).all?`.

### Texts of the Admin

The new admin's texts join the old ones under `padrino.admin`. If a page of yours calls
`pat` with a word that had no text, such as `pat(:add)` or `pat(:saved)`, it can now
show the new admin's text (`pat(:add)` says "New"). Put yours in a locale file, for
example under `padrino.admin.add`.

### New Admin Templates Are ERB-Only

New admins generated with `padrino g admin` always use ERB templates, even in a
Haml, Slim, or Liquid project (`padrino g admin -e haml` and `-e slim` stop with
a message). If your project overrides admin templates in
`generators/templates/`, those apply only to legacy admins; place overrides for
a `1.0` admin under `generators/templates/v2/`, mirroring the gem's
`templates/v2/` layout with `app/` and `assets/` copied whole.

--------------------------------------------------------------------------------

## Upgrading an Existing Admin

The new admin has search, filters and paging in its lists, a page for each record, forms
with the right field for each column, a look at what a deletion affects, light and dark
themes, and an account page for each person. The
[Admin Guide](/guides/features/padrino-admin "Admin Guide") shows it.

Your accounts and passwords stay as they are; people sign in once more. The pages are
generated anew, so what you changed in the old ones has to be moved by hand. Use one of
the two paths below, on a git branch.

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

    The first command starts with `Problem loading` your `config/boot.rb` and a long
    trace, because `config/apps.rb` still mounts the admin you just removed. It then
    creates the new one. Skip the `db:seed` step it suggests: your accounts are still in
    the database.

    In `.components`, remove `:admin_renderer:` if it is present.

3. Compare the new files with your old ones, and move over your own roles, fields
   and pages:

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

2. Start the app and compare `/admin` and `/admin_v2` side by side while you move
   over your own roles, fields and pages.

3. Commit, then put the new admin in the place of the old one:

    ```shell
    $ git rm -r admin public/admin
    $ mv admin_v2 admin
    $ mv public/admin_v2 public/admin
    $ ruby -pi -e 'gsub("AdminV2", "Admin"); gsub(" -a admin_v2", "")' admin/app.rb admin/controllers/*.rb admin/views/base/index.erb
    ```

4. In `config/apps.rb`, delete the line that mounts `AdminV2`.

5. In `.components`, rename `admin_v2: 2` under `:admin_ui:` to `admin: 2`, and remove
   `:admin_renderer:` if it is present, so that `padrino g admin_page` makes pages
   for the new admin.

6. Look for what is left of the old name, then start the app and open `/admin`:

    ```shell
    $ grep -rn "admin_v2\|AdminV2" admin public/admin config .components
    ```

### Moving Your Own Changes

In the old admin                                   | In the new one
-------------------------------------------------- | ------------------------------------------------
`@post` in a controller or view                    | `@record`; the records of a list are in `@list.records`
`Post.new(params[:post])`, `@post.update(...)`     | `admin_save(@record, params[:post])`
A field in `_form`                                 | The field, and its name in `fields` at the top of the controller
A column in the table of `index`                   | A line in `columns` at the top of `index.erb`
A value the controller sets before saving          | `@record.account = current_account`, ahead of `admin_save`

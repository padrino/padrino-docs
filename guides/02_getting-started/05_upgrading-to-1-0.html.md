---
chapter: Getting Started
title: Upgrading from 0.16 to 1.0
---

# Upgrading from 0.16 to 1.0

This guide covers upgrading an existing Padrino application from `0.16.x` to
`1.0`. Each section lists only the changes that can require action in your
application, most common first.

**Recommended path:** upgrade to **`0.19.0` first**, run your test suite and
boot the app in development and production until no Padrino deprecation
warnings appear, and then upgrade to **`1.0`**. Padrino `0.19` prints a
one-time warning for each deprecation that `1.0` removes.

--------------------------------------------------------------------------------

## Before You Start: Ruby and Rack

Check your Ruby and Rack versions before changing `Gemfile`:

```shell
$ ruby -v
$ bundle info rack sinatra rackup
```

- **Ruby:** `>= 2.7.8` (Ruby 3.3 or newer recommended). On Ruby 4.0+, `ostruct`
  and `cgi` are no longer default gems; add `gem 'ostruct'` or `gem 'cgi'` to
  your `Gemfile` if your app uses them.
- **Rack:** Padrino `0.19` and `1.0` require `rack >= 3.1`, `sinatra ~> 4`, and
  `rackup ~> 2.1`. If your `Gemfile` pins `rack` to `3.0`, loosen it to
  `gem 'rack', '~> 3.1'` (or remove the pin) before updating.

Upgrade in two steps:

```ruby
# Step 1: get clean on 0.19
gem 'padrino', '~> 0.19.0'
```

```shell
$ bundle update padrino rack
$ bundle exec padrino rake test
```

Once your tests pass and your app boots with no deprecation warnings, move to
`1.0`:

```ruby
# Step 2: move to 1.0
gem 'padrino', '~> 1.0'
```

```shell
$ bundle update padrino
$ bundle exec padrino rake test
```

--------------------------------------------------------------------------------

## 0.16 to 0.17

- **If your app uses `padrino-admin` access control rules:** string paths in
  `role.allow` and `role.protect` no longer treat regex syntax as regular
  expressions and now match on path boundaries (`/posts` matches `/posts`,
  `/posts/...`, and `/posts.json`, not `/posts_admin`). Pass a `Regexp` for
  pattern matching and list sibling prefixes explicitly:

```ruby
role.allow %r{\A/posts/\d+}
role.allow '/posts_admin'
```

- **If your app uses `CGI::Cookie`, `CGI.parse`, or other full `cgi` APIs on
  Ruby < 4.0:** Padrino now requires `cgi/escape` instead of `cgi`. Add
  `require 'cgi'` where your app needs it.

- **If your app renders `link_to` or `form_tag` with custom URL schemes** (such
  as `sms:` or a native app scheme): schemes other than `http`, `https`,
  `mailto`, `tel`, and `ftp` now render as `#`. Render plain HTML tags if you
  intentionally emit another scheme.

- **If your app reloads outside development** (`enable :reload`,
  `Padrino.reload!`, or `reload!` in the console): add
  `Padrino::Reloader.enabled = true` in `config/boot.rb` before
  `Padrino.load!`, otherwise changes to `lib/`, `models/`, and prerequisites are
  skipped.

- **If your project uses DataMapper, MongoMapper, CouchRest, Ripple,
  Mongomatic, Compass, or ExtCore:** their generators and rake tasks were
  removed. Switch ORMs (`bundle exec padrino g component --orm=sequel`,
  `activerecord`, or `mongoid`) and update `PadrinoTasks.use(...)` in
  `Rakefile`.

- **Optional for `0.16` projects using Active Record 7.2+ or Minitest:**
  upgrading to `0.17+` fixes `rake ar:migrate` schema dumping on Active Record
  7.2+/8.x. If you generated model tests on `0.16`, check that
  `test/models/*_test.rb` requires `'/../test_config.rb'` (not
  `'/../../test_config.rb'`). In `config/apps.rb`, you can also change
  `set :protect_from_csrf, true` to
  `set :protect_from_csrf, Padrino.env != :test` so test requests do not need a
  CSRF token.

--------------------------------------------------------------------------------

## 0.17 to 0.18

- **If your project has a generated `padrino-admin` app (important security
  fix):** `0.16` and `0.17` generated a development login bypass. Delete the
  `elsif Padrino.env == :development && params[:bypass]` branch (four lines)
  from `admin/controllers/sessions.rb` and the bypass checkbox from
  `admin/views/sessions/new.*`. If you use Mongoid, anchor the email lookup in
  `models/account.rb`:

```ruby
where(email: /\A#{Object::Regexp.escape(email)}\z/i)
```

- **If your app uses `before` / `after` path filters, `except:` paths,
  `protect_from_csrf except:`, or admin `protect` Regexps:** paths are now
  matched decoded and across format/trailing-slash forms:
  - Write filter and `except:` paths as decoded strings (`before('/café')`, not
    `before('/caf%C3%A9')`). An `except:` string containing `%XX` exempts
    nothing; name the route instead (`except: :name`).
  - Check `protect_from_csrf except:` Regexps such as `/\.json\z/` or
    `%r{\A/hooks/}`: a Regexp must now match every decoded/format-stripped form.
    List exact decoded strings (`except: ['/hooks/stripe']`), or set
    `enable :allow_disabled_csrf` on the app and `csrf_protection: false` on the
    route.
  - Guard path filters that redirect to a format or trailing slash
    (`before('/feed') { redirect '/feed.rss' unless request.path_info == '/feed.rss' }`)
    so they do not loop.
  - Check `padrino-admin` `protect` Regexps and add `role.allow` for any path
    that should stay accessible.

- **If a sub-mounted app (such as `/admin`) has a route with the same path as a
  file in `public/`:** sub-mounted apps now fall back to shared `public/` files
  before routes (and without running filters). Remove or rename the colliding
  file in `public/`, or set a separate `:public_folder` on that app.

- **If your app defines routes after a nested `controller` block:** those routes
  no longer inherit the outer controller's prefix, conditions, or filters. Move
  them inside the outer `controller` block if they depended on that behavior.

- **If your app uses `parent:` routes with `-ss` or `-sis` words without
  ActiveSupport** (`status`, `address`, `class`, `process`, `analysis`, `basis`):
  `Padrino::Inflections.singularize` no longer drops the trailing `s`, so
  `parent: :status` now uses `params[:status_id]` (was `:statu_id`).

- **If your app sets `:host_authorization` (Sinatra 4.1+):** Padrino now
  enforces `set :host_authorization, permitted_hosts: [...]` and returns `403`
  for unlisted hosts. Verify your permitted hosts list before deploying.

- **If your project uses MiniRecord, Dynamoid, Ohm, or Less:** their generator
  components were removed. Switch to `activerecord`, `sequel`, or `mongoid` (and
  `sass`, `scss`, or `tailwind`), and replace `PadrinoTasks.use(:minirecord)`
  with `PadrinoTasks.use(:activerecord)` in `Rakefile`.

--------------------------------------------------------------------------------

## 0.18 to 0.19

After running `bundle update padrino rack`, work through this checklist and then
clear every deprecation warning before moving to `1.0`.

- **Update `session_secret` in `config/apps.rb`:** projects generated on `0.16`
  and `0.17` hardcode the secret in `config/apps.rb`. In `0.19`, booting in
  production prints a warning; in `1.0`, it refuses to boot. Generate a new
  secret with `bundle exec rake secret`, set `SESSION_SECRET` to it in
  production, and change only the quoted value in `config/apps.rb`:

```ruby
set :session_secret, ENV.fetch('SESSION_SECRET') { 'current value' }
```

- **Check `.js` MIME types for Rack 3.1:** `content_type :js` now sends
  `text/javascript` instead of `application/javascript`, and `provides: :js` /
  `accepts: :js` match `text/javascript`. Update clients and tests, or list both
  for legacy clients:

```ruby
get :script, provides: [:js, 'application/javascript'] do
  # ...
end
```

- **If your app calls String inflection methods (`pluralize`, `underscore`,
  `camelize`, `classify`, `constantize`) or `Padrino::Generators` at runtime:**
  `padrino` and `padrino-admin` no longer load `padrino-gen` into your app.
  Replace those calls with `Padrino::Inflections.pluralize(str)` (etc.), or add
  `require 'active_support/core_ext/string/inflections'` (Active Record already
  loads it). Add `require 'padrino-gen'` if you use `Padrino::Generators`
  outside generators.

- **If your app uses `OpenStruct` or `Padrino.config`:** `Padrino.config` is
  now a plain object and `padrino-core` no longer loads `ostruct`. Add
  `require 'ostruct'` (and `gem 'ostruct'` on Ruby 4.0+) if your app uses
  `OpenStruct`. Access keys that collide with Object or Padrino methods with
  brackets (`Padrino.config[:logger]`, not `Padrino.config.logger`).

- **If your app uses `erubis` or removed servers (`mongrel`, `spider-gazelle`,
  `trinidad`):** replace `gem 'erubis'` with `gem 'erubi'`, delete any
  `set :erb, engine_class: Padrino::Rendering::SafeEruby`, and note that ERB
  blocks that write nothing now return their last value. Replace removed server
  gems in `Gemfile` (and `-a` flags) with `puma`, `thin`, `falcon`, or
  `webrick`.

- **If your project uses removed generator components (`mysql-gem`, `bacon`,
  `shoulda`, `dojo`, `mootools`, `prototype`) or deprecated `rr`:**
  - `mysql-gem`: replace `gem 'mysql'` with `gem 'mysql2'`, switch
    `config/database.rb` to `adapter: 'mysql2'` (or `mysql2://`), and set
    `:adapter: mysql2` in `.components`.
  - `bacon` / `shoulda`: run `bundle exec padrino g component --test=minitest`
    (or `rspec` / `testunit`), remove `gem 'bacon'` or `gem 'shoulda'` from
    `Gemfile`, and re-run `padrino g component -m <mock>` if you use a mock
    library.
  - `dojo` / `mootools` / `prototype`: existing files keep working; switch with
    `bundle exec padrino g component --script=ujs` (or `htmx`, `jquery`) and
    update layout script tags.
  - `rr`: switch with `bundle exec padrino g component -m mocha` or your test
    framework's built-in mocks.

- **If your view tests or CSS/JS select `<script>` / `<link>` by `type` or
  `input[type=datetime]`:**
  - `javascript_include_tag` and `stylesheet_link_tag` omit `type="text/javascript"`
    and `type="text/css"` unless you pass `type:`. Match by `src`, `href`, or
    `rel` instead.
  - `datetime_field_tag` and `datetime_field` render `type="datetime-local"`
    with local wall-clock values (`2000-04-01T12:00:00`, no timezone). Update
    selectors, apply timezone when parsing submitted values, and pass `step: 1`
    (or `step: 'any'`) when `min` or the value includes seconds.

- **If your app uses `padrino-admin` or `Padrino::Auth`:**
  - `set_current_account` rotates the CSRF token on login, logout, and account
    switch. Pages that log in or out over XHR must read the new `csrf_token` or
    reload.
  - `redirect_back_or_default` rejects absolute URLs in `session[:return_to]`;
    store `request.fullpath` instead of `request.url`.
  - Without `login_page`, logged-in unauthorized accounts now get `403` instead
    of `401`.
  - `Padrino::Admin::AccessControlError` is now `Padrino::Auth::Error` (update
    checks on class name or message). If sessions are disabled, add
    `enable :sessions` or define `current_account_from { ... }`.

- **If your app uses `padrino-cache` page caching (`cache: true`):** default
  keys are now namespaced (`"@<digest>#{PATH_INFO}"`). Clear old cached pages
  after upgrading. Replace direct `App.cache.delete(path)` calls with
  `expire('/foo')` / `expire(:route, id)` or an explicit `cache_key`. For
  rolling deploys with a shared store (Redis, Memcached, File), set
  `set :cache_namespace, ENV['RELEASE']`.

- **If your app has `after` filters:** `after` filters now run on `error` and
  `not_found` responses (and default Sinatra 404/500 pages). Start a filter with
  `next if response.status >= 400` to skip error pages, and do not read `flash`
  in cascading 404 responses.

- **If your app uses `params:` whitelisting, nested controllers, or `pass`:**
  - `params: nil` on a controller now blocks all non-captured params (use
    `params: true` or omit it to disable filtering).
  - Nested `controller` blocks inherit the outer controller's `params:` and
    `conditions:` (override with `params: true` or `conditions: { ... }`).
  - Nested `params:` collections require digit keys (`persons[0][name]`) or
    arrays (`persons[][name]`), not arbitrary string keys; `String` entries keep
    only strings; `params:` filters nested hashes in place (copy with
    `Padrino::Utils.deep_dup` in a `before` filter if needed).
  - Route params, splats, and `provides:` formats are percent-decoded once (stop
    double-encoding values in clients), and `{name}` captures win over query or
    body values.
  - On `pass`, app-level `before` filter changes to `params` carry over to the
    next route; route or controller-level top-level `params` changes do not.

### Clear All 0.19 Deprecation Warnings Before Moving to 1.0

Boot your app in development and production-like mode (`RACK_ENV=production`)
and run your full test suite. Fix every Padrino deprecation warning before
changing `Gemfile` to `1.0` — each one corresponds to a removal in the next
section.

--------------------------------------------------------------------------------

## 0.19 to 1.0

If your app already runs on `0.19` with zero deprecation warnings, moving to
`1.0` should be quick. Verify every item below:

- **Removed shims and environment variables:**
  - Delete any `Padrino.set_encoding` calls.
  - Replace `PADRINO_ENV` (env var or constant) with `RACK_ENV`. If `RACK_ENV`
    is unset and `PADRINO_ENV` is set to anything other than `development`,
    Padrino `1.0` refuses to start.
  - Replace `VERSION=...` on migration rake tasks with `MIGRATION_VERSION=...`
    (for example `bundle exec padrino rake db:migrate MIGRATION_VERSION=2`; an
    integer `VERSION` without `MIGRATION_VERSION` aborts the task).
  - Replace `settings.images_path` with
    `File.join(settings.public_folder, 'images')` (or `set :images_path`
    yourself).
  - Remove `AS_VERSION`; explicitly `require` the ActiveSupport core extensions
    your app uses before loading Padrino.

- **`Kernel#logger` is now private:** calling bare `logger` still works inside
  apps, models, and classes, and `MyApp.logger`, `settings.logger`, and Active
  Record model `Model.logger` still work. Replace `obj.logger` on objects that
  do not define their own `logger` — notably Sequel models (`Post.logger`) —
  with `Padrino.logger`:

```ruby
# Before
Post.logger.info('saved')

# After
Padrino.logger.info('saved')
```

- **Removed top-level constants, core extensions, and `sanitize_html`:**
  - `SafeBuffer` → `Padrino::SafeBuffer`
  - `FileSet` → `Padrino::FileSet`
  - `String#colorize` / `String::Colorizer` →
    `Padrino::Colorizer.colorize(text, color, mode)` (and
    `Padrino::Colorizer::COLORS` / `MODES`)
  - `Module#_orig_klass_name` →
    `Module.instance_method(:name).bind(mod).call` (or `mod.name`)
  - `sanitize_html` helper → `escape_html` (or `h`)
  - **If your `Gemfile` still lists the old `padrino-flash` gem:** remove it
    (it references `FileSet` and fails to load; flash is built into
    `padrino-core`). Add `enable :sessions` if that gem was enabling sessions,
    replace `flash_message` / `flash_messages` with
    `flash_tag :notice, :error`, translate symbols before assigning
    (`flash[:notice] = t(:saved)`), use `flash.key?` instead of `has_key?` /
    `include?`, and read a value before `flash.delete`.

- **Haml 5 support removed:** upgrade to `haml >= 6` (or remove `haml` from your
  `Gemfile`). Loading `padrino-helpers` with Haml `< 6` in the bundle raises an
  error even if your app does not render Haml templates. Haml 6 no longer
  HTML-escapes `#{...}` inside any filter (`:javascript`, `:plain`, `:markdown`
  and so on), so a value a user can change would reach the page as raw HTML. Keep
  such values out of filters: write normal Haml for text, and pass values to
  JavaScript in a `data-` attribute. See
  [Template Rendering](/guides/controllers/rendering "Template Rendering").

- **Haml 5's own view helpers are gone with it:** `haml_tag`, `haml_concat`,
  `capture_haml`, `list_of`, `surround`, `precede`, `succeed` and
  `find_and_preserve` don't exist in a Padrino app on Haml 6 or later, and a
  view that calls one raises `NoMethodError`. Replace `capture_haml` with
  `capture_html`, print the result of `content_tag` with `=` instead of using
  `haml_tag` or `haml_concat`, and write the others out in the template.

- **Hamlit support removed:** replace the `hamlit` gem with `haml >= 6`, or
  remove it if your app does not use it. Loading `padrino-helpers` with
  `hamlit` in the bundle raises an error. The output handler class
  `Padrino::Helpers::OutputHelpers::HamlitHandler` is now `HamlHandler`.

- **ORM version floors:** upgrade to `activerecord >= 6.0` (`>= 7.1` with
  Trilogy), `activesupport >= 6.0`, and `mongoid >= 7.0` before moving to `1.0`
  (Sequel remains unpinned).

- **Session secret enforced in production:** set `SESSION_SECRET` in production
  to a new value (`bundle exec rake secret` prints one). An app whose session
  secret is a quoted string in `config/apps.rb` or the app file refuses to boot,
  and so does one that keeps sessions in a cookie with an empty secret or an empty
  `legacy_hmac_secret:`.
  Wherever a secret is written without reading that variable, change only the
  quoted value to `ENV.fetch('SESSION_SECRET') { 'current value' }`. That includes
  `secret:` and `secrets:` in `set :sessions`; remove older secrets listed in
  `secrets:`, and `legacy_hmac_secret:`. Don't move the old secret into the
  variable: with a new one, users have to sign in again.

- **CSRF protection defaults on whenever sessions are enabled:** apps that
  enable `sessions` without setting `protect_from_csrf` now protect `POST`,
  `PUT`, `PATCH`, and `DELETE` requests by default. Either send CSRF tokens
  (Padrino's form helpers include them automatically; `csrf_token` returns the
  value) or explicitly add `disable :protect_from_csrf` if you do not want it. For
  a form that posts to another site, pass `protect_from_csrf: false` to the form
  helper, so that it doesn't send the token there.

- **If your app uses `padrino-cache`:** `moneta` becomes an optional dependency.
  - With the `:File` store, call `cache.clear` once when you deploy, or delete the
    folder that `set :cache` names in `app/app.rb` (`tmp/demo/app/cache` for
    `Demo::App`). Files written by earlier versions are no longer read.
  - Add `gem 'moneta'` to your `Gemfile` if you use any other store (such as
    `:Redis`, `:Memcached`, or `:Mongo`), a Moneta option such as `:serializer`,
    or something only Moneta's own stores do: `with`, `values_at`, `merge!`, or
    `:prefix` on a single call, which the built-in stores refuse. For
    those, also set the store yourself, for example
    `set :cache, Moneta.new(:File, dir: Padrino.root('tmp', 'cache'), expires: true)`.
  - Counters (`increment`, `decrement`) and values stored with `raw: true` now
    follow the store's time limit, where they used to stay for good. To keep one,
    pass `expires: false` on the call that creates it:
    `Padrino.cache.increment('hits', 1, expires: false)`.

- **If your app sends mail with `padrino-mailer`:** Padrino's additions moved from
  `Mail::Message` and `Mail::Part` to its own `Padrino::Mailer::Message` and
  `Padrino::Mailer::Part`. Mail built with `mailer`, `email` and `deliver` needs no
  change. Otherwise:
  - Remove any `require 'padrino-mailer/ext'`; `require 'padrino-mailer'` is
    enough.
  - Replace `message.class == Mail::Message` with `message.is_a?(Mail::Message)`.
  - If you defined a method on `Mail::Message` or `Mail::Part` to replace one of
    Padrino's helpers (such as `asset_path`), move it to a module and include that in both
    `Padrino::Mailer::Message` and `Padrino::Mailer::Part`, which renders the parts
    of a multipart message. Until you do, mail goes out with Padrino's own helper
    and no error. Other helpers you added to `Mail::Message` still work.
  - Replace `Mail::Message.new(app)` with `Padrino::Mailer::Message.new(app)`, and
    use `Padrino::Mailer::Part.new` for a `Mail::Part.new` that renders a template
    or takes a content type such as `:html`.
  - Attachments, other parts the `mail` gem makes itself, and mail you read with
    `Mail.read` or `Mail.new` return the header's text from `content_type`, not a
    symbol such as `:html`. Compare `mime_type` with `'text/html'` instead.
  - In mail you build yourself with `Mail.new` or `Mail.deliver`, replace
    `content_type :html` with `content_type 'text/html; charset=UTF-8'`. The `mail`
    gem doesn't know the symbol, and sends the message as plain text without an
    error.
  - Mail sent with the gem's own `Mail.deliver` is no longer written to Padrino's
    log.

- **If a route sets a content type and then calls `pass`:** the next route no
  longer inherits it, whether it came from `content_type`, `provides:`, or a
  controller's `before` filter. Set `content_type` in the route that answers.

- **If your app has an admin panel:** existing 0.18 and 0.19 admins keep
  working (including Haml and Slim views while their renderer gem stays in your
  `Gemfile`). With Active Record, "delete selected" in those admins says it
  worked but deletes nothing, or fails when one record is selected. To fix it,
  edit `destroy_many` in each `admin/controllers/*.rb`: replace
  `Post.destroy posts` with `posts.map(&:destroy).all?`, and in `accounts.rb`
  replace `Account.destroy accounts` with `accounts.map(&:destroy).all?`. New admins generated with `padrino g admin` use
  ERB templates and Bootstrap 5.3; see
  [Upgrading an Existing Admin](#upgrading-an-existing-admin) below when you
  want to migrate an existing admin.

- **If your app calls `MyApp.reload!` outside development:** apps outside
  development now load without reloader tracking and ignore `MyApp.reload!` with
  a warning unless you set `set :reload, true` on the app or
  `Padrino::Reloader.enabled = true` before `Padrino.load!`.

--------------------------------------------------------------------------------

## Upgrading an Existing Admin

Existing 0.18 and 0.19 admins continue to work after upgrading to Padrino 1.0 —
including Haml and Slim views, as long as the renderer gem stays in your
`Gemfile`. You do not have to regenerate your admin right away.

When you want the 1.0 Bootstrap 5.3 admin (dashboard cards, list paging,
sorting, and search, show pages, typed form fields, and `/admin/profile`), pick
one of the two paths below on a git branch.

If your project has its own admin templates in `generators/templates/`, those
apply only to the older admin. Put templates for a 1.0 admin in
`generators/templates/v2/`, laid out like the gem's `templates/v2/`, and copy the
`app/` and `assets/` folders whole.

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

    The first command may print `Problem loading config/boot.rb`, because
    `config/apps.rb` still mounts the admin you just removed. It then creates the
    new one and finishes normally. Skip the `db:seed` step it suggests: your
    accounts are still in the database.

    In `.components`, remove `:admin_renderer:` if it is there.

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

1. Create a branch and generate the 1.0 admin under a temporary name:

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
   commands generate 1.0 ERB views.

6. Start the app and verify `/admin`.

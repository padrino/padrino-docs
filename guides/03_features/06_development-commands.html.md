---
chapter: Features
title: Development Commands
---

# Development Commands

## Logging

Padrino comes with its own logger. By default it writes to `STDOUT` in
development, to `log/production.log` in production, and nowhere in test.

To use the logger within a Padrino application, simply refer to the `logger`
method accessible within your app and any controller or views:

```ruby
# controllers/example.rb
Demo::App.controllers do
  get('/test') { logger.info 'This is a test' }
end
```

`Kernel#logger` is private: call `logger` without a receiver inside apps,
models, and other classes, and call `Padrino.logger` instead of calling
`.logger` on objects without their own `logger` method (such as Sequel models).
Padrino application classes keep a public `logger` of their own, so
`MyApp.logger` and `settings.logger` continue to work.

The logger supports the levels `fatal`, `error`, `warn`, `info`, `debug` and
`devel`, through `logger.info`, `logger.warn`, et al.

Each environment has its own settings in `Padrino::Logger::Config`. Change them
in `config/boot.rb` before `Padrino.load!`:

```ruby
# config/boot.rb
Padrino::Logger::Config[:development][:stream] = :to_file
Padrino::Logger::Config[:production][:log_level] = :info
Padrino.load!
```

Option             | Default                                   | Description
------------------ | ----------------------------------------- | -----------------------------------------------------------------
`log_level`        | `:debug`, `:warn` in production           | lowest level written, from `:fatal` down to `:devel`
`stream`           | `:stdout`, `:to_file` in production, `:null` in test | `:to_file`, `:stdout`, `:stderr`, `:null` (discard) or any IO object
`log_path`         | `log/<environment>.log`                   | file or folder for `:to_file`, relative to the project root; a folder gets `<environment>.log`
`format_datetime`  | `'%d/%b/%Y %H:%M:%S'`, none in development | `strftime` format of the timestamp
`format_message`   | `'%s - %s %s'`                            | format of the level, timestamp and message
`log_static`       | `false`                                   | also log requests for static files
`colorize_logging` | `true`                                    | add ANSI colors; set it to `false` for plain log files
`auto_flush`       | `true`                                    | write each message at once; when `false`, call `logger.flush`
`source_location`  | `false`                                   | prefix each message with the file and line that logged it

The `PADRINO_LOG_LEVEL` environment variable changes the level for one run, for
example `PADRINO_LOG_LEVEL=debug`. With the name of an environment it uses that
environment's settings instead: `PADRINO_LOG_LEVEL=test` silences the log. Any other
name falls back to the production settings.

Gems that log to a Ruby `Logger` can use Padrino's: give them `Padrino.logger`.

You can also replace the logger, for example with one from Ruby's standard
library. The settings above then no longer apply:

```ruby
# config/boot.rb
require 'logger'
Padrino.logger = Logger.new($stdout)
Padrino.load!
```

For more information about the logger, check out our
[Logger RDoc](http://www.rubydoc.info/github/padrino/padrino-framework/Padrino/Logger
"Logger RDoc").

--------------------------------------------------------------------------------

## Development Reloader

In development you don't restart the server after an edit: the next request uses the
new code. Padrino looks for changes at the start of a request, at most once a
second.

If any code changed, Padrino loads all of the project again: `models`, `lib`,
`config/apps.rb` and the applications. An edited locale file is only read again. If
the new code raises an error, the page shows it until you fix it.

The rest of the `config` folder runs only once, when the server starts, so restart
after an edit there. After a migration, save any code file (not a view) to use a new
column.

That makes `config/initializers` the place for code that must run once, such as an
event subscriber or a connection: in `lib` it would be added again on each edit. To
change a method of a gem's class, use `prepend`, not an `alias_method` chain, which
calls itself after an edit.

All your classes are new after an edit, without what was set on them from outside.
What is outside `models`, `lib` and the applications keeps the old ones. So give
both what they need in a block that runs at the start and after each reload:

```ruby
# config/initializers/reload.rb
require 'mail' # for the interceptor below

Padrino.after_load do
  # a value on a class of lib
  Pay.key = ENV['PAY_KEY']

  # a gem that keeps one of your classes (rake ar:migrate doesn't load the models)
  SomeGem.user_class = Account if defined?(Account)

  # a gem that keeps a list of them
  Mail.unregister_interceptor(@tagger) if @tagger
  Mail.register_interceptor(@tagger = SubjectTagger)
end
```

- The block can't wait for an answer from your own server: requests wait until it ends.
- Settings for one application go in its `app.rb` or in `config/apps.rb`.
- An object made from one of your classes goes in `lib`, not in an initializer:
  `CLIENT = ApiClient.new(ENV['API_KEY'])`.
- Middleware that keeps something in memory, such as `Rack::Session::Pool`, goes in
  `config.ru`. `Padrino.use` builds it again after each edit.
- If another autoloader such as Zeitwerk loads a folder of the project, take that
  folder out in `config/boot.rb`, ahead of `Padrino.load!`:
  `Padrino::Reloader.exclude << Padrino.root('services')`. An edit there then needs
  a restart.
- To leave an application as it is while you edit, put `disable :reload` in its
  `app.rb`. An edit to its files then needs a restart.

--------------------------------------------------------------------------------

## Gemfile Dependency Resolution

Padrino has native support for `bundler` and the Gemfile system. If your Padrino
application was generated with `padrino g`, a Gemfile has already been created
for your application. This file will contain a list of all the dependencies for
our application.

```ruby
# Gemfile
source 'https://rubygems.org'
gem 'rake'
gem 'padrino', '0.19.0'
```

This manifest file uses the standard `bundler` gem syntax of which details can
be found in the [Bundler Website](http://bundler.io/ "Bundle Website").

This gem allows us to place all our dependencies into a single file. Padrino
will then automatically require all necessary files (if they exist on the
system).

If the dependencies are not on the system, run `bundle install` within the
application root. To keep the gems inside the project, run
`bundle config set --local path vendor/bundle` first. Note that this is all
possible without any further effort than adding the Gemfile (or having this
generated automatically with generators explained later).

--------------------------------------------------------------------------------

## Auto Load Paths

Padrino also intelligently supports requiring useful files within your
application automatically and provides functionality for easily splitting up
your application into separate files. Padrino automatically requires
`config/database.rb` as a convention for establishing database connection. Also,
any files within the `lib` folder will be required automatically by Padrino.

This is powered by the fact that Padrino will automatically load (and reload)
any directory patterns within the dependency paths. Additional directory
patterns can be added by appending to `Padrino.dependency_paths` before
`Padrino.load!`:

```ruby
# config/boot.rb
Padrino.dependency_paths << Padrino.root('custom_folder/*.rb')
Padrino.load!
```

This will instruct Padrino to load these files in every environment (and reload
them in development when changes are detected). They load after
`config/apps.rb`, so code your app classes use while loading (`helpers`,
`register`) belongs in `lib/` instead. By default, the load path
contains certain paths known to contain important files such as controllers,
mailers, models, urls, and helpers.

The order of the files rarely matters: when a file needs a class that isn't
loaded yet, Padrino loads the others first and then runs that file again from
the top. For a model, that second run can add block callbacks and validations a
second time, so name other models inside a method or a block rather than directly
in the class body:

```ruby
# models/post.rb
class Post < ActiveRecord::Base
  after_create { Notifier.post_created(self) }

  # Runs the file twice if user.rb hasn't loaded, and the callback with it:
  #   AUTHOR_CLASS = User
  def self.author_class
    User
  end
end
```

--------------------------------------------------------------------------------

## Terminal Commands

Padrino also comes equipped with multiple useful terminal commands which can be
activated to perform common tasks such as starting / stopping the application,
executing the unit tests or activating an irb session.

The following commands are available:

```shell
# starts the app server (non-daemonized)
$ padrino start
# starts the app server (daemonized) with given port, environment and adapter
$ padrino start -d -p 3000 -e development -a thin

# Stops a daemonized app server
$ padrino stop

# Bootup the Padrino console (irb)
$ padrino console

# Run/List tasks
$ padrino rake -T

# Run piece of code in the context of Padrino (with given environment)
$ padrino runner 'puts Padrino.env' -e development

# Run Ruby file in the context of Padrino
$ padrino r script/my_script.rb
```

Since Ruby 4.0, irb is a bundled gem, so `padrino console` can only load it
when your Gemfile lists it. Without it, the console stops with a message saying
so. Add it and run `bundle install`:

```ruby
# Gemfile
gem 'irb'
```

The last command "padrino rake" look for rake files in:

- `lib/tasks/**/*.rake`
- `tasks/**/*.rake`
- `test/test.rake`
- `spec/spec.rake`

In this way you can customize project tasks.

Using these commands can simplify common tasks making development that much
smoother.

Set the environment with `RACK_ENV` (`PADRINO_ENV` has been removed; when
`RACK_ENV` is unset, Padrino refuses to start if `PADRINO_ENV` names a
non-development environment) and migration versions with `MIGRATION_VERSION`
(an integer in `VERSION` without `MIGRATION_VERSION` stops the migration task).
`Padrino.set_encoding`, the default `images_path` setting (use
`File.join(settings.public_folder, 'images')` or `set :images_path` yourself),
and `AS_VERSION` (require the ActiveSupport extensions your app uses before
Padrino) have been removed.

--------------------------------------------------------------------------------

## Special Folders

Padrino load these paths:

```shell
# special folders
project/lib
project/models
project/shared/lib
project/shared/models
project/each_app/models
```

This mean that you are free to store for example `models` where you prefer, if
you have two or more apps with same models you can use `project/shared/models`
or `root/models`.

If you have only one app you can still use `project/app/models`. `padrino g model`
writes to `project/models` unless you pass `--app`.

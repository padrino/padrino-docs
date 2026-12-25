---
chapter: Generators
title: Projects
---

# Projects

The usage for the project generator is quite simple:

```shell
$ padrino g project <app_name> --root </path/to/create/app> --<component-name> <value>
```

The simplest possible command to generate a base application would be:

```shell
$ padrino g project demo_project
```

This would construct a Padrino application DemoProject (which extends from
`Padrino::Application`) inside the folder `demo_project` at our current path.
Inside the application there would be configuration and setup performed for the
default components.

You can also define specific components to be used:

```shell
$ padrino g project demo_project -t rspec -e haml -m mocha -s jquery -d sequel -c sass
```

You can also instruct the generator to skip a certain component to avoid using
one at all (or to use your own):

```shell
$ padrino g project demo_project --test none --renderer none
```

You can also specify an alternate name for your core application using the
`--app` option:

```shell
$ padrino g project demo_project --app alternate_app_name # alias -n
```

The generator uses the `bundler` gem to resolve any application dependencies
when the application is newly created. The necessary bundler command can be
executed automatically through the generator with:

```shell
$ padrino g project demo_project --bundle # alias -b
```

This can also be done manually by running `bundle install && bundle binstubs --all`
in the terminal at the root of the generated application.

For more examples of using the project generator in common cases, check out the
[Basic Projects](/guides/getting-started/basic-projects "Basic Projects") guide.

The generator framework within Padrino is extensible and additional components
and tools can be added easily. This would be achieved through forking our
project and reading through the code in `padrino-gen/lib/padrino-gen/generators/project.rb` and the
setup instructions inside the relevant files within
`padrino-gen/lib/padrino-gen/generators/components/`. We are happy to accept pull requests for
additional component types not originally included (although helping us maintain
them would also be appreciated).

## Options

The project generator has several available configuration options:

Option           | Default | Aliases | Description
---------------- | ------- | ------- | ------------------------------------------------
bundle           | false   | -b      | execute bundler dependencies installation
root             | .       | -r      | the root destination path for the project
dev              | false   | none    | use edge version from local git checkout
app              | nil     | -n      | specify app name different from the project name
tiny             | false   | -i      | generate tiny project skeleton
lean             | false   | -l      | generate a lean project without apps
api              | false   | none    | generate a minimal project for APIs
template         | nil     | -p      | generate the project from a template
gem              | false   | -g      | generate the project as a mountable gem (see [Mounting an App from a Gem](/guides/features/mounting-applications#mounting-an-app-from-a-gem))
adapter          | sqlite  | -a      | specify orm db adapter (sqlite, mysql, mysql2, trilogy, postgres)
migration\_format | number  | none    | format for migrations (number, timestamp)

The available components and their default options are listed below:

Component  | Default | Aliases | Options
---------- | ------- | ------- | ---------------------------------------------------------------------------------------
server     | puma    | none    | **puma** (recommended), webrick (no C compiler needed), thin, falcon (fiber-based, Ruby 3.0+)
orm        | none    | -d      | mongoid, activerecord, sequel
test       | none    | -t      | cucumber, testunit, rspec, minitest
script     | none    | -s      | jquery, vite, htmx, ujs
renderer   | none    | -e      | erb, haml, slim, liquid
stylesheet | none    | -c      | sass (Dart Sass), scss (Dart Sass), tailwind
mock       | none    | -m      | mocha, rr (deprecated; use mocha)

Note: Be careful with your naming when using generators and do not have your
project name, or any models or controllers overlap. Avoid naming your app
"Posts" and then your controller or subapp with the same name.

`--server` only accepts Padrino's supported servers (`thin`, `puma`, `falcon`,
`webrick`); an unknown server name stops with an error before any files are
written. To use another Rack server, generate the project with a supported
server and replace the server gem in its `Gemfile` afterwards.

On Ruby 4.1, choose a server other than `thin` for now: `bundle install` can't compile
the current release (1.2.7) of EventMachine, the gem it runs on.

## Examples

**Generate a project with a different application name from the project path**

```shell
$ padrino g project my_project -n blog
```

This will generate the project at path `my_project/` but the applications name
will be **Blog**.

**Generate a project with mongoid and run bundler after**

```shell
$ padrino g project your_project -d mongoid -b
```

**Generate a project with minitest and mocha mocking**

```shell
$ padrino g project your_project -t minitest -m mocha
```

**Generate a project with sequel with mysql**

```shell
$ padrino g project your_project -d sequel -a mysql
```

**Generate a project with Vite and Tailwind CSS**

```shell
$ padrino g project your_project -s vite -c tailwind -e haml
```

Both components also work on an existing project, e.g.
`padrino g component -s vite` or `padrino g component -c tailwind`. See
[Vite](#vite) and [Tailwind CSS](#tailwind-css) below for what they set up.

**Generate a tiny project skeleton**

```shell
$ padrino g project your_project --tiny
```

**Choose a root for your project**

```shell
$ padrino g project your_project -r /usr/local/padrino
```

This will create a new padrino project in `/usr/local/padrino/your_project/`

**Use Padrino from a git cloned repository**

```shell
padrino g project your_project [--dev] # Use padrino from a git checkout
```

Visit [The Bleeding Edge](/guides/introduction/the-bleeding-edge "The Bleeding Edge") for
more info how to setup a **dev** environment.

## Docker, CI and AGENTS.md

Three options add files you may want from the start. They can be combined, and a
file that already exists is left as it is.

```shell
$ padrino g project your_project -d sequel -t minitest --docker --ci --agents
```

- `--docker` adds a `Dockerfile` and a `.dockerignore` for running the app in
  production. See [Docker](/guides/advanced-usage/deployment#docker) in the
  Deployment guide.
- `--ci` adds a GitHub Actions workflow, `.github/workflows/ci.yml`, that runs
  the project's tests on each push to `main` or `master` and on pull requests.
  It needs a test framework. With PostgreSQL, MySQL or MongoDB, add a
  [service container](https://docs.github.com/en/actions/tutorials/use-containerized-services)
  for the database first; a comment in the file shows where. Commit your
  `Gemfile.lock`, and with Vite your `package-lock.json`.
- `--agents` adds an `AGENTS.md` that tells AI coding agents the project's stack,
  commands and layout. Keep it up to date as the project grows.

## API Projects

`padrino g project my_api --api` generates a minimal project without views,
sessions, or CSRF protection, and records `:api: true` in `.components`.
Generators respect that setting: `padrino g app` generates API sub-apps, while
`padrino g project --api` and `padrino g component` refuse view renderers other
than `none`, `padrino g admin` refuses to run, and `padrino g mailer` stops
until `padrino-mailer` and `padrino-helpers` are added to the `Gemfile`. To
convert an API project into a full project later, set `:api: false` in
`.components`, add the needed gems (`padrino-helpers`, `padrino-mailer`,
`padrino-admin`) and `register` calls, and
[enable sessions](/guides/advanced-usage/api-mode#switching-to-a-full-project-later),
which also turns on CSRF protection.

See the [API Mode](/guides/advanced-usage/api-mode "API Mode") guide for a full
walkthrough, JSON responses, and bearer-token authentication.

## Vite

`-s vite` sets up [Vite](https://vite.dev) through
[vite_padrino](https://github.com/ElMassimo/vite_ruby/tree/main/vite_padrino). It adds the
`vite_padrino` gem and `register VitePadrino`, `config/vite.json`,
`vite.config.ts`, a `package.json` and an entrypoint at
`app/frontend/entrypoints/application.js`. It also adds the Vite rake tasks
and a `vite: bundle exec vite dev` process in `Procfile.dev`.

Vite needs [Node.js](https://nodejs.org). The generator doesn't run npm: run
`npm install` (if the project already had a `package.json`, which is left as
is, run the `npm install -D ...` command the generator prints instead), then
add the tags to the `<head>` of your layout. The generator prints them in your
renderer's syntax:

```haml
= vite_client_tag
= vite_javascript_tag 'application'
```

In development, `autoBuild` builds the assets on demand, or run
`bundle exec vite dev` (or `Procfile.dev` with a process manager such as
foreman) for hot reloading. `rake assets:precompile` builds them for
production; it runs `npm ci` first, so commit your `package-lock.json`.

`vite_padrino` 3.0.0 needs ActiveSupport's `Object#try`, so the generator
requires `active_support/core_ext/object/try` in `config/boot.rb` and adds
`activesupport` to the Gemfile if it isn't there yet. Once
[vite_ruby#635](https://github.com/ElMassimo/vite_ruby/pull/635) is released
the require can go, and so can `activesupport` if nothing else needs it.

## Tailwind CSS

`-c tailwind` sets up [Tailwind CSS](https://tailwindcss.com) v4 with the
[tailwindcss-ruby](https://github.com/flavorjones/tailwindcss-ruby) gem, which
ships the standalone Tailwind binary, so Node isn't needed. It needs Ruby 3.0
or later.

The source is `app/stylesheets/application.css`, which starts with
`@import "tailwindcss";`. It builds to `public/stylesheets/application.css`,
which is gitignored. Link it in your layout:

```haml
= stylesheet_link_tag 'application'
```

- `rake tailwind:build` builds the stylesheet once, minified.
- `rake tailwind:watch` rebuilds it on every change. `Procfile.dev` gets a
  `css: bundle exec rake tailwind:watch` process for it.
- `rake assets:precompile` runs `tailwind:build`, so deploys that precompile
  assets build the CSS too.

When you add Tailwind to an existing project, a hand-written
`public/stylesheets/application.css` is moved into the new source, with its
`@charset` and `@import` lines kept at the top. If you switch from sass or
scss, delete `tasks/sass.rake`, remove `gem 'sass-embedded'` from the Gemfile
and make the `css:` line in `Procfile.dev`
`css: bundle exec rake tailwind:watch`. A project that compiles its
stylesheets with Ruby Sass or less instead has the engine's gems in the
Gemfile, a `register ...Initializer` line in `app/app.rb` and
`config/initializers/<engine>.rb` to remove. The generator lists what it
finds.

The binary comes in platform-specific gems. If you develop on macOS and deploy
to Linux, add the platform to your lockfile:

```shell
$ bundle lock --add-platform x86_64-linux
```

On platforms without a prebuilt binary, such as JRuby, download the
standalone Tailwind executable for your OS, save it as `tailwindcss` (and make
it executable), and point `TAILWINDCSS_INSTALL_DIR` at that directory.

## Sass and SCSS

`-c sass` and `-c scss` set up [Dart Sass](https://sass-lang.com/dart-sass)
with the [sass-embedded](https://github.com/sass-contrib/sass-embedded-host-ruby)
gem. The two components are the same: Dart Sass picks the syntax by file
extension, so a project can have both `.sass` and `.scss` files.

Put your stylesheets in `app/stylesheets`. Each one compiles to
`public/stylesheets`, in the same folders:
`app/stylesheets/application.scss` becomes
`public/stylesheets/application.css`. Files whose names start with `_` are
partials, compiled only into the stylesheets that `@use` them, and plain
`.css` files are written out as plain CSS too. Link the result in your layout:

```haml
= stylesheet_link_tag 'application'
```

The tasks are in `tasks/sass.rake`:

- `rake sass:build` compiles the stylesheets once. A stylesheet with an error
  fails the task.
- `rake sass:watch` rebuilds them whenever a file in `app/stylesheets`
  changes, and shows an error at the top of the page. `Procfile.dev` gets a
  `css: bundle exec rake sass:watch` process for it.
- `rake assets:precompile` runs `sass:build`, so deploys that precompile
  assets build the CSS too.

Stylesheets aren't compiled on request, so build them before you deploy.
Dart Sass writes expanded CSS without source maps, and warns about syntax it
will remove, such as `@import` (use `@use` instead).

A project whose stylesheets use Ruby Sass (the `sass` gem) keeps it. To
switch it to Dart Sass, run `padrino g component -c sass` (or `-c scss`),
which lists what the project still has of Ruby Sass: remove `gem 'sass'` from
the Gemfile and `register SassInitializer` (or `ScssInitializer`) from
`app/app.rb`, delete `config/initializers/sass.rb` (or `scss.rb`), then run
`bundle install` and `bundle exec rake sass:build`. In a project that uses
tailwind, it lists in the same way what to move, remove or change.

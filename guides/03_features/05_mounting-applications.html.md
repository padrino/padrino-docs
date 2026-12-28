---
chapter: Features
title: Mounting Applications
---

# Mounting Applications

Padrino applications are all automatically mountable into other Padrino
projects. This means that a given Padrino project directory can easily mount
multiple applications. This allows for better organization of complex
applications, re-usable applications that can be applied (i.e admin, auth, blog)
and even more flexibility.

You can think of mountable applications as a "full-featured"
[Merb](https://github.com/merb/merb "Merb") slice or Rails engine. Instead of a
separate construct, any application can simply be packaged and mounted into
another project.

--------------------------------------------------------------------------------

## Mounting Syntax

Padrino stores application mounting information by default within
`config/apps.rb`. This file is intended to keep all information regarding what
applications are mounted to which URI's. An `apps.rb` file has the following
structure:

```ruby
Padrino.mount('MyProject::Blog', app_file: Padrino.root('blog/app.rb')).to('/blog')
Padrino.mount('MyProject::Website', app_file: Padrino.root('website/app.rb')).to('/website')
Padrino.mount('MyProject::App', app_file: Padrino.root('app/app.rb')).to('/')
```

This would mount three applications onto the Padrino project, one served from
the '/blog' uri namespace one with '/website' uri namespace and the other served
from the '/' uri namespace.

--------------------------------------------------------------------------------

## Advanced Mounting Support

In addition to the basic mounting capabilities afforded by Padrino for each
application within a project, the
[Padrino Router](http://github.com/padrino/padrino-framework/blob/master/padrino-core/lib/padrino-core/router.rb)
also allows for more advanced mounting conditions.

The `Padrino::Router` is an enhanced version of
[Rack UrlMap](http://github.com/rack/rack/blob/master/lib/rack/urlmap.rb) which
extends the ability to mount applications to a specified path, or specify host
and subdomains to match to an application. For example, you could put the
following in your `config/apps.rb` file:

```ruby
# Adds support for matching an app to a host string or pattern
Padrino.mount('MyProject::Blog', app_file: Padrino.root('blog/app.rb')).to('/').host('blog.example.org')
Padrino.mount('MyProject::Admin', app_file: Padrino.root('admin/app.rb')).to('/').host('admin.example.org')
Padrino.mount('MyProject::Foo', app_file: Padrino.root('foo/app.rb')).to('/foo').host('bar.example.org')
Padrino.mount('MyProject::Website', app_file: Padrino.root('website/app.rb')).to('/').host(/example\.org/)
```

This will configure each application to match to the given host pattern
simplifying routing considerably. Applications are tried in this order, so one
with a broad pattern goes last. A string matches the host on any port, so
`blog.example.org` also answers `blog.example.org:3000` in development. Name the
port to match only that one, and put such an application first. A pattern is
matched against the whole `Host` header, port included.

--------------------------------------------------------------------------------

## Mounting an App from a Gem

You can package a Padrino app as a Ruby gem and mount it inside another
project. Generate the gem with `--gem` (`-g`):

```shell
$ padrino g project my_engine --gem
```

Compared to a normal project, `--gem` adds a gemspec (`my_engine.gemspec`),
`require 'bundler/gem_tasks'` in `Rakefile`, `lib/my_engine/version.rb`, and
`lib/my_engine.rb`, and omits `log/` and `tmp/`:

```ruby
# lib/my_engine.rb
require 'padrino-core'

module MyEngine
  extend Padrino::Module
  gem! 'my_engine'
end
```

`gem! 'my_engine'` registers the gem's install path with Padrino so the mounter
can locate `app/app.rb` inside the gem. In a host project, add the gem to the
`Gemfile`. Here it is a folder next to the project; once you publish it, use its
name and version instead:

```ruby
# Gemfile
gem 'my_engine', path: '../my_engine'
```

Then mount its app in `config/apps.rb`. Padrino tries the mounted apps in order,
so put it above the app that is mounted at `/`:

```ruby
# config/apps.rb
Padrino.mount('MyEngine::App').to('/my_engine')
Padrino.mount('Host::App', app_file: Padrino.root('app/app.rb')).to('/')
```

Before you build the gem, fill in the `TODO`s in `my_engine.gemspec` and commit
your files to git, since the gemspec lists the files git tracks.

### File layout and paths

When a gemified app runs inside a host project:

- `settings.root` (and `MyEngine.root`) points inside the installed gem
  directory, where the gem's `app/`, views, and code live.
- `Padrino.root` points to the **host project**, not the gem. Keep `config/`,
  `log/`, and `tmp/` in the host project — installed gem directories are often
  read-only and shared across projects. Files in `public/` are served from the
  host project too, so copy the gem's there.
- Padrino automatically loads dependencies from `MyEngine.dependency_paths`
  (`lib/**/*.rb`, `shared/lib/**/*.rb`, `models/**/*.rb`, and
  `shared/models/**/*.rb` inside the gem). To add extra paths, override
  `self.dependency_paths` on the module and add to `super`:

```ruby
module MyEngine
  extend Padrino::Module
  gem! 'my_engine'

  def self.dependency_paths
    super + ["#{root}/uploaders/*.rb"]
  end
end
```

During development, you can still run the gem project on its own with
`bundle exec padrino start`.

---
chapter: Features
title: Extensions
---

# Extensions

Extensions provide helper or class methods for Sinatra and Padrino applications.
See [the Sinatra extensions page](http://www.sinatrarb.com/extensions-wild.html)
for more information about this topic.

We also have some 3rd party extensions (ex: for
ActiveRecord/Sequel/Mongoid, etc ...) that are useful for web developers.

--------------------------------------------------------------------------------

## Usage

If the extension is a gem put it in Gemfile, otherwise create a file under your
lib directory.

--------------------------------------------------------------------------------

## Route Hooks

When a route is defined, Padrino calls Sinatra's `invoke_hook` with
`:route_added` and then `:padrino_route_added` on every module registered with
`register`. Define the hook as a module method (`def self.padrino_route_added`)
to inspect or wrap routes as they are declared:

```ruby
module RouteAudit
  def self.recorded
    @recorded ||= []
  end

  def self.padrino_route_added(route, verb, path, args, options, block)
    recorded << [verb, path, route.name]
  end
end

class MyApp < Padrino::Application
  register RouteAudit

  get :hello, map: '/hello' do
    'hi'
  end
end

RouteAudit.recorded # => [["GET", "/hello", :hello], ["HEAD", "/hello", :hello]]
```

- `padrino_route_added(route, verb, path, args, options, block)` runs after the
  route has been added to the router and receives the `route` object (so an
  extension can attach `before_filters`, `after_filters`, or `custom_conditions`,
  which is how `padrino-cache` wires page caching).
- `route_added(verb, path, block)` is the standard Sinatra hook and runs just
  before the route is added to the router.
- `get` definitions trigger the hook twice: once for `GET` and once for `HEAD`.

--------------------------------------------------------------------------------

## Extension List

Name               | Description                                       | Gist
------------------ | ------------------------------------------------- | ----------------------------------------------------------------
Exception Notifier | Sends an email when an exception is raised        | [gist](http://gist.github.com/308913#file_exception_notifier.rb)
Auto Locale        | Sets for you I18n.locale parsing path\_info       | [gist](http://gist.github.com/308919#file_auto_locale.rb)
Locale             | Translates ActiveRecord attributes                | [gist](http://gist.github.com/308915#file_locale.rb)
Permalink          | Generates ActiveRecord permalinks for your fields | [gist](http://gist.github.com/308928#file_permalink.rb)
Flash              | Helps setup cookie sessions with swfupload        | [gist](http://gist.github.com/313322#file_flashmiddleware.rb)

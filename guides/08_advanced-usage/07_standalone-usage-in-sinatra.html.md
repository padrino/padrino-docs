---
chapter: Advanced Usage
title: Standalone Usage in Sinatra
---

# Standalone Usage in Sinatra

Padrino is by default a full-stack framework which provides a large number of
enhancements to Sinatra and uses a new base application `Padrino::Application`.
However, there are clearly times when even Padrino itself is far too
'heavyweight' for an application.

In these instances, the ideal situation would be to cherry-pick individual
enhancements and use them in your existing Sinatra application. Fortunately,
Padrino is committed to allowing you to do exactly that! Each major component
within Padrino can be used in isolation and applied to an existing Sinatra
application. This guide will walk you through that process for each component.
Add only the gem a part comes from to your `Gemfile`:

| Part | Gem | Require |
| --- | --- | --- |
| [Helpers](#padrino-helpers), [Rendering](#padrino-rendering) | `padrino-helpers` | `padrino-helpers` |
| [Mailer](#padrino-mailer) | `padrino-mailer`, and `padrino-helpers` for templates | `padrino-mailer` |
| [Cache](#padrino-cache) | `padrino-cache` | `padrino-cache` |
| [Routing](#padrino-routing) | `padrino-core` | `padrino-core/application/routing` |
| [Params lists](#params-lists) | `padrino-core` | `padrino-core/application/params_protection` |
| [Flash messages](#flash-messages) | `padrino-core` | `padrino-core/application/flash` |
| [CSRF protection](#csrf-protection) | `padrino-core` | `padrino-core/application/authenticity_token` |
| [JSON APIs](#json-apis) | `padrino-core` | `padrino-core/application/api` |

--------------------------------------------------------------------------------

## Padrino Helpers

This component provides a great deal of view helpers related to html markup
generation. There are helpers for generating tags, forms, links, images, and
more. Most of the basic methods should be very familiar to anyone who has used
rails view helpers.

You can check out the details of these helpers in the
[Application Helpers](/guides/application-helpers/overview "Application Helpers guide")
guide. To register these helpers within your Sinatra application:

```ruby
# app.rb
require 'sinatra/base'
require 'padrino-helpers'

class Application < Sinatra::Base
  register Padrino::Helpers
end
```

When the app has sessions on, its forms carry the token that
`use Rack::Protection::AuthenticityToken` checks (see
[CSRF protection](#csrf-protection)).

--------------------------------------------------------------------------------

## Padrino Mailer

This component provides a powerful but simple mail delivery system within
Padrino (and Sinatra). There is full support for using an html content type as
well as for file attachments. The Padrino Mailer has many similarities to
ActionMailer but is much lighter-weight and easier to use.

You can check out the details of the mailer in the
[Padrino Mailer](/guides/features/padrino-mailer "Padrino Mailer guide") guide. To
register this mailer within your Sinatra application:

```ruby
# app.rb
require 'sinatra/base'
require 'padrino-helpers' # renders the templates
require 'padrino-mailer'

class Application < Sinatra::Base
  register Padrino::Mailer

  mailer :sample do
    email :birthday do |name, age|
      subject 'Happy Birthday!'
      to      'john@fake.com'
      from    'noreply@birthday.com'
      locals  name: name, age: age
      render  'sample/birthday'
    end
  end
end
```

--------------------------------------------------------------------------------

## Padrino Routing

You can check out the details of the routing system in the
[Routing](/guides/controllers/routing "Routing") guide. To register the routing and controller
functionality within your Sinatra application:

```ruby
# app.rb
require 'sinatra/base'
require 'padrino-core/application/routing'
#
# Small example that show you some padrino routes.
# Point your browser to:
#
#   http://localhost:3000
#   http://localhost:3000/bar
#   http://localhost:3000/bar.js
#   http://localhost:3000/custom-route/123
#
# These routes didn't work:
#
#   http://localhost:3000/bar.xml
#   http://localhost:3000/bar.jsl
#   http://localhost:3000/custom-route
#
class MyApp < Sinatra::Application
  register Padrino::Routing # first: above your routes, your filters and other extensions

  get :foo, map: '/' do
    'This is foo mapped as index'
  end

  get :bar, provides: [:js, :html] do
    case content_type
      when :js   then 'Bar for js'
      when :html then 'Bar for html'
      else 'You can never see this'
    end
  end

  get :custom, map: '/custom-route', with: :id do
    "This is a custom route with #{params[:id]} as params[:id]"
  end
end # MyApp

MyApp.run!(port: 3000)
```

--------------------------------------------------------------------------------

## Padrino Rendering

Padrino enhances the Sinatra 'render' method to have support for automatic
template engine detection, among other more advanced features.

```ruby
# app.rb
require 'sinatra/base'
require 'padrino-helpers'

class Application < Sinatra::Base
  register Padrino::Rendering

  get('/') { render 'example/demo' } # Auto-renders 'views/example/demo.haml'
  get('/demo') { render :haml, :'example/demo' } # Renders 'views/example/demo.haml'
end
```

--------------------------------------------------------------------------------

## Padrino Cache

Padrino-cache provides page and fragment caching, in memory or in files, or in
another store with the [Moneta](http://rubydoc.info/gems/moneta) gem.

```ruby
# app.rb
require 'sinatra/base'
require 'padrino-cache'

class Application < Sinatra::Base
  register Padrino::Cache
  enable :caching
end
```

This enables fragment and object caching (`cache(key, expires: 30) { ... }`,
`cache_object`) within Sinatra. Without `enable :caching`, both run their block
every time and store nothing.

Page caching (`cache: true` on a route, `expires` and `cache_key`) is built on
Padrino's router, so register `Padrino::Routing` too, before you define the
cached routes:

```ruby
# app.rb
require 'sinatra/base'
require 'padrino-cache'

class Application < Sinatra::Base
  register Padrino::Routing
  register Padrino::Cache
  enable :caching

  get '/foo', cache: true do
    expires 30
    'Hello world'
  end
end
```

Register both before any route, `Padrino::Routing` first. It replaces
Sinatra's route matching for the app (see [Padrino Routing](#padrino-routing)
above), so routes defined before it stop answering, and a route defined before
`Padrino::Cache` is never cached.

--------------------------------------------------------------------------------

## Params Lists

A `params:` list on a route drops every param it doesn't name, and converts the
ones it gives a type:

```ruby
# app.rb
require 'sinatra/base'
require 'padrino-core/application/params_protection'

class Application < Sinatra::Base
  register Padrino::ParamsProtection

  post '/people', params: [:name, { age: Integer }] do
    params.inspect # {"name"=>"Ann", "age"=>30} for name=Ann&age=30&admin=1
  end
end
```

Name the params of the path too (`put '/people/:id', params: [:id, :name]`).
With `Padrino::Routing` registered they are kept without that. See
[Params Whitelisting](/guides/controllers/params-whitelisting "Params Whitelisting").

--------------------------------------------------------------------------------

## Flash Messages

```ruby
# app.rb
require 'sinatra/base'
require 'padrino-core/application/flash'

class Application < Sinatra::Base
  enable :sessions
  register Padrino::Flash

  post('/save') { redirect '/', notice: 'Saved' }
  get('/') { flash[:notice].to_s }
end
```

--------------------------------------------------------------------------------

## CSRF Protection

`Padrino::AuthenticityToken` is `Rack::Protection::AuthenticityToken` with a list
of paths to leave out, such as a webhook that another service calls:

```ruby
# app.rb
require 'sinatra/base'
require 'padrino-helpers'
require 'padrino-core/application/authenticity_token'

class Application < Sinatra::Base
  enable :sessions
  use Padrino::AuthenticityToken, except: ['/webhook']
  register Padrino::Helpers

  get('/') { form_tag('/') { submit_tag 'Send' } }
  post('/') { 'sent' }
  post('/webhook') { 'received' }
end
```

--------------------------------------------------------------------------------

## JSON APIs

`Padrino::Api` reads JSON bodies into `params`, answers errors as JSON, and adds
`json`, `bearer_token` and `bearer_token?` (see
[API Mode](/guides/advanced-usage/api-mode "API Mode")):

```ruby
# app.rb
require 'sinatra/base'
require 'padrino-core/application/api'

class Application < Sinatra::Base
  register Padrino::Api

  post '/people' do
    halt 422, 'name is required' if params[:name].to_s.empty?
    status 201
    json name: params[:name]
  end
end
```

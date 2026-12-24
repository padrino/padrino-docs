---
chapter: Features
title: Padrino Cache
---

# Padrino Cache

This component enables caching of an application's response contents on both
page- and fragment-levels. Output cached in this manner is persisted, until it
expires or is actively expired, in a configurable store of your choosing. Most
popular key/value stores work out of the box. Take a look at the [Moneta
documentation](http://rubydoc.info/gems/moneta) for a list of all supported
stores.

## Caching Quickstart

Padrino-cache can reduce the processing load on your site very effectively
with minimal configuration.

By default, a named app class caches pages in a file store at
`tmp/<app_name>/cache` within your project root (`tmp/my_project/app/cache` for
`MyProject::App`, or `tmp/<underscored_class_name>/cache` for a named
`Sinatra::Base` subclass). An app class with no name when it registers
`Padrino::Cache` (`Sinatra.new`, `Class.new(Padrino::Application)`, or a class
inside an anonymous module, even if assigned to a constant afterwards) caches
in memory (`:LRUHash`, per process) instead of on disk; set `:app_name` or
`:cache` before `register Padrino::Cache` to use a file store. Default page cache keys are
namespaced as `"@<digest>#{env['PATH_INFO']}"` by app, mount point, HTTP verb
(`GET` and its `HEAD` share a key), route identity and conditions, `host:` (for
`host:` routes), negotiated format (for `provides:` routes), and an optional
`set :cache_namespace, ENV['RELEASE']` setting. The query string, cookies,
and session are not part of the default key—use `cache_key` when a page varies
on them.

This behavior is referred to as "page-level caching." If this strategy meets
your needs, you can enable it very easily:

```ruby
# Page-level caching
class SimpleApp < Padrino::Application
  register Padrino::Cache
  enable :caching

  get '/foo', cache: true do
    expires 30 # expire cached version at least every 30 seconds
    'Hello world'
  end
end
```

You can also cache on a controller-wide basis:

```ruby
# Controller-wide caching example
class SimpleApp < Padrino::Application
  register Padrino::Cache
  enable :caching

  get '/' do
    'Hello world'
  end

  # Requests to routes within '/admin'
  controller '/admin', :cache => true do
    expires 60

    get '/foo' do
      'Url is /admin/foo'
    end

    get '/bar' do
      'Url is /admin/bar'
    end

    post '/baz' do # We cache only GET and HEAD request
      'This will not be cached'
    end
  end
end
```

You can also provide a custom `cache_key` in any route:

```ruby
class SimpleApp < Padrino::Application
  register Padrino::Helpers
  register Padrino::Cache
  enable :caching

  get '/post/:id', :cache => true do
    @post = Post.find(params[:id])
    cache_key { "post-#{params[:id]}" }
    render 'posts/show'
  end
end
```

Each post then gets its own cache entry, and you can expire one manually with
`SimpleApp.cache.delete("post-#{post.id}")`, for example from the Post model
after an update. The block runs again for every request, and the cached page is
looked up before the route's code runs, so build the key from `params` or
`request`, not from variables the route sets. A String key set inside the route
applies only to that request, so it never produces a cache hit; use the block
form, or set the String in a `before` filter scoped to that route (such as
`before(:show)` for a route named `:show` in its controller), since an app-wide
filter would apply that key to every cached route. A Symbol (`cache_key :my_name`) names one entry
shared by every request of the route, so use it only on a route whose page is
the same for everyone.

If you specify `:cache => true` but do not invoke `expires`, the response will
be cached indefinitely. Most of the time, you will want to specify the expiry
of a cache entry by `expires`. Even a relatively low value--1 or 2
seconds--can greatly increase application efficiency, especially when enabled
on a very active part of your domain.

## Helpers

When an application registers padrino-cache, it gains access to several helper
methods. These methods are used according to your caching strategy, so they
are explained here likewise--by functionality.

As with all code optimization, you may want to start simply (at "page level"),
and continue if necessary into sub-page (or "fragment level" ) caching. There
is no one way to approach caching, but it's always good to avoid complexity
until you need it. Start at the page level and see if it works for you.

The padrino-cache helpers are made available to your application thusly:

```ruby
# Enable caching
class CachedApp < Padrino::Application
  register Padrino::Cache  # includes helpers
  enable :caching          # turns on caching

  # ... controllers/routes ...
end
```

### Page Caching

As described above in the "Caching Quickstart" section, page caching is very
easy to integrate into your application. To turn it on, simply provide the
`:cache => true` option on either a controller or one of its routes. For named
app classes, cached content is persisted in a file store under `tmp/` by
default; unnamed app classes cache in memory (see
[Caching Store](#caching-store)).

A page is stored only for `GET` and `HEAD` requests whose final status is `200`
after every route, controller, and app `after` filter has finished. Non-200
responses—whether set with `status`, returned as `[status, body]`, halted, or
changed in an `after` filter—are not cached, nor are responses where an `after`
filter raises or calls `pass`. If the cache store fails while saving a page,
the error is logged and the page is still returned.

#### `expires( seconds )`

This helper is used within a controller or route to indicate how often cached
*page-level* content should persist in the cache.

After `seconds` seconds have passed, content previously cached will be
discarded and re-rendered. Code associated with that route will *not* be
executed; rather, its previous output will be sent to the client with a 200 OK
status code.

```ruby
# Setting content expiry time
class CachedApp < Padrino::Application
  register Padrino::Cache  # includes helpers
  enable :caching          # turns on caching

  controller '/blog', :cache => true do
    expires 15

    get '/entries' do
      'just broke up eating twinkies lol'
    end
  end
end
```

Note that the "latest" method call to `expires` determines its value: if
called within a route, as opposed to a controller definition, the route's
value will be assumed.

### Fragment Caching

Whereas page-level caching, described in the first section of this document,
works by grabbing the entire output of a route, fragment caching gives the
developer fine-grained control of what gets cached. This type of caching
occurs at whatever level you choose.

Possible uses for fragment caching might include:

*   a 'feed' of some items on a page
*   output fetched (by proxy) from an API on a third-party site
*   parts of your page which are largely static/do not need re-rendering every
    request
*   any output which is expensive to render


#### `cache( key, opts, &block )`

This helper is used anywhere in your application you would like to associate a
fragment to be cached. It can be used in within a route:

```ruby
# Caching a fragment
class MyTweets < Padrino::Application
  register Padrino::Helpers
  register Padrino::Cache  # includes helpers
  enable :caching          # turns on caching

  controller '/tweets' do
    get :feed, map: '/:username' do
      username = params[:username]

      @feed = cache("feed_for_#{username}", expires: 3) do
        @tweets = Tweet.all(username: username)
        render 'partials/feedcontent', layout: false
      end

      # Below outputs @feed somewhere in its markup
      render 'feeds/show'
    end
  end
end
```

This example adds a key to the cache of format `feed_for_#{username}` which
contains the contents of that user's feed. Any subsequent action within the
next 3 seconds will fetch the pre-rendered version of `feed_for_#{username}`
from the cache instead of re-rendering it. The rest of the page code will,
however, be re-executed.

Note that any other action will reference the same content if it uses the same
key:

```ruby
# Multiple routes sharing the same cached fragment
class MyTweets < Padrino::Application
  register Padrino::Helpers
  register Padrino::Cache  # includes helpers
  enable :caching          # turns on caching

  controller :tweets do
    get :feed, map: '/:username' do
      username = params[:username]

      @feed = cache("feed_for_#{username}", expires: 3) do
        @tweets = Tweet.all(username: username)
        render 'partials/feedcontent', layout: false
      end

      # Below outputs @feed somewhere in its markup
      render 'feeds/show'
    end

    get :mobile_feed, map: '/:username/iphone' do
      username = params[:username]

      @feed = cache("feed_for_#{username}", expires: 3) do
        @tweets = Tweet.all(username: username)
        render 'partials/feedcontent', layout: false
      end

      render 'feeds/show.iphone'
    end
  end
end
```

The `opts` argument is actually passed to the underlying store. The stores
support the `:expires` option out of the box or are enhanced by Moneta to
support it.

Finally, to DRY up things a bit, we might do:

```ruby
# Multiple routes sharing the same cached fragment
class MyTweets < Padrino::Application
  register Padrino::Helpers
  register Padrino::Cache  # includes helpers
  enable :caching          # turns on caching

  controller :tweets do
    # This works because all routes in this controller specify :username
    before do
      @feed = cache("feed_for_#{params[:username]}", expires: 3) do
        @tweets = Tweet.all(username: params[:username])
        render 'partials/feedcontent', layout: false
      end
    end

    get :feed, map: '/:username' do
      render 'feeds/show'
    end

    get :mobile_feed, map: '/:username/iphone' do
      render 'feeds/show.iphone'
    end
  end
end
```

Of course, this example assumes the markup generated by rendering
`partials/feedcontent` would be suitable for both feed formats. This may or
may not be the case in your application, but the principle applies: fragments
are shared between all code which accesses the cache using the same key.

### Caching URLs with query strings
Another use of `cache_key` is when you’d like to include query string parameters
as part of the key; for example when using `will_paginate`, you might want to
cache `url?page=1` separately from  `url?page=2`:

```ruby
cache_key { request.path_info + (params[:page] ? "?page=#{params[:page]}" : '') }
```

If you're using `ActiveSupport`, you can make this a bit more robust:

```ruby
cache_key { request.path_info + '?' + params.slice('page').to_param }
```

## Caching Store

`Padrino.cache` is one store for the whole project that you read and write
yourself. The page and fragment helpers above use the store of their app.

### Global Caching Options

```ruby
Padrino.cache = Padrino::Cache.new(:LRUHash) # in-memory, the default choice
Padrino.cache = Padrino::Cache.new(:File, dir: Padrino.root('tmp', 'cache')) # Keeps cached values in file
Padrino.cache = Padrino::Cache.new(:Memcached) # Uses default server at localhost
Padrino.cache = Padrino::Cache.new(:Memcached, server: '127.0.0.1:11211', exception_retry_limit: 1)
Padrino.cache = Padrino::Cache.new(:Memcached, backend: memcached_or_dalli_instance)
Padrino.cache = Padrino::Cache.new(:Redis) # Uses default server at localhost
Padrino.cache = Padrino::Cache.new(:Redis, host: '127.0.0.1', port: 6379, db: 0)
Padrino.cache = Padrino::Cache.new(:Redis, backend: redis_instance)
Padrino.cache = Padrino::Cache.new(:Mongo) # Uses default server at localhost
Padrino.cache = Padrino::Cache.new(:Mongo, backend: mongo_client_instance)
```

You can manage your cache from anywhere in your app:

```ruby
Padrino.cache['val'] = 'test'
Padrino.cache['val'] # => 'test'
Padrino.cache.delete('val')
Padrino.cache.clear
```

The Padrino cache constructor `Padrino::Cache.new` calls `Moneta.new` to
create a cache instance. In Padrino 1.0, `moneta` becomes an optional
dependency (only `:File`, `:LRUHash`, and `:Memory` will work without it), and
`Padrino::Cache.new` prints a deprecation warning once per process when called
with another adapter (such as `:Redis`, `:Memcached`, or `:Mongo`) or with
Moneta-specific options unless `gem 'moneta'` is listed in your `Gemfile`. Add
`gem 'moneta'` to your `Gemfile` if you use those adapters or options or call
`Moneta.new` / `Moneta.build` directly. Please refer to the [Moneta
documentation](http://rubydoc.info/gems/moneta) if you have special
requirements, for example if you want to configure the marshalling mechanism
or use a more exotic backend. For fragment caching, keep a serializer that
preserves the string's class (such as Marshal, which the default stores use);
stores using YAML or JSON escape cached HTML on a cache hit.

### Application Caching Options

```ruby
set :cache, Padrino::Cache.new(:LRUHash) # in-memory (default for unnamed app classes)
set :cache, Padrino::Cache.new(:Memcached)
set :cache, Padrino::Cache.new(:Redis)
set :cache, Padrino::Cache.new(:File, dir: Padrino.root('tmp', app_name.to_s, 'cache')) # default for named app classes
```

To set it for every app, put the same `set :cache` line in the
`Padrino.configure_apps` block of `config/apps.rb`.

You can manage your cache from anywhere in your app:

```ruby
MyApp.cache['val'] = 'test'
MyApp.cache['val'] # => 'test'
MyApp.cache.delete('val')
MyApp.cache.clear
```

## Expiring Cached Content

In certain circumstances, cached content becomes stale. The `expire` helper
removes content associated with a key or keys, which your app is then free to
re-generate.

### `expire( *key )`

#### Fragment-level expiration

Using the example above of a tweet server, let's suppose our users have a
tendency to post things they quickly regret. When we query our database for
new tweets, let's check to see if any have been deleted. If so, we'll do our
user a favor and instantly re-render the feed.

```ruby
# Expiring fragment-level cached content
class MyTweets < Padrino::Application
  register Padrino::Helpers
  register Padrino::Cache # includes helpers
  enable :caching         # turns on caching
  enable :sessions        # we'll use this to store last time visited

  COMPANY_FOUNDING = Time.utc(2010, 4)

  controller :tweets do
    get :feed, map: '/:username' do
      last_visit = session[:last_visit] || params[:since] || COMPANY_FOUNDING

      username = params[:username]
      @tweets = Tweet.since(last_visit, username: username).limit(100)

      expire("feed since #{last_visit}") if @tweets.any? { |t| t.deleted_since?(last_visit) }

      session[:last_visit] = Time.now
      @feed = cache("feed since #{last_visit}", expires: 60) do
        @tweets = @tweets.find_all { |t| !t.deleted? }
        render 'partials/feedcontent', layout: false
      end

      render 'feeds/show'
    end
  end
end
```

Normally, this example will only re-cache feed content every 60 seconds, but
it will do so immediately if any tweets have been deleted.

#### Page-level expiration

Expire cached pages from a controller with `expire`:

- `expire('/foo')` clears matching cached routes for that path in the current
  mount and host mapping (except `provides: :any`; prefer an explicit format
  list on cached routes).
- `expire(:show, id)` clears a named route (pass `expire(:index, {})` for a
  no-argument named route; a single Symbol `expire(:index)` deletes only an
  explicit `cache_key :index`).
- `expire('app.example.com/foo')` clears routes with a `host:` option.

Because default page keys are namespaced, direct `MyApp.cache.delete('/foo')`
calls no longer remove default page entries; set an explicit `cache_key` (with
all varying inputs) if you expire entries directly on the store. For rolling
deploys with persistent stores (`File`, Redis, Memcached) that change cached
routes, conditions, or filters, bump `set :cache_namespace, ENV['RELEASE']` so
old and new processes do not share default keys.

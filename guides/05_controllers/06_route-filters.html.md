---
chapter: Controllers
title: Route Filters
---

# Route Filters

Before filters are evaluated before each request within the context of the
request and can modify the request and response. Instance variables set in
filters are accessible by routes and templates:

```ruby
before do
  @note = 'Hi!'
end
```

After filters are evaluated after each request within the context of the request
and can also modify the request and response. Instance variables set in before
filters and routes are accessible by after filters:

```ruby
after do
  puts @note
end
```

This is now standard in Sinatra, but Padrino adds support for filters being
_scoped by controller_ which means that unlike Sinatra in which a filter is
global, in Padrino you can run different filters for each controller:

```ruby
Demo::App.controllers :posts do
  before { @foo = 'bar' }
  get('/posts') { render :haml, 'Has access to @foo variable' }
end

Demo::App.controllers :accounts do
  before { @bar = 'foo' }
  get('/accounts') { render :haml, 'Has access to @bar variable' }
end
```

This allows for more fine-grained filters and prevents the need to have
unnecessary filters running on every route. As of Padrino 0.10.0, there is also
a much more powerful route selection system that has been setup:

```ruby
Demo::App.controllers :example do
  # Based on a symbol
  before :index do
    # Code here to be executed
  end

  # Based on a symbol, regexp and string all in one
  before :index, /main/, '/example' do
    # Code here to be executed
  end

  # Also filter by excluding an action
  before :except => :index do
    # Code here to be executed
  end

  get :index do
    # ...
  end
end
```

This gives developers a lot more flexibility when running filters and enables
much more selective execution in a convenient way.

## After Filters on Error Pages

For an error a route or `before` filter raises, or a path no route matches,
app-level `after` filters run on the response returned by an `error` or
`not_found` block (and on Sinatra's default development 404 page, or default
500 page when `raise_errors` and `show_exceptions` are off), matching Sinatra.
An `after` filter that raises on an error page is logged to `Padrino.logger`
and the error page is still sent.

To skip error pages in an `after` filter, guard on `response.status`:

```ruby
after do
  next if response.status >= 400
  headers['X-Handled'] = 'ok'
end
```

## Subclass Filter Order

In a subclass of a `Padrino::Application`, the parent app's `before` and
`after` filters run once before the subclass's own filters—including on routes
inherited from the parent—so values set in a subclass `before` filter are not
overwritten by the parent filter running again.

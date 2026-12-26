---
chapter: Controllers
title: Custom Conditions
---

# Custom Conditions

Padrino has support for Sinatra's custom route conditions as well. This allows
you to apply custom condition checks to evaluate before a route is executed for
an incoming request:

```ruby
Demo::App.controllers :projects do
  def self.protect(protected)
    condition do
      auth = Rack::Auth::Basic::Request.new(request.env)
      unless auth.provided? && auth.basic? && auth.credentials == %w[foo bar]
        headers 'WWW-Authenticate' => 'Basic realm="Projects"'
        halt 401, 'Not authorized'
      end
    end if protected
  end

  get :index, protect: true do
    'Only foo can see this'
  end
end
```

Conditions can also be specified at the controller and route levels:

```ruby
# You can specify conditions to run for all routes:
Demo::App.controllers :projects, conditions: { protect: true } do
  def self.protect(protected)
    condition do
      halt 403, 'No secrets for you!' unless params[:key] == 's3cr3t'
    end if protected
  end

  # This route will only return "secret stuff" if the user goes to
  # `/projects/private?key=s3cr3t`.
  get('/private') { 'secret stuff' }

  # And this one, too!
  get('/also-private') { 'secret stuff' }

  # But you can override the conditions for each route as needed.
  # This route will be publicly accessible without providing the
  # secret key.
  get :index, protect: false do
    'Welcome!'
  end
end
```

A nested `controller` block inherits the outer block's `conditions:` (merged,
with the inner block's keys winning), just as it inherits the outer block's
filters:

```ruby
Demo::App.controllers :admin, conditions: { protect: true } do
  controllers :reports do
    # Inherits protect: true from :admin.
    get(:index) { 'protected reports' }
    # Turns it off for this route (when the condition skips false).
    get(:public_summary, protect: false) { 'public summary' }
  end
end
```

To exclude an entire nested block from an outer condition, pass `protect: false`
in the inner block's `conditions:` (for conditions that skip `false`), or move
the block outside the outer controller.

This gives the developer considerable power to construct arbitrarily complex
route conditions and apply them to any route within their application.

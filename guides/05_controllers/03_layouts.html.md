---
chapter: Controllers
title: Layouts
---

# Layouts

By default, templates are rendered in `views/layouts/application` if that file
exists. With Padrino, a custom layout can be specified for the whole app:

```ruby
module Demo
  class App < Padrino::Application
    register Padrino::Helpers

    # Use the layout located in views/layouts/custom.haml
    layout :custom
  end
end
```

Note that layouts are *scoped by controller*, so you can apply different layouts
to different controllers:

```ruby
Demo::App.controllers :posts do
  # Apply a layout for routes in this controller
  # Layout file would be in 'app/views/layouts/posts.haml'
  layout :posts
  get('/') { render :haml, 'Uses posts layout' }
end

Demo::App.controllers :accounts do
  # Padrino allows you to apply a different layout for this controller
  # Layout file would be in 'app/views/layouts/accounts.haml'
  layout :accounts
  get('/') { render :haml, 'Uses accounts layout' }
end
```

If necessary, you also can overwrite the layout for a given route, or render
without one:

```ruby
Demo::App.controllers :admin do
  get :index do
    render 'admin/index', layout: :admin
  end

  get :show, with: :id do
    render 'admin/show', layout: false
  end
end
```

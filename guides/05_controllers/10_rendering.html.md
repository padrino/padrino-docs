---
chapter: Controllers
title: Rendering
---

# Rendering

Unlike Sinatra, Padrino supports automatic template engine lookups with:

```ruby
# searches for 'account/index.{erb,haml,...}
render 'account/index'
```

It will choose the first one that is discovered, without regards to the type of
rendering (erb, haml, slim). Otherwise you can explicitly specify the type of
rendering of your choice (erb, haml, slim).

```ruby
# will use example.haml
render :haml, 'account/index'
```

Padrino also automatically considers your current locale and/or `content_type`.

```ruby
Demo::App.controllers :admin do
  get :show, with: :id, provides: [:html, :js] do
    render "admin/show"
  end
end
```

When you visit the `:show` route with `I18n.locale == :ru` enabled, Padrino will
first try to look for "admin/show.ru.js.*" if nothing matches that criteria, it
will try "admin/show.ru.*" then "admin/show.js.*". As a last resort, if he finds
nothing matching your criteria, it will return "admin/show.erb" (or
admin/show.haml)

## Template Engines

- **ERB:** Padrino renders ERB templates with `erubi` when it is bundled, and
  otherwise with Ruby's built-in `ERB`. Erubis integration (`erubis`,
  `Padrino::Rendering::ErubisTemplate`, `Padrino::Rendering::SafeEruby`) has
  been removed; replace `gem 'erubis'` with `gem 'erubi'`.
- **Haml:** Haml 5 support is deprecated (Padrino warns once when Haml 5 is
  loaded) and will be removed in Padrino 1.0; upgrade to Haml 6 or later.
  Haml 6 and later don't HTML-escape `#{...}` inside filters (`:javascript`,
  `:css`, `:plain`, `:preserve`, `:cdata`), as Haml 5 did in Padrino apps, so
  escape those values yourself when you upgrade: `h(value)` in `:plain`,
  `:preserve` and `:cdata`, `value.to_json.gsub('<', '\u003c')` in
  `:javascript`, and keep user input out of `:css`.

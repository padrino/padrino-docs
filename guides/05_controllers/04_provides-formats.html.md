---
chapter: Controllers
title: Provides Format
---

# Provides Formats

With Padrino you can simply declare which formats a request will respond to by
using the `provides` route configuration:

```ruby
Demo::App.controllers :admin do
  get :show, with: :id, provides: :js do
    # url is generated as "/admin/show/#{params[:id]}.#{params[:format]}"
    # url_for(:admin, :show, id: 5, format: :js) => "/admin/show/5.js"
  end

  get :other, with: [:id, :name], provides: [:html, :json] do
    case content_type
      when :html  then ...
      when :json  then ...
    end
  end
end
```

These formatted route paths can be accessed easily using `url_for` and then
`format` option:

```haml
= link_to 'admin show page', url_for(:admin, :show, id: 25, format: :js)
= link_to 'admin other page', url_for(:admin, :other, id: 25, name: :foo)
= link_to 'other json', url(:admin, :other, id: 25, name: :foo, format: :json)
```

## JavaScript MIME Type (Rack 3.1+)

Padrino 0.19 requires Rack 3.1 or later, which maps `.js` to `text/javascript`
instead of `application/javascript`:

- `content_type :js` sends `text/javascript`.
- `provides: :js` matches `Accept: text/javascript`, and `accepts: :js` matches
  `Content-Type: text/javascript`.
- Requests that send only `application/javascript` no longer match `:js` alone.
  Update clients to `text/javascript`, or list `'application/javascript'`
  explicitly alongside `:js` when legacy clients still send it:

```ruby
Demo::App.controllers :scripts do
  get :widget, provides: [:js, 'application/javascript'] do
    'console.log("ok")'
  end
end
```

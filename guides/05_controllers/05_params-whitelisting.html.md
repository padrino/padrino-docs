---
chapter: Controllers
title: Params Whitelisting
---

# Params Whitelisting

We can provide a set of whitelisted params for a given request with:

```ruby
Demo::App.controllers :admin do
  get :show, map: "show", params: [:foo, :bar] do
    # Only accepts params "foo" and "bar". All other params are removed.
  end
end
```

## Types, Procs and Nested Lists

Each entry in a `params:` list can restrict or transform the value it accepts:

```ruby
Demo::App.controllers :posts do
  post :create, params: [
    :title,
    { slug: String },
    { page: Integer },
    { tags: [] },
    { author: [:name, :email] },
    { items: [:sku, { qty: Integer }] },
    { ids: proc { |v| Array(v).grep(String).map(&:to_i) } }
  ] do
    # params only contains the allowed keys and shapes
  end
end
```

- **Plain key (`:title`):** keeps the value as sent (including arrays of strings
  or file uploads).
- **`String` (`slug: String`):** keeps a value only when it is a String, and
  drops hashes, arrays and keys sent without a value.
- **`Integer` (`page: Integer`):** converts a String to an Integer (an empty
  string or a key sent without a value becomes `nil`), keeps an Integer, and
  drops hashes, arrays and floats.
- **Proc (`ids: proc { ... }`):** called with the value as sent—including an
  Array or Hash when one is sent—and its return value replaces the param. If
  the proc raises, `params` is cleared before error handlers run.
- **Nested list (`author: [:name, :email]`):**
  - Given a Hash that includes any key named in the list, it is treated as one
    record and unlisted keys are dropped.
  - Given a Hash that names none of those keys, it is treated as a collection
    indexed by digit keys (`0`–`9`, as forms send `items[0][sku]`), keeping
    only Hash entries under digit keys and filtering each record by the list;
    non-digit keys are dropped.
  - Given an Array, keeps only Hash entries and filters each by the list.
- **Empty nested list (`tags: []`):** takes an Array and keeps only its plain
  scalar values, dropping hashes and any non-Array value.

Filtering mutates `params` in place—and empties any Hash or Array dropped for a
named key—so references taken earlier (such as in a `before` filter) see the
filtered or emptied values. Routes reached via `pass` see filtered or emptied
nested Hashes the same way, while top-level Arrays are copied per route try so
a dropped top-level Array is not emptied for the next route.

A route's `params:` list runs after the route's other conditions (including
`provides:`), whatever order the options are written in. Other conditions—and
`after` filters or `error` handlers when another condition halts or raises—see
the params as sent, and any key a condition writes into `params` must be named
in the list to reach the route.

## Disallowing or Turning Off Filtering

On either a controller or a route:

- `params: false` and `params: nil` allow no query or body params: a route
  without its own `params:` keeps only the values it captured from the
  request's path.
- `params: true` (or omitting `params:`) turns filtering off and leaves all
  params intact.

```ruby
Demo::App.controllers :items, params: false do
  get :show, with: :id do
    # Keeps :id captured from the path; query and body params are dropped.
    params[:id]
  end

  get :search, params: true do
    # Opts back out of controller-level filtering.
    params[:q]
  end
end
```

## Path Captures Under a Filter

Under any `params:` filter—on the route, an enclosing controller, or a
standalone `params` call before the route—a route automatically keeps every
name it captured from that request's path (`with:`, `parent:`, `map:`, `:name`,
`{name}`, `*name`, and named Regexp groups), with the value a `before` filter
left there on the route the filter ran for.

- A name the path did not capture on that request (such as an optional capture
  like `(/:tag)?` or an optional `parent:`), the unnamed splat (`*`), and
  `format` are dropped unless the `params:` list names them.
- Listing a captured name in `params:` (`with:` included) applies its type,
  proc or `false` rule just like any other key.

```ruby
Demo::App.controllers :posts, parent: :user, params: [:title] do
  # Keeps :user_id from `parent:` and :title from the query/body;
  # coerces :id from `with:` via the explicit Integer entry.
  get :show, with: :id, params: [:title, { id: Integer }] do
    # GET /user/5/posts/show/9?title=Hi&extra=1
    # => { "user_id" => "5", "id" => 9, "title" => "Hi" }
    params.to_h
  end

  # Optional capture :tag is kept when present in the path, but a query param
  # `?tag=...` is dropped when the path omits it.
  get :archive, map: '/archive(/:tag)?' do
    # GET /archive/ruby?title=Hi  => { "tag" => "ruby", "title" => "Hi" }
    # GET /archive?tag=q&title=Hi => { "title" => "Hi" }
    params.to_h
  end
end
```

## Controller Inheritance

A nested `controller` block without its own `params:` inherits the enclosing
controller's `params:` value (a list, `false`, `nil`, or `true`). Passing
`params:` on the inner controller replaces it (`params: true` turns filtering
off for that block), and the outer controller's `params:` is restored once the
inner block ends. Routes inside any controller keep their own `params:`
precedence.

```ruby
Demo::App.controllers :admin, params: [:name] do
  controller :posts, parent: :user do
    get :index do
      # Inherits params: [:name] from :admin and keeps :user_id from parent:.
      params.to_h
    end
  end

  controller :webhooks, params: true do
    post :receive do
      # Opts out of :admin's params: filter; receives all params.
      params.to_h
    end
  end

  get :status do
    # Outer params: [:name] is restored after the nested blocks.
    params.to_h
  end
end
```

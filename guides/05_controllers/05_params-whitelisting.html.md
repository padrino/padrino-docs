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
named key—so references taken earlier (such as in a `before` filter) and routes
reached via `pass` see the filtered or emptied values.

A route's `params:` list runs after the route's other conditions (including
`provides:`), whatever order the options are written in. Other conditions—and
`after` filters or `error` handlers when another condition halts or raises—see
the params as sent, and any key a condition writes into `params` must be named
in the list to reach the route.

## Disallowing or Turning Off Filtering

On either a controller or a route:

- `params: false` and `params: nil` allow no params—only the route's `with:`
  captures are kept (captures from `parent:` or `map:` are dropped too).
- `params: true` (or omitting `params:`) turns filtering off and leaves all
  params intact.

```ruby
Demo::App.controllers :items, params: false do
  get :show, with: :id do
    # Keeps :id from `with:`; query and body params are dropped.
    params[:id]
  end

  get :search, params: true do
    # Opts back out of controller-level filtering.
    params[:q]
  end
end
```

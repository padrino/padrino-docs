---
chapter: Controllers
title: Parsing Params
---

# Parsing Params

An API often gets its data as JSON in the body of a request instead of as a form.
Register `Padrino::Api` to have it in `params`:

```ruby
# app/app.rb
module MyApi
  class App < Padrino::Application
    register Padrino::Api
  end
end
```

A route then reads both kinds of body the same way, and its `params:` list
filters both:

```ruby
post '/people', params: [:name, { age: Integer }] do
  person = Person.create(name: params[:name], age: params[:age])
  status 201
  json id: person.id
end
```

See [API Mode](/guides/advanced-usage/api-mode "API Mode") for the rest of what it
does.

For another format, such as XML, parse the body in the route:

```ruby
post '/orders' do
  document = Nokogiri::XML(request.body.read)
  # ...
end
```

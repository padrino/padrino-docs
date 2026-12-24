---
chapter: Advanced Usage
title: Grape with Padrino
---

# Grape with Padrino

Create your new project. It can be a regular one:

```shell
$ padrino g project grappe
```

Or a lean one if you don't want any Sinatra apps in it:

```shell
$ padrino g project grappe --lean
```

Go to the new `grappe` folder and add `gem 'grape'` to `Gemfile`. Then install the
required gems and the project's binstubs:

```shell
$ bundle install && bundle binstubs --all
```

Create file `api/api.rb` and put your Grape code there:

```ruby
module Grappe
  class API < Grape::API
    format :json

    get :hello do
      { hello: 'grape' }
    end

    get 'status' do
      cookies[:status_count] ||= 0
      cookies[:status_count] = cookies[:status_count].to_i + 1
      { status_count: cookies[:status_count] }
    end
  end
end
```

Go to file `config/apps.rb` and add this above the line that mounts the main app
(apps are tried in order, and that one answers everything), or at the end in a
lean project, which has no main app:

```ruby
Padrino.mount('API', app_file: Padrino.root('api/api.rb'), app_class: 'Grappe::API').to('/master')
```

Now you can run `bundle exec padrino start` (or `bundle exec rackup -p 3000`) from your `grappe` folder and visit
<http://127.0.0.1:3000/master/hello> or <http://127.0.0.1:3000/master/status>

```json
{"hello":"grape"}
{"status_count":1}
```

You can find the code on [Github](https://github.com/padrino/grape-example "Github").

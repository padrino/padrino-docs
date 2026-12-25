---
chapter: Features
title: Background Jobs
---

# Background Jobs

A background job does slow work, such as sending an email, outside the request, so the
visitor doesn't wait for it. A second process, the worker, runs the jobs. Padrino works
with any Ruby job library. This guide uses [Sidekiq](https://sidekiq.org), which keeps
its queue in Redis, and an app with an `Order` model that has an `email`.

## Set up the worker

Add the gem, and have Redis 7 or later running:

```shell
$ bundle add sidekiq
```

The worker needs a file that loads your project:

```ruby
# config/worker.rb
require_relative 'boot'
Padrino.application
```

`Padrino.application` sets up your apps, as the web server does. Without it, a job that
sends mail stops with `mailer 'order' is not registered`.

Another library needs the same file: give it `config/worker.rb` where it asks what to
load. A library that starts its worker from a rake task needs no file if the task
depends on `:environment`, which does the same.

## Write a job

Jobs go in `lib`, which Padrino loads for you. Create the folder if your project doesn't
have one:

```ruby
# lib/order_confirmation_job.rb
class OrderConfirmationJob
  include Sidekiq::Job

  def perform(order_id)
    order = Order[order_id] # with Active Record: Order.find(order_id)
    Shop::App.deliver(:order, :confirmation, order.email)
  end
end
```

A job is no part of a request, so call `deliver` on the app that has the mailer. The
mailer itself doesn't change:

```ruby
# app/mailers/order.rb
Shop::App.mailer :order do
  email :confirmation do |address|
    from 'shop@example.com'
    to address
    subject 'Your order'
    body 'Thank you for your order.'
  end
end
```

Queue the job in a route, once the record is saved. Pass the id, not the record, since
arguments are stored as JSON:

```ruby
# app/controllers/orders.rb
Shop::App.controllers :orders do
  post :create do
    order = Order.create(email: params[:email])
    OrderConfirmationJob.perform_async(order.id)
    'Thank you! A confirmation is on its way.'
  end
end
```

For links in the email, use `Shop::App.absolute_url` with a route of yours, such as
`Shop::App.absolute_url(:orders, :show, id: 1)`, and give the app its address with `set :base_url, 'https://shop.example.com'`. There is no request to
take the address from.

## Run it in development

Start the worker in a second terminal, next to `padrino start`:

```shell
$ bundle exec sidekiq -r ./config/worker.rb
```

How the email is sent is set in the app, as for any other: see the
[mailer guide](/guides/features/padrino-mailer/#configuration).

Restart the worker after an edit to a job or to anything it uses, such as a mailer or a
model. Only the web server picks up edits by itself.

## Test it

Tests shouldn't need Redis. Add this to the end of your test helper to run each job
right where it is queued:

```ruby
Padrino.application # sets up the mailers, as in the worker
Sidekiq.testing!(:inline)
```

Before Sidekiq 8.1, use `require 'sidekiq/testing'` and `Sidekiq::Testing.inline!`
instead of the second line.

With `set :delivery_method, :test` in the test environment, the email is then in
`Mail::TestMailer.deliveries`.

## Run it in production

Run the same command as a second process, next to the web server:

```shell
$ RACK_ENV=production bundle exec sidekiq -r ./config/worker.rb
```

On a platform that reads a `Procfile`, that is a second line:

```yaml
web: bundle exec padrino start -h 0.0.0.0 -p $PORT
worker: bundle exec sidekiq -r ./config/worker.rb
```

- Give the worker the same environment variables as the web server, such as
  `SESSION_SECRET` and `DATABASE_URL`. Set `REDIS_URL` for both, unless Redis runs on the
  same machine.
- Restart the worker on each deploy, or it keeps running the old code.
- Sidekiq runs five jobs at a time. Give the
  [database pool](/guides/advanced-usage/asynchronous-concurrency-with-padrino#thread-safety)
  at least as many connections.

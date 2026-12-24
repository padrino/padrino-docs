---
chapter: Advanced Usage
title: Running Padrino on JRuby
---

# Running Padrino on JRuby

You can run Padrino on JRuby. Padrino 0.19.0 is tested on JRuby 10.1.

--------------------------------------------------------------------------------

## Install on JRuby

You can easily install Padrino on jruby when you use
[RVM](https://rvm.io/rvm/install "RVM"):

```shell
$ rvm install jruby
$ rvm use --create jruby@padrino
$ gem install bundler
$ gem install padrino -v=0.19.0
```

Create Padrino project just as you do when using MRI:

```shell
$ padrino g project jrack-test -e erb
```

`cd ./jrack-test` and now you can go:

```shell
$ bundle install && bundle binstubs --all
```

Then, create the test controller:

```shell
$ padrino gen controller index get:index get:hello get:show_path
```

A controller sample is here:

```ruby
# app/controllers/index.rb

JrackTest::App.controllers :index do
  get :index do
    "Hello, JPadrino!"
  end

  get :hello, map: '/:id' do
    "Hello, #{params[:id]}!"
  end

  get :show_path, map: '/show-path/*urls' do
    "You accessed: #{params[:urls].inspect}"
  end
end
```

Then run:

```shell
$ padrino s
```

You can access <http://localhost:3000/index> as you run padrino on MRI...

--------------------------------------------------------------------------------

## Deploying on JRuby

The simplest way is a Rack server that runs on JRuby, such as Puma. Add it to
your `Gemfile`:

```ruby
gem 'puma'
```

Then run:

```shell
$ bundle install
$ padrino start -e production -a puma -h 0.0.0.0 -p 3000
```

To deploy to a Java servlet container such as Tomcat instead, build a WAR file
with [Warbler](https://github.com/jruby/warbler "Warbler"). Padrino needs its
[JRuby-Rack](https://github.com/jruby/jruby-rack "JRuby-Rack") gem to be 2.0.1
or later, or 1.3.1 or later in the 1.3 series for a container like Tomcat 9.
Older versions don't support Rack 3. Warbler packs folders such as `app`,
`config` and `lib`, but not `models`, `admin` or your project's other apps, so
list the ones you have in `config/warble.rb`:

```ruby
# config/warble.rb
Warbler::Config.new do |config|
  config.dirs += %w[models admin]
end
```

---
chapter: Features
title: Testing
---

# Testing

Padrino apps are Rack apps, so you test them with
[rack-test](https://github.com/rack/rack-test): send a request, then check the
response. Choose a test framework, and optionally a mocking library, when you
generate the project:

```shell
$ padrino g project demo -t rspec
$ padrino g project demo -t minitest -m mocha
```

The [project generator](/guides/generators/projects/) lists every test and mock
component. The generated project has a test helper and a rake task: RSpec uses
`spec/spec_helper.rb`; minitest and test-unit use `test/test_config.rb`;
cucumber uses `features/support/env.rb` plus RSpec's
`spec/spec_helper.rb`. The controller, model and helper generators add a test
file for what they create.

Run the suite, or a single file:

```shell
$ bundle exec rake spec    # RSpec
$ bundle exec rake test    # minitest and test-unit
$ bundle exec rspec spec/app/controllers/posts_controller_spec.rb
$ bundle exec ruby -Itest test/app/controllers/posts_controller_test.rb
```

## Requests

The test helper includes `Rack::Test::Methods`, so a test can call `get`,
`post`, `put`, `delete` and the other verbs, then read `last_response`:

```ruby
# spec/app/controllers/posts_controller_spec.rb
require 'spec_helper'

RSpec.describe '/posts' do
  it 'lists the posts' do
    get '/posts'
    expect(last_response).to be_ok
    expect(last_response.body).to eq 'Hello World'
  end

  it 'creates a post' do
    post '/posts/create', title: 'Hi'
    expect(last_response.body).to eq 'created Hi'
  end
end
```

The same test with minitest:

```ruby
# test/app/controllers/posts_controller_test.rb
require File.expand_path("#{__dir__}/../../test_config.rb")

describe '/posts' do
  it 'lists the posts' do
    get '/posts'
    assert last_response.ok?
    assert_equal 'Hello World', last_response.body
  end
end
```

Requests go to the `app` method defined in the test helper. By default it
returns `Padrino.application`, which serves every mounted app at its mount
point, so a request to an app mounted at `/blog` starts with `/blog`. To test
one app on its own, return that app class instead (shown here with minitest).
Request paths then don't include the mount point:

```ruby
describe 'the blog' do
  def app
    Demo::Blog
  end

  it 'lists the posts' do
    get '/posts'
    assert last_response.ok?
  end
end
```

URLs the app generates (`url`, `redirect url(...)`, form actions) include the
mount point only once `Padrino.application` has been built in the test process,
since that is what gives each app its mount point. When you test an app on its
own, call `Padrino.application` once in the test helper so the URLs are the same
whichever tests run first.

## The test environment

The test helper defines `RACK_ENV = 'test'` before it loads `config/boot.rb`. The
generated `config/apps.rb` turns CSRF protection off in that environment:

```ruby
set :protect_from_csrf, Padrino.env != :test
```

So a test can `post` without an `authenticity_token`. To test the protection
itself, see [CSRF Protection](/guides/controllers/csrf-protection/#testing).

## The test database

The tests use the `test` database of `config/database.rb`, which starts out empty.
Migrate it before the first run and after each new migration:

```shell
$ RACK_ENV=test bundle exec rake db:migrate
```

Without that, tests fail with an error such as `no such table: posts`. With PostgreSQL
or MySQL, create the database first with `RACK_ENV=test bundle exec rake db:create`.

What a test saves stays there for the next test and the next run. To start each test
clean, run it in a transaction that is rolled back. Add this to the end of
`spec/spec_helper.rb` in a project with Sequel:

```ruby
RSpec.configure do |conf|
  conf.around do |example|
    Sequel::Model.db.transaction(rollback: :always, auto_savepoint: true) { example.run }
  end
end
```

And with Active Record:

```ruby
RSpec.configure do |conf|
  conf.around do |example|
    ActiveRecord::Base.transaction(joinable: false) do
      example.run
      raise ActiveRecord::Rollback
    end
  end
end
```

With minitest, add one of these to the end of `test/test_config.rb`. It covers the tests
in `describe` blocks. For Sequel:

```ruby
class Minitest::Spec
  def run
    Sequel::Model.db.transaction(rollback: :always, auto_savepoint: true) { super }
  end
end
```

For Active Record:

```ruby
class Minitest::Spec
  def run
    result = nil
    ActiveRecord::Base.transaction(joinable: false) do
      result = super
      raise ActiveRecord::Rollback
    end
    result
  end
end
```

Leave [browser tests](#browser-tests-with-capybara) out, since the server reads the records
in another thread. With RSpec, start the block with
`next example.run if example.metadata[:type] == :feature`; with minitest, start the method
with `return super if self.class.include?(Capybara::DSL)`.

Records saved before you added this are still there. To empty the test database, run
`RACK_ENV=test bundle exec rake sq:drop db:create db:migrate`, or
`ar:drop db:create db:migrate` with Active Record.

## Sessions

rack-test keeps cookies between the requests of one test, so a session started
by one request (a login, for example) is there for the next. To start a test
with values already in the session, pass them in the `rack.session` entry of
the request's Rack env, the third argument:

```ruby
it 'shows the posts of the signed-in user' do
  get '/posts/mine', {}, 'rack.session' => { user_id: 1 }
  expect(last_response.body).to eq 'posts of user 1'
end
```

To check what a request stored in the session, read it from `last_request`:

```ruby
post '/posts/create', title: 'Hi'
expect(last_request.env['rack.session'][:last_title]).to eq 'Hi'
```

## Stubbing helpers

Helpers are instance methods of the app, and each request runs on a new
instance of the app class. To stub a helper such as `current_user` in a
controller test, stub it on any instance of the app class that handles the
request.

With RSpec's own mocks (a project generated without `-m`):

```ruby
it 'shows the posts of the current user' do
  allow_any_instance_of(Demo::App).to receive(:current_user).and_return('alice')
  get '/posts/mine'
  expect(last_response.body).to eq 'posts of alice'
end
```

With mocha (`-m mocha`), shown here with minitest. In an RSpec project, write the
check as `expect(last_response.body).to eq 'posts of alice'`:

```ruby
it 'shows the posts of the current user' do
  Demo::App.any_instance.stubs(:current_user).returns('alice')
  get '/posts/mine'
  assert_equal 'posts of alice', last_response.body
end
```

Both remove the stub when the test ends. The generator sets mocha up for RSpec,
minitest and test-unit; with cucumber it only adds the gem and prints how to set
it up.

## Browser Tests with Capybara

rack-test doesn't run JavaScript. To test a page that needs it (an htmx swap, a
`data-confirm` link), drive a real browser with
[Capybara](https://github.com/teamcapybara/capybara) and
[Cuprite](https://github.com/rubycdp/cuprite). You need Chrome or Chromium
installed; it runs without opening a window. Add the gems:

```shell
$ bundle add capybara cuprite --group test
```

Then add this to the end of the test helper:

```ruby
require 'capybara/minitest' # with RSpec: require 'capybara/rspec'
require 'capybara/cuprite'

Capybara.app = Padrino.application
Capybara.default_driver = :cuprite
```

Here is a page whose button asks for confirmation, then changes the page:

```ruby
# app/controllers/posts.rb
Demo::App.controllers :posts do
  get :draft do
    %(<button onclick="if (confirm('Sure?')) this.outerHTML = 'Published'">Publish</button>)
  end
end
```

Its test with RSpec, where `type: :feature` adds Capybara's methods:

```ruby
# spec/browser/posts_spec.rb
require 'spec_helper'

RSpec.describe 'a draft', type: :feature do
  it 'is published after a confirmation' do
    visit '/posts/draft'
    accept_confirm('Sure?') { click_on 'Publish' }
    expect(page).to have_text 'Published'
  end
end
```

The same test with minitest:

```ruby
# test/browser/posts_test.rb
require File.expand_path("#{__dir__}/../test_config.rb")

describe 'a draft' do
  include Capybara::DSL
  include Capybara::Minitest::Assertions

  after { Capybara.reset_sessions! }

  it 'is published after a confirmation' do
    visit '/posts/draft'
    accept_confirm('Sure?') { click_on 'Publish' }
    assert_text 'Published'
  end
end
```

`rake spec` and `rake test` run these tests too. Unlike with rack-test:

- The app runs in another thread, so the browser doesn't see rows from a
  transaction the test hasn't committed. Delete test data after each test instead of
  rolling it back.
- A test can't set `rack.session`; sign in through the login form.
- If the app sets `host_authorization` in the test environment, its
  `permitted_hosts` must include `127.0.0.1`.

Chrome's sandbox doesn't start when Chrome runs as root, or in a Docker container with
the default settings, and the test stops with `Browser did not produce websocket url`.
Set `FERRUM_CHROME_DOCKERIZE=true` to turn the sandbox off.

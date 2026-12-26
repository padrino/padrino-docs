---
chapter: Features
title: Padrino Mailer
---

# Padrino Mailer

This component creates an easy and intuitive interface for delivering email
within a Sinatra application. The [mail](http://github.com/mikel/mail "mail")
library is utilized to do the bulk of the work. There is full support for
rendering email templates, using a html content type and for file attachments.
The Padrino Mailer uses a familiar Sinatra syntax similar to that of defining
routes for a controller.

Always send mail through Padrino's `mailer`, `deliver`, and `email` helpers
rather than calling Padrino's template or helper extensions directly on a
`Mail::Message` you constructed yourself: in Padrino 1.0 `padrino-mailer` will
stop reopening `Mail::Message` process-wide (direct calls print a deprecation
warning once per process in 0.19).

--------------------------------------------------------------------------------

## Configuration

Let's take a look at using the Mailer in an application. By default, the mailer
uses the [built-in sendmail](https://en.wikipedia.org/wiki/Sendmail "built-in sendmail")
binary on the server. However,
[other methods are supported](http://www.rubydoc.info/gems/mail/file/README.md#Sending_an_email_ "mail config").

For example, to use SMTP, add the following declaration to your application:

```ruby
# app/app.rb
set :delivery_method, smtp: {
  address:              'smtp.gmail.com',
  port:                 587,
  user_name:            '<username>@gmail.com',
  password:             '<password>',
  authentication:       :plain,
  enable_starttls_auto: true
}
```

Once those have been defined, email is delivered through SMTP. A single message
can choose another method with `via`, in a mailer or as shown in
[Quick Usage](#quick-usage).

You can also configure the mailer to not send emails during development or
testing. This can be done with:

```ruby
# app/app.rb
set :delivery_method, :test
```

When set, every message is added to the test mailer, also one with a `via` of its
own, so your tests send nothing. Retrieve them with:

```ruby
Mail::TestMailer.deliveries
```

To send real email, but all of it to one address, as on a staging server, change
every message just before it's delivered:

```ruby
# app/app.rb
configure :staging do
  require 'mail'

  Mail.register_interceptor(Class.new do
    def self.delivering_email(message)
      message.to  = 'staging@padrinorb.com'
      message.cc  = nil
      message.bcc = nil
    end
  end)
end
```

Don't use `mailer_defaults to: ...` for this: a message that sets its own `to`
is sent there.

--------------------------------------------------------------------------------

## Quick Usage

Padrino supports sending any arbitrary email (using either sendmail or SMTP)
right from your controllers. This is ideal for 'one-off' emails where the 'full'
mailer object is simply unnecessary or too heavy for your simple task.

Delivering an email within your controller is simple:

```ruby
# app/controllers/session.rb
MyAppName.controllers :session do
  post :create do
    email(
      from: 'tony@reyes.com',
      to: 'john@smith.com',
      subject: 'Welcome!',
      body: 'Body'
    )
  end
end
```

This simple helper will accept any of the standard email attributes and deliver
your email in a single command. You can also use a block, render a template for
the body and specify a delivery method:

```ruby
# app/controllers/session.rb
MyAppName.controllers :session do
  post :create do
    email do
      from 'tony@reyes.com'
      to 'john@smith.com'
      subject 'Welcome!'
      body render('email/registered')
      via :sendmail
    end
  end
end
```

This is all you need to send simple emails. However, Padrino also supports a
more 'structured' mailer system as well.

--------------------------------------------------------------------------------

## Mailer Usage

To use the structured mailer syntax, we should define a custom mailer using the
`mailer` block:

```ruby
# app/mailers/sample_mailer.rb
MyAppName.mailer :sample do
  email :registration_email do |name, email|
    from 'admin@site.com'
    to email
    subject 'Welcome to the site!'
    locals :name => name, :email => email
    content_type :html # optional, defaults to :plain
    render 'sample/registration_email'
  end
end
```

Note that this can be created much easier by using the padrino-mailer generator
in the terminal:

```shell
$ padrino g mailer Sample registration_email
```

This mailer defines a mail route called `registration_email` within the `sample`
mailer. The `registration_email` route accepts the name and email arguments.
Arguments are passed to the email body template via the `locals` method. The
render command renders the email body template with the local variables, which
should be defined in `[views_path]/mailers/sample/registration_email.erb` as
shown below:

```erb
<%# ./views/mailers/sample/registration_email.erb %>
This is the body of the email and can access the <%= name %> variable.
That‘s all there is to defining the body of the email which can be in plain text
or html.
```

Note that the mailer has full support for content type resolution and the email
could also be in the path `./views/mailers/sample/registration_email.html.erb`
or `./views/mailers/sample/registration_email.plain.erb` specifying the mime
type in the file name as well.

Inside a message, `render` looks for templates in the mailer's own folder. With
no argument it renders the template named after the message, so a plain
`render` in the example above is the same as `render 'sample/registration_email'`.
A name without a slash, such as `render 'congrats'`, renders
`[views_path]/mailers/sample/congrats.erb`.

Once the mailer has been defined and the template written, the email route can
be invoked by the `deliver` method:

```ruby
deliver(:sample, :registration_email, 'Bob', 'bob@bobby.com')
```

And that will then deliver the email according the configured options.

The visitor waits while the email is sent. To send it after the response instead, see
[Background Jobs](/guides/features/background-jobs/ "Background Jobs").

--------------------------------------------------------------------------------

## Multipart Emails

The mailer supports [multipart emails](https://en.wikipedia.org/wiki/MIME "multipart emails")
quite easily:

```ruby
# app/mailers/sample_mailer.rb
MyAppName.mailer :sample do
  email :email_with_parts do
    from 'admin@site.com'
    # ...
    text_part { render('path/to/basic.text')  }
    html_part { render('path/to/basic.html') }
  end
end
```

You can even specify multiple part types using the `provides` declaration:

```ruby
# app/mailers/sample_mailer.rb
MyAppName.mailer :sample do
  email :email_with_parts do
    from 'admin@site.com'
    # ...
    # renders path/to/basic.html.erb and path/to/basic.plain.erb
    provides :plain, :html
    render 'path/to/basic'
  end
end
```

These will deliver a multipart/alternative email with the appropriate plain text
and html sections.

--------------------------------------------------------------------------------

## File Attachments

Using the mailer attaching files to a message is easy:

```ruby
# app/mailers/sample_mailer.rb
MyAppName.mailer :sample do
  email :email_with_files do
    from 'admin@site.com'
    # ...
    body "Here are your files!"
    add_file :filename => 'somefile.png', content: File.read('/somefile.png')
    add_file '/full/path/to/some-other-file.png'
  end
end
```

This will deliver your email with the appropriate body and the specified files
attached. Set the `content_type` first, then the body, and add the files last.

--------------------------------------------------------------------------------

## Defaults

To define mailer defaults for a message, we can do so app-wide or within a
`mailer` block.

```ruby
# app/app.rb
# Application-wide mailer defaults
set :mailer_defaults, from: 'admin@padrinorb.com'

# app/mailers/sample_mailer.rb
MyAppName.mailers :sample do
  defaults content_type: :html
  email :registration do |name, age|
    # Uses default 'content_type' and 'from' values but can also overwrite them
    to      'user@domain.com'
    subject 'Welcome to the site!'
    locals  name: name
    render  'sample/registration'
  end
end
```

Using defaults makes sending email even easier when certain attributes are
repeated between messages. In a mailer, what a message sets wins over the
mailer's `defaults`, and those win over the app's `mailer_defaults`. An email sent
with `email` uses `mailer_defaults` for what its block and attributes don't set.

Defaults can also be settings of the message, such as `locals`, `via` or
`add_file`. A default `render` or `body` is for the messages that have no body
of their own, and a default `add_file` is attached to every message next to its
own files.

--------------------------------------------------------------------------------

## Rendering Variations

To render a short body inline:

```ruby
# app/mailers/sample_mailer.rb
MyAppName.mailer :sample do
  email :short_email do |name, user|
    # ...
    body 'This is a short body defined right in the mailer itself'
  end
end
```

To render a different template:

```ruby
# app/mailers/sample_mailer.rb
MyAppName.mailer :sample do
  email :custom_email do |name, user|
    # ...
    render('path/to/template') # relative to views_path/mailers
  end
end
```

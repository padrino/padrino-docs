---
chapter: Features
title: Localization
---

# Localization

Padrino supports full localization in:

- padrino-support (date formats, time formats etc ...)
- padrino-admin (admin language, orm fields, orm errors, etc ...)
- padrino-helpers (currency, percentage, precision, duration etc ...)

Each of them ships translations for these 21 languages:

- Czech
- Danish
- German
- English
- Spanish
- French
- Italian
- Dutch
- Norwegian
- Russian
- Polish
- Brazilian Portuguese
- Turkish
- Ukrainian
- Hungarian
- Latvian
- Romanian
- Swedish
- Traditional Chinese
- Simplified Chinese
- Japanese

--------------------------------------------------------------------------------

## Provide your translations

Download and translate these files:

- [padrino-support.yml](https://raw.githubusercontent.com/padrino/padrino-framework/master/padrino-support/lib/padrino-support/locale/en.yml)
- [padrino-admin.yml](https://raw.githubusercontent.com/padrino/padrino-framework/master/padrino-admin/lib/padrino-admin/locale/admin/en.yml)
- [padrino-helpers.yml](https://raw.githubusercontent.com/padrino/padrino-framework/master/padrino-helpers/lib/padrino-helpers/locale/en.yml)

Then add each translated file next to the original, in the same `locale` folder of
[padrino-framework](https://github.com/padrino/padrino-framework), and open a pull request.

--------------------------------------------------------------------------------

## How to localize your app

The request's locale can be set in a [route filter](http://padrinorb.com/guides/controllers/route-filters/):

```ruby
# app/app.rb
use I18n::Middleware

before do
  I18n.locale = :de
end
```

Or within a route:

```ruby
get "/" do
  I18n.locale = :de
end
```

`I18n.locale` belongs to the thread, and a server uses the same thread for many
requests. `use I18n::Middleware` (part of the i18n gem) returns to the default
locale after each request. Without it, a visitor can get the language of the
visitor before, unless a filter sets the locale for every request.

By default Padrino will search for all `.yml` or `.rb` files located in
`app/locale`; as an example try to add the following to your
`app/locale/de.yml`:

```yml
de:
  foo: Bar
```

in your view or controller or wherever you prefer add:

```ruby
I18n.t('foo')
```

you will get:

```
=> "Bar"
```

For more ways to configure the locale see [Sinatra's I18n recipe](https://web.archive.org/web/20190910114832/http://recipes.sinatrarb.com/p/development/i18n).

--------------------------------------------------------------------------------

## Translate Models (ActiveRecord)

Translating models via Padrino requires few seconds thanks to a built-in rake
task!

Assuming the following Account model:

```ruby
create_table :accounts do |t|
  t.string :surname
  t.string :name
  t.string :email
  t.string :salt
  t.string :crypted_password
  t.string :role
end
```

add this to your `boot.rb` (or anywhere else):

```ruby
Padrino.before_load do
  I18n.default_locale = :it
end
```

run padrino rake task for localizing your model:

```shell
$ padrino rake ar:translate
```

A new `it.yml` file will be created into `/app/locale/models/account/it.yml`
with the following:

```yml
it:
  models:
    account:
      name: Account
      attributes:
        id: Id
        name: Name
        surname: Surname
        email: Email
        salt: Salt
        crypted_password: Crypted password
        role: Role
```

You can now edit your generated `it.yml` file to reflect your current locale
(Italian):

```yml
it:
  models:
    account:
      name: Account
      attributes:
        id: Id
        name: Nome
        surname: Cognome
        email: Email
        salt: Salt
        crypted_password: Crypted password
        role: Role
```

padrino-admin will now use your newly created yml file for translating the
column names of grids, forms, `error_messages` etc ...

--------------------------------------------------------------------------------

## Form Builders

[Form builder](http://padrinorb.com/guides/application-helpers/form-builders/) labels are
automatically translated:

```haml
= form_for :account, url(:accounts, :create, format: :js), remote: true do |f|
  %table
    %tr
      %td=f.label :name
      %td=f.text_field :name
    %tr
      %td=f.label :surname
      %td=f.text_field :surname
    %tr
      %td=f.label :role
      %td=f.select :role, options: %w[admin editor]
```

It looks for translations with a key of `models.MODEL.attributes.ATTRIBUTE` where `MODEL` is
the name of the model passed to `form_for` and `ATTRIBUTE` is the given attribute name.

---
chapter: Application Helpers
title: Nested Object Form Support
---

# Nested Object Form Support

Nested object forms allow a single form to build and update a parent record
together with related child records. Let's take a simple example of a person
with an address. Here are the related pseudo models:

```ruby
class Person < ORM::Base
  has_many :addresses, class_name: 'Address'
  accepts_nested_attributes_for :addresses, allow_destroy: true
end

class Address < ORM::Base
  belongs_to :person
end
```

The model declarations are dependent on your chosen ORM. Check the documentation
to understand how to declare nested attributes in your given ORM component.
Given those models and enabling nested attributes for the association, the
following view will allow nested form creation:

```haml
= form_for @person, '/person/create' do |f|
  = f.text_field :name
  = f.text_field :favorite_color
  = f.fields_for :addresses do |address_form|
    = address_form.label :street
    = address_form.text_field :street
    = address_form.label :city
    = address_form.text_field :city
    - unless address_form.object.new_record?
      = address_form.check_box '_destroy'
      = address_form.label '_destroy', caption: 'Remove'
  = submit_tag 'Save'
```

This produces nested field names such as `person[addresses_attributes][0][street]`
so the controller can pass `params[:person]` straight through to the parent
model.

Pass the association name as a **symbol** (such as `f.fields_for :addresses`),
not a model object — passing a model instance directly to `f.fields_for` raises
a `TypeError`. To supply a specific record or collection, pass it as the second
argument:

```ruby
f.fields_for :addresses                 # uses @person.addresses
f.fields_for :addresses, address        # single record
f.fields_for :addresses, @addresses     # explicit collection
f.fields_for :addresses, address, index: i
```

`f.fields_for` adds a hidden field with the primary key of each saved record, so
that your ORM can tell which one to update. If the block makes its own field for
the key, that one is sent instead. To leave the key out, for a form that adds
copies or an action that replaces every child, pass `include_id: false`:

```ruby
f.fields_for :addresses, include_id: false
```

Use the standalone view helper `fields_for(@address)` (without `f.`) only when
you want unnested field names such as `address[street]`.

## Sequel

With Sequel, load the `nested_attributes` plugin in the parent model:

```ruby
class Person < Sequel::Model
  plugin :nested_attributes
  one_to_many :addresses
  nested_attributes :addresses, destroy: true
end
```

The form differs from the one above in two places. Sequel models answer `new?`
instead of `new_record?`, and the box that removes a record is called
`_delete`:

```haml
= f.fields_for :addresses do |address_form|
  = address_form.label :street
  = address_form.text_field :street
  - unless address_form.object.new?
    = address_form.check_box '_delete'
    = address_form.label '_delete', caption: 'Remove'
```

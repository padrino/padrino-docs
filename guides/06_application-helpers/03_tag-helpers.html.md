---
chapter: Application Helpers
title: Tag Helpers
---

# Tag Helpers

Tag helpers are the basic building blocks used to construct html 'tags' within a
view template. There are three major functions for this category: `tag`,
`content_tag` and `input_tag`.

The `tag` and `content_tag` are for building arbitrary html tags with a name and
specified options. If the tag contains 'content' within then `content_tag` is
used. For example:

```erb
tag(:br, style: 'clear:both') # => <br style="clear:both" />
content_tag(:p, 'demo', class: 'light') # => <p class="light">demo</p>
```

The `input_tag` is used to build tags that are related to accepting input from
the user:

```erb
input_tag :text, class: 'demo' # => <input type="text" class="demo" />
input_tag :password, value: 'secret', class: 'demo'
```

Note that all of these accept html options and result in returning a string
containing html tags.

## List of Tag Helpers

- `tag(name, options = nil, open = false)`
  - Creates an html tag with the given name and options
  - `tag(:br, { style: 'clear:both' }, true)` => `<br
    style="clear:both">`
- `content_tag(name, content, options = nil, &block)`
  - Creates an html tag with given name, content and options
  - `content_tag(:p, 'demo', class: 'light')` => `<p class="light">demo</p>`
  - `content_tag(:p, class: 'dark') { ...content... }` => `<p
    class="dark">...content...</p>`
- `input_tag(type, options = {})`
  - Creates an html input field with given type and options
  - `input_tag :text,     class: 'demo'`
  - `input_tag :password, value: 'secret', class: 'demo'`

## HTML Attributes and Values

`tag`, `content_tag`, and the helpers built on them format attributes according
to the HTML standard:

- Boolean attributes (`open`, `async`, `nomodule`, `inert`, `controls`,
  `playsinline`, etc.) are written by name (e.g. `open="open"`) for `true`,
  while String or Symbol values are kept (`hidden: 'until-found'`).
- True/false ARIA attributes (`aria-hidden`, `aria-expanded`, `aria-checked`,
  `aria-current`, etc.), `spellcheck`, `draggable`, `contenteditable`, and
  `writingsuggestions` write `="false"` for `false`; pass `nil` to omit them.
- `popover`, `crossorigin`, `preload`, `translate`, and `autocorrect` write an
  empty value (`""`) for `true`; pass `'true'` if you need the literal string.
- `class:` accepts an Array or Hash of class names to conditions (also via the
  `class_names` helper):

```ruby
content_tag(:div, 'Card', class: ['card', { active: true, hidden: false }], 'aria-hidden': false)
# => <div class="card active" aria-hidden="false">Card</div>
```

Tag and attribute names are written as valid HTML names: characters not allowed
in HTML names (whitespace, controls, quotes, `<`, `>`, `/`, `=`, and Unicode
noncharacters) are replaced with `_`, tag names not starting with an ASCII
letter get a leading `_`, empty attribute names become `_` (`data: { '' => 1 }`
writes `data-_="1"`), and invalid byte sequences are scrubbed (UTF-16/UTF-32
attribute values should be encoded to UTF-8 first).

`BigDecimal` values in tag attributes, content, form fields, and
`number_with_delimiter` are formatted in shortest plain decimal form (`9.99`,
`10` without `.0`); format explicitly (e.g. `number_with_precision`) where
fixed decimal places are needed.

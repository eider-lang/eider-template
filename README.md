# eider-template

**HTML templates for [Eider](https://github.com/eider-lang/eider-lang) that escape every value for the place it appears in.**

[Template language](docs/reference.md#the-template-language) · [API](docs/reference.md#api) · [What is refused](docs/reference.md#what-is-refused) · [Changelog](CHANGELOG.md)

> [!WARNING]
> **Alpha.** The API changes with Eider's minor versions. Escaping has limits you should know: trusted HTML is not checked, an allowed URL can
> still lead to a hostile site, and a script can still misuse the data it is given. Do not render templates written by untrusted people.

- **You can't pick the wrong escaping.** The parser follows the HTML around every `{{ value }}` and escapes it as text, an attribute, a URL,
  a string or value in a script, CSS or a comment.
- **Unsafe places are errors.** Where no escaping is known to be safe, such as a tag name or a script's template literal, the template is
  refused, with the line and column.
- **Mistakes stop the build.** A template can be parsed and compared with your data type while the program is compiled. A misspelled field is
  a compile error.
- **One way around escaping, easy to find.** Only a value of type `template.TrustedHtml` is written as it is. Search your code for `trusted`
  (any case) to see every use.
- **Layouts, partials, loops and a few filters.** Everything else you compute in Eider.
- **Pure.** It needs no capability and has no dependencies.

## Get started

```sh
eider new pages && cd pages
eider add template --git https://github.com/eider-lang/eider-template.git --version 0.13.0
```

It needs no grant. Then `import template`, and put `@[derive(TemplateData)]` on the types a template reads.

## Examples

### A page

`views/hello.html`:

```html
<h1>{{ title }}</h1>
{% if note %}<p class="note">{{ note }}</p>{% end %}
<ul>
{% for link in links %}
  <li><a href="{{ link.url }}" title="{{ link.label }}">{{ loop.index }}. {{ link.label }}</a></li>
{% else %}
  <li>No links.</li>
{% end %}
</ul>
<a href="/search?q={{ title }}">Search for this title</a>
```

`main.ei` (also `tests/readme_test.ei`):

```rust
import template

@[derive(TemplateData)]
type Link = { label: String, url: String }

@[derive(TemplateData)]
type Page = { title: String, note: Option[String], links: List[Link] }

// Parsed and compared with `Page` while the program is compiled: an error in the template,
// or a name `Page` does not have, stops the build with the template's line and column.
const PAGE: template.Template = comptime template.must_check[Page](template.must_parse(embed("views/hello.html")))

fn main() uses io {
    let links = List[
        Link(String.from("Eider & friends"), String.from("https://example.com/?a=1&b=2")),
        Link(String.from("<script>alert(1)</script>"), String.from("javascript:alert(1)")),
    ]
    let page = Page(String.from("Links <today>"), Some(String.from("2 > 1")), links)
    match PAGE.render(page) {
        Ok(html) => print(html)
        Err(e) => print(template.error_text(e))
    }
}
```

It prints:

```html
<h1>Links &lt;today&gt;</h1>
<p class="note">2 &gt; 1</p>
<ul>

  <li><a href="https://example.com/?a=1&amp;b=2" title="Eider &amp; friends">1. Eider &amp; friends</a></li>

  <li><a href="#unsafe-url" title="&lt;script&gt;alert(1)&lt;/script&gt;">2. &lt;script&gt;alert(1)&lt;/script&gt;</a></li>

</ul>
<a href="/search?q=Links%20%3Ctoday%3E">Search for this title</a>
```

The title is written as text in the heading and as a part of a URL in the last line. The `javascript:` link became `#unsafe-url`.

### A mistake in a template

With `{{ titel }}` in the first line of the file, the build stops:

```text
error[E0807]: comptime evaluation of `PAGE` failed: eider: runtime error: 1:5: `titel`: the data has no field `titel` here (template/template.ei:3701)
```

Templates that are not known at build time can be parsed at run time with the same checks. The reference has
[an example with a layout, a partial and trusted HTML](docs/reference.md#api).

## What is in the box

| Page | What it has |
|---|---|
| [Compile time or run time](docs/reference.md#compile-time-or-run-time) | Where the parser runs, and what that costs |
| [The template language](docs/reference.md#the-template-language) | Every tag and filter |
| [Data](docs/reference.md#data), [API](docs/reference.md#api) | The types a template reads; the functions, and the escapers on their own (`template.escape`) |
| [What a value becomes](docs/reference.md#what-a-value-becomes) | The escaping for every place |
| [What is refused](docs/reference.md#what-is-refused) | Every place where a value is an error, and [what is followed in `<svg>` and `<math>`](docs/reference.md#what-is-followed-in-svg-and-math) |

## Limits

- **`trusted_html(x)` writes `x` as it is.** If it holds anything a user chose, that is an injection, and nothing here will catch it.
- **URLs are checked for their scheme, not their target.** Open redirects and links to phishing pages are yours to prevent.
- **Scripts can undo the escaping.** One that passes its data to `eval` or `innerHTML` makes its own injection.
- **The HTML is followed, not validated,** and only as a whole page of `text/html`. Pages put together from separate renders are not followed;
  use `{% include %}` and layouts.
- **No Content-Security-Policy, nonces, CSRF tokens or HTML sanitizing.** Use those as well.
- **No limits on output size or render time.**
- No expressions, and no `{% if %}` or `{% for %}` inside `<script>` and `<style>`.

Read the full lists: [What is not guaranteed](docs/reference.md#what-is-not-guaranteed) and
[Not implemented](docs/reference.md#not-implemented).

## Development

```sh
sh scripts/build.sh    # check every module
sh scripts/test.sh     # build, then run the tests
```

What each test covers, toolchains and versions: [docs/development.md](docs/development.md).

## License

Copyright 2026 klxdev. Licensed under the [Apache License, Version 2.0](LICENSE).

# Developing eider-template

```sh
sh scripts/build.sh     # check every module
sh scripts/test.sh      # build, then run tests/*.ei against their .out files
EIDER_TOOLCHAIN=../eider-lang sh scripts/test.sh   # the same, against an eider-lang checkout
```

The scripts use the toolchain [`eider`](https://github.com/eider-lang/eider-lang/blob/main/docs/site/tooling/eider.md)
picks: `$EIDER_TOOLCHAIN` (an installed toolchain's directory, or an eider-lang checkout for
unreleased work), else the installed release for `eider.toml`'s `eider = "0.13"`. The toolchain's
`VERSION` must have this package's MAJOR.MINOR, else they stop with exit 2 and say which
release to use.

The tests: `context_test` (what the parser accepts and refuses, with positions), `places_test` (the same for scripts, styles, event handlers, unquoted values and comments, and what is written there), `xss_test` and `breakout_test` (the payload corpora), `document_test` (`<svg>`, `<math>`, `<noscript>`, `<select>`, `<frameset>`, `<template>`, CDATA, the first `type`, loops, templates inside others, the SVG attributes that take `url(..)`), `structure_test` (148536 generated templates, each rendered with harmless and with hostile values and read six ways: the structure of the output must be the same), `syntax_test` (`{% raw %}`, white-space control, `{% super %}`, filters, `render_to`), `render_test` (every tag and kind of value, layouts, includes, render errors), `check_test` (templates against a type), `pages_test` (48 ordinary pages with icons, charts, `<foreignObject>` labels, MathML, `<noscript>`, `<select>`, layouts and partials: all must render), `views_test` (a set embedded and checked at compile time, with its golden page), `escape_test` (the escapers), `fuzz_test` (4000 templates put together from fragments: the parser and the renderer must not trap, and the limits on nesting), and the two README programs.

## Versions

`VERSION` and `eider.toml` hold this package's version (semver). Before 1.0 its MAJOR.MINOR
follows the Eider toolchain it goes with (`eider = "0.13"`) and its PATCH is its own;
`CHANGELOG.md` lists the changes.

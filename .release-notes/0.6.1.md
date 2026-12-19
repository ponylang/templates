## Fix variable names that start with a keyword

Some variable names that start with a template keyword were read as the keyword followed by the rest of the name. `{{ iffy }}` was read as `{{ if fy }}`. The template then failed to parse, or, when a later `{{ end }}` closed the block, rendered the wrong output without an error. The affected names start with `if`, `ifnot`, `elseif`, `else`, `end` or `block`, such as `iffy`, `ifnotable`, `elsewhere`, `ending` and `blocklist`.

```pony
let template = Template.parse("Hi {{ iffy }} there")?
let values = TemplateValues
values("iffy") = "world"
template.render(values)?
// Before: Template.parse raised an error
// After: "Hi world there"
```

A name that starts with a keyword is no longer split. `{{ iffy }}`, `{{ ending }}`, `{{ blocklist }}` and `{{ elsewhere }}` are variable lookups.

Before this fix, a template could join a keyword to the name after it. `{{ ifname }}` worked as `{{ if name }}`, and `{{ forx in xs }}` and `{{ for x inxs }}` worked as `{{ for x in xs }}`. These joined forms no longer work. Put a space after each keyword.

`{{ ifname }}`, `{{ ifnotname }}` and `{{ blockname }}` are now variable lookups and open no block, so the template fails to parse: an `{{ end }}` is left with no block to close. The joined loop forms also fail to parse.

`{{ elseifname }}` raises no error. It is now a variable lookup inside the `if` block. `{{ if a }}A{{ elseifb }}B{{ end }}` now renders `A`, the value of `elseifb`, and `B` when `a` is set, and nothing when `a` is not set. Search your templates for `elseif` followed directly by a name.

## Require a complete raw tag to open a raw block

Previously, `{{ raw | upper }}` opened a raw block and treated everything up to the next `{{ end }}` as literal text. It now applies `upper` to the variable named `raw`, just like `{{ raw|upper }}`.

Use `{{ raw }}` or a trimmed form such as `{{- raw -}}` to open a raw block. Use only spaces or tabs around `raw`. A space followed by a newline after `raw` used to open a block. It now reads the variable named `raw`.

Tags such as `{{ raw x }}` and `{{ raw-html }}` now cause a parse error. If a tag starts with `{{ raw` followed by a space and has no closing braces, it now renders as literal text.

## Close raw blocks at the first end tag after unmatched braces

An unmatched `{{` inside a raw block could hide the closing tag. The template either failed to parse or included the closing tag and more text in the output.

The first `{{end}}` now closes the block even when the raw text ends in an opening brace. For example, `{{raw}}{{{end}}` now renders `{`.

## Reject statement keywords with missing arguments

Previously, `{{ extends }}{{ block c }}Hi{{ end }}` rendered `Hi` without a base template. The parser treated `extends` as a variable name. It now reports a parse error. Give the base template a name, as in `{{ extends "base" }}`.

If a statement starts with a lookup of a variable named `if`, `ifnot`, `for`, `include`, `extends` or `block`, rename the variable in both the template and the values you supply. For example, change `{{ include | upper }}` to `{{ include_text | upper }}` and supply the value under `include_text`.

Longer names such as `{{ iffy }}` and property names such as `{{ item.if }}` still work.


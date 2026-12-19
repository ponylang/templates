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


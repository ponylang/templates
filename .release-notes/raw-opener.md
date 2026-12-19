## Require a complete raw tag to open a raw block

Previously, `{{ raw | upper }}` opened a raw block and treated everything up to the next `{{ end }}` as literal text. It now applies `upper` to the variable named `raw`, just like `{{ raw|upper }}`.

Use `{{ raw }}` or a trimmed form such as `{{- raw -}}` to open a raw block. Use only spaces or tabs around `raw`. A space followed by a newline after `raw` used to open a block. It now reads the variable named `raw`.

Tags such as `{{ raw x }}` and `{{ raw-html }}` now cause a parse error. If a tag starts with `{{ raw` followed by a space and has no closing braces, it now renders as literal text.

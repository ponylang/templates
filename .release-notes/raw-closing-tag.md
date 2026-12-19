## Close raw blocks at the first end tag after unmatched braces

An unmatched `{{` inside a raw block could hide the closing tag. The template either failed to parse or included the closing tag and more text in the output.

The first `{{end}}` now closes the block even when the raw text ends in an opening brace. For example, `{{raw}}{{{end}}` now renders `{`.

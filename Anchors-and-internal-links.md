Spell supports invisible anchor markers that can be placed anywhere in the text,
and internal links that jump to those anchors. Links work both within the same
chapter and across chapter boundaries.

## Defining an Anchor

Place an anchor on any line using curly braces with a hash prefix:
```
{#my-anchor}
```
The anchor renders as an invisible Tag with the given id. It can stand on
its own line or appear inline within a paragraph:
```
The following section {#key-concept} explains the core idea.
```
Anchor ids may contain letters, digits, hyphens and underscores.

## Linking to an Anchor

Use standard Markdown link syntax with a `#` prefix to reference an anchor:
```
[Jump to key concept](#my-anchor)
```

Spell automatically resolves whether the target anchor is in the same chapter
or a different one and generates the correct relative path in the EPUB output.

## Cross-Chapter Links

Links across chapters work identically — no special syntax is required.

Spell performs a two-pass scan: it collects all anchor positions in pass one,
then resolves all link targets in pass two.

## Notes

- Anchor ids must be unique across the entire document including all included files.
- Duplicate ids produce a warning and the second occurrence is ignored.
- Anchors inside backtick code spans are not processed.
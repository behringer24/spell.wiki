# Index Entries

Spell can mark terms in the running text as index entries. The term is rendered
normally in the text and simultaneously registered in a named index for later
output as a keyword index chapter.

## Basic Syntax
%[term](IndexName)

The term appears in italic (CSS class `index-entry`). An invisible anchor is generated at that position so the index can
link back to the exact location.
**Example:**
```
The %[printing press](Technology) was invented by Johannes Gutenberg around 1440.
```

## Canonical Term — Grouping Variants

When the word in the text differs from the desired index heading — for example
singular vs. plural, or inflected forms — a canonical term can be specified
after a pipe character:
```
%[display term](IndexName|canonical term)
```
All variants with the same canonical term are grouped under one entry in the
generated index.

**Example:**
```
The first %[steam engine](Technology|Steam engine) changed industry forever.
By the mid-1800s %[steam engines](Technology|Steam engine) were everywhere.
The efficiency of %[steam-powered machines](Technology|Steam engine) kept improving.
```

All three variants appear under a single **Steam engine** heading in the index,
each with a numbered link back to its position in the text.

## Multiple Indexes

A term can belong to different indexes at the same time by using separate
markers on the same line:
```
%[James Watt](James Watt) improved the %[steam engine](Technology|Steam engine).
```

## Notes
- Index entries inside backtick code spans are not processed.
- The CSS class `index-entry` applies `font-style: italic` in the default
  stylesheet. Override this in a custom CSS file if needed.
- Index names are case-sensitive: `Technology` and `technology` are separate indexes.

# Index Output

After marking terms throughout the text with `%[term](IndexName)`, a keyword
index chapter can be generated at any position in the document — typically at
the end of the book.

## Syntax

%index[IndexName](Title)

`IndexName` must match the name used in the index entry markers. `Title` is
the human-readable heading displayed in the chapter and the EPUB table of
contents.

**Example:**
```
%index[Technology](Technical Terms)
```

## Multiple Indexes

Each `%index` command generates one separate chapter. Call it multiple times
for multiple indexes:
```
%index[Technology](Technical Terms)

%index[Persons](Notable Persons)
```

## Output Format

### Single occurrence

A term that appears only once in the text is rendered as a direct link:
Printing press → [link to position]

### Multiple occurrences

A term that appears more than once — including grouped variants — is rendered
with the canonical term followed by numbered links, one per occurrence:
Steam engine 1 2 3 4

The numbers are spaced generously for comfortable tapping on touch screens esp. e-book readers.

## EPUB3 Semantics

The generated index chapter uses EPUB3 structural semantics for compatibility
with reading systems that support index navigation:

| Element | `epub:type` |
|---|---|
| Wrapping section | `index` |
| Entry list | `index-entry-list` |
| Each entry | `index-entry` |
| Term label | `index-term` |
| Link list | `index-locator-list` |
| Each link | `index-locator` |

Index entry markers in the running text receive `epub:type="index-term"` as well.

## Notes
- The `%index` command flushes the current chapter before generating the index
  chapter, so it should appear on its own line with a blank line above.
- If no entries have been registered for the given `IndexName`, a warning is
  logged and no chapter is generated.
- The title parameter is required for meaningful navigation labels. Without it,
  the technical index name is used as the chapter heading.
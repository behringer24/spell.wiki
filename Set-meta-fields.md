## Meta fields
On the top level - even before your first `# First Headline` you want to have a block which sets the EPUB meta fields, like:
```
$[title](My Booktitle)
$[author](John Doe)
$[language](EN)
$[uuid](18b04cfb-6d81-405f-833f-aa5182212bbb)
$[series](My Series)
$[entry](2)
$[date](2024-01-15)
$[rights](© 2024 John Doe. All rights reserved.)
$[source](https://example.com/original)
$[relation](https://example.com/related)
$[type](Text)
```
the name of the meta field in the square brackets have to be all lower case or they won't be identified by *spell*.

### Title
This is the titel of your book. This is usually not the same as your first headline which names your first chapter. Ebook readers use this information for listing your book in you library. usually it is also represented on the cover image.

### Author
The name of the author. Multiple Authors can be added by just repeating this command for every author. Ebook readers or tools like Calibre use this information for displaying the name and searching/filtering for this author.

### Series
Sets the series-name this book belongs to. A book can be in a set or in a series, but not in both. See also `Entry` below.

### Set
Sets the set-name this book belongs to. A book can be in a set or in a series, but not in both. See also `Entry` below.
```
![set]("My Series")
![entry]("2")
```

### Entry
Set the entry number in the set or series of this book. This is optional, but if specified it must be a repeating dotted decimal number. (like 1.2.3.4.5.6 or just 2).

This is only valid to set for books that have a series or set name attached to them.

### UUID
Manually assigns a unique ID to the book. The UUID follows a standard and is formated like in our example 18b04cfb-6d81-405f-833f-aa5182212bbb. There are online generators to generate a random unique number.

If set, this UUID overrides the default UUID that is automatically generated for this epub. Since many ebook readers use the UUID to identify a book it's usually wise to assign the same UUID to different revisions of a book.

### Language
The language your book is written in, using ISO codes. Like `DE` for German, `EN` for English and `FR` for French.

### Date
The date of the release of the book in format YYYY-MM-DD.

### Rights
A typical copyright string or license information.

### Source
A text and/or link describing the sources for the provided content.

### Relation
A descriptive link to other related work.

### type
DCMI-Type of the provided work, usually Text should be a good default but also: Dictionary, Fiction, etc.
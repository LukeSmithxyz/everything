# Contributing

Use public domain texts. Check the translation as well as the original.

## Adding a text

Put the Markdown file under the closest section of `content/`. For a work in several parts, use a directory with an `_index.md` and one file per chapter. Put shared metadata under `cascade` in `_index.md` so each chapter inherits it.

Write `authors` as a list, even for one author.

```yaml
---
title: "The Confession of St. Patrick"
authors: ["St. Patrick"]
source: "https://en.wikisource.org/wiki/The_Most_Ancient_Lives_of_Saint_Patrick/The_Confession_of_St._Patrick"
t:
  by: "James O'Leary"
  d: 1874
---
```

Use `subtitle` for a subtitle and `originaltitle` for the title in the original language. For verse, set `poem: true` for narrower margins and use a backslash between lines of a stanza.

## Dates

Use years only. The same date fields work under `e` for an event, `a` for when the work was written and `t` for a translation. Author lifespans belong in `data/authors.yaml`.

| Field | Meaning |
| --- | --- |
| `d` | The year, or the last year of a range |
| `b` | First year of a range |
| `c: true` | Approximate year for `d` |
| `sc: true` | Approximate year for `b` |
| `range: true` | Show a range even if the first year is unknown |

For translations, `t.by` names the translator and `t.l` gives the original language.

## Chapter order

Set `order` to the chapter number in each file. If the titles do not include numbers, set `shownums: true` in the parent `_index.md` to display them in the list.

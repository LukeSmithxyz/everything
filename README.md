# Unnamed universal archive project

The goal is just to have one website where all major and important text sources of history, science, church, society, etc. are in one easily browsable site.

I don't know why anyone hasn't done this in the many decades since the internet has been in existence.

Tagging and other indexing will be done later. As of now, you just browse the site by the directory structure, which might change now, but in the future, I plan to keep stable for URLs.

URL will temporarily be `books.lukesmith.xyz`.

This is a functional, but ugly, WIP. I am only publishing this repo now because I need it to be on the web for my own development purposes.

All of the works included in this project are in the Public Domain.

## Scripts and Mass-editing

### Download Scripts

- `mkbooks` create files based on `_index.md`
- `dla` downloads a file from various sources, converting them to markdown as well as possible.
- `chmeta` changes metadata. See below. Just a wrapper for `yq-go`.

# Metadata Specification

Here is what the somewhat obscure, but very important metadata tags do. The site will generate information based on these tags:

```
title: "This a hypothetical work"
subtitle: "Here is a subtitle"		# Optional
originaltitle: "Zis is a heeposetical woghk"	# If the work has an original title, perhaps, but not necessarily in another language.
authors:
  - "Author One"	# Note that even if there is only one author, you must use this format (with a list item).
  - "Another author"
e:			# "e" for "event." For works of history especially, this tells us when an event happened. ONLY USE YEARS.
  b: 200		# This is an optional "beginning/birth" date tag.
  d: 250		# THIS IS THE PRIMARY DATE TAG. If used with `b`, it will be a range
  c: true		# Think "circa," this means that the `d` tag is only an approximation and will show as such.
  range: true		# This forges there to show a range of dates, even if there is no `b` tag. E.g. normally if no `b`, but `d`
a:
  b: 300		# Note that `b` here means the (optional) beginning time of writing. It is not an author's birth, which is stored in site data.
  d: 302		# THIS IS THE PRIMARY DATE TAG (for the date of authorship)
  c: true		# Means the same as above if necessary. All other variables like `sc` and `range` can work here too if necessary.
order:			# This is the order the piece appears in the larger work. Could be chapter or book number in a collection.
shownums: true		# If this work has subpages, this causes its subpages to show their own `order` number in the list. This is if you have named titles w/o numbers and also want the chapter/book numbers visible to the viewer.
t:			# This is translation information and has the SAME date values `d`, optionally `b`, `c`, `range`, etc as other date categories, but with more:
  d: 1900		# This means "translated in 1900"
  l: "Greek"		# For the original language"
  by: "Billy Johnson"	# The translator name
poem: true		# This is for versified poetry pages that would benefit from more narrow margins.
wip: true		# If this document is not entirely finished. It will show with a warning.
source: "https://example.org/document"	# Where the document is procured from.

```

# Good sites to pull content from

- wikisource
- https://attalus.org
- https://www.attalus.org/armenian/
- https://maryjones.us
- https://celt.ucc.ie/
- https://www.voskrese.info/spl/paleoindex.html
- https://archive.sacred-texts.com/
- Perseus:
	- The Perseus project is open source and has mostly Greek/Latin classics in JSON, with translations, I want to eventually write a json parser that can mass import documents from this.

# Roadmap/Todo for Project

- Standardize markdown formatting for plays and poetry.
- Output documents to downloadable plaintext.
- Output documents to individually downloadable epub (but also entire site content in a epub zip).
- Output documents to .tex (XeLaTeX).
- More tagging.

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
- `wks` downloads a file from Wikisource, converting it to markdown.
- `chmeta` changes metadata. See below.

### Using these

Suppose we are porting a book from Wikisource. We can use the `wks` and `mkbooks` scripts to do repetitive things.

```
mkdir newbook
cd newbook
# Edit the file.
vim _index
# Suppose we have 25 books
mkbooks 25
# The above creates the 25 md files
# Now we can download the Wikisource content with `wks`
for x in {1..25}
wks "https://en.wikisource.org/wiki/SomeAuthor/Work/Book_$x" >> $x.md
# Or if Wikisource uses Roman numerals in the URL:
for x in {1..25}
wks "https://en.wikisource.org/wiki/SomeAuthor/Work/Book_$(romnum x)" >> $x.md
```

### Notes on `wks`

`wks` should do a lot of the convertion for you, including porting over footnotes to proper markdown.

If there are images in the text, they are added to a download queue which is read by `slowdl`.
`slowdl` will download images with a pause to prevent some rate limiting.

### Editing Metadata

Use `yq-go` for editing metadata. It uses the syntax of `jq`.
`-i` edits a file in place, like `sed -i`.
_Always_ run with `-f process` to process markdown files with yaml front matter (because we are not editting pure yaml files).


```
# This would add or change the author name.
yq-go -i -f process '.author = "Author Name"' filename.md
# Or change the authorship date to 300 B.C.
yq-go -i -f process '.params.da = -300' filename.md
# Here we add (potentially multiple) tags to the file. This does not overwrite previous tags.
yq-go -i -f process '.tags += ["science","philosophy"]' filename.md
```

All of this is automated by the `chmeta` wrapper script:

```
chmeta author "Author Name" filename.md
chmeta params.da -300 filename.md
chmeta tags science,philosophy filename.md
```

Note that `tags` for `$1` is special and will only append tags, not delete them.


# Metadata

Here is what the somewhat obscure, but very important metadata tags do. The site will generate information based on these tags:

```
title: "This a hypothetical work"
subtitle: "Here is a subtitle"		# Optional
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

```

# Good sites to pull content from

- wikisource
- https://attalus.org
- https://www.attalus.org/armenian/
- https://maryjones.us
- https://celt.ucc.ie/
- https://www.voskrese.info/spl/paleoindex.html
- https://archive.sacred-texts.com/

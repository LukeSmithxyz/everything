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

See [CONTRIBUTING.md](CONTRIBUTING.md) for the metadata format.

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

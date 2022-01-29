<img src="https://imgur.com/WgXdz9r.png" width="60%" />

Welcome to the notion-to-md wiki!

## What is notion-to-md?

It's a simple javascript module that lets you convert notion pages/blocks/block to markdown programmatically.

## How to install?

`npm i notion-to-md@latest` 

and you are good to go

## Before using

- This package depends on [@notionhq/client](https://www.npmjs.com/package/@notionhq/client) and needs to be installed separately.

## TODOs

- [x] heading
- [x] images
- [x] quotes
- [x] links
- [x] bullets
- [x] todo
- [x] inline code
- [x] code block
- [x] strikethrough, underline, bold, italic
- [x] nested blocks
- [x] callouts
- [x] embeds, bookmarks, videos, files (converted to links)
- [x] Simple tables
- [x] divider
- [x] equation block (converted to code blocks)
- [x] convert returned markdown object to string (toMarkdownString())
- [x] typescript support
- [ ] pages inside pages/child page
- [ ] add tests
## `toMarkdownString(mdBlock[])`

- takes output of `pageToMarkdown` or `blocksToMarkdown` as argument
- converts to markdown string.


***


 ## `pageToMarkdown(id,totalPage)`

- Uses `blocksToMarkdown` internally.
- `id`(pageid) as input and converts all the blocks in the page to corresponding markdown object
- `totalPage` is the retrieve block children request number i.e `page_size Maximum = totalPage * 100`.

### `totalPage`

Notion API allows to fetch up to 100 children on a page. Total page stands for the number of pages required to get all the child blocks on a page where each page contains <= 100 blocks. 

*The default value is `null` which means all the blocks of the page will be converted to markdown*, so one can choose to not pass any value 
 as totalPage.

> How to use `totalPage` arg ?
>
> - if the number of blocks in a notion page is indefinite or the requirement is to convert the whole notion page to markdown, then no need to pass `totalPage` as argument.
>
> - if the requirement is to convert the first `100` blocks of the page to markdown then use `totalPage` as `1`.
>
> - if the notion page contains `150` blocks then `totalPage` argument should be greater than or equal to `2` leading to `pageSize = 2 * 100` and rendering all `150` blocks.

Example: 

```js
// converting whole page to markdown
const x = await n2m.pageToMarkdown("target_page_id");

//or
const y = await n2m.pageToMarkdown("target_page_id",null);

// converting first 100 blocks to markdown.
const z = await n2m.pageToMarkdown("target_page_id",1);
```

## `blocksToMarkdown(blocks,totalPage)`

- `blocks`: array of notion blocks
- `totalPage`: the retrieve block children request number i.e `page_size Maximum = totalPage * 100`.
- deals with <u>**nested blocks**</u>
- uses `blockToMarkdown` internally.

## `blockToMarkdown(block)`

- Takes single notion block and converts to markdown string
- does not deal with nested notion blocks
- Refer docs to know more about [notion blocks](https://developers.notion.com/reference/block)
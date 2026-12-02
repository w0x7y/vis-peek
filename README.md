# vis-peek

peek at a definition in [vis](https://github.com/martanne/vis). `K` on a name shows where it's defined without leaving your place. it opens a preview split on stock vis and a popup under the cursor on patched vis.

![K on a function call showing its source, and on a variable showing the line that creates it](screenshots/peek.png)

on stock vis (syntax-highlighted preview split, no patch needed):

![vis-peek on stock vis: side-by-side preview split with syntax highlighting](screenshots/stock.png)

- a function: its whole source, from the signature to the closing `}` or `end`
- a variable: the line that creates it
- includes the comment right above it and its file and line. a definition in another file (a header, a library) comes from the open buffer if there is one, else from disk
- the split uses the preview buffer's syntax highlighting for definitions and plain text for hover docs. the popup adds line numbers and highlights with [vis-ts-highlight](https://github.com/w0x7y/vis-ts-highlight) or vis's lexer, plus [vis-semantic-tokens](https://github.com/w0x7y/vis-semantic-tokens) when the file is open
- no definition, like `auto` in c++ or a name the server only describes: the server's hover docs instead, without markdown's marks and `\` escapes, their code highlighted the same way
- `K` again, `<Escape>` or moving the cursor closes it

the language server finds the definition (`textDocument/definition`, through [vis-lspc](https://git.sr.ht/~mcepl/vis-lspc)). when it gives the definition's full range, that's what shows; otherwise the popup takes the lines indented under the definition and the `}`, `end` or `)` that closes them, so it works for brace and indent languages alike. a server that points at a doc annotation above the code (lua-language-server does) still gets the code below it

### install

needs vis built with lua 5.3 or later and vis-lspc with a language server for the file. the popup uses `win:text_pos` from [vis-gitsigns' patch](https://github.com/w0x7y/vis-gitsigns/blob/main/patches/text_pos.patch). on arch, [vis-plugins-w0x7y's `pkgbuild/`](https://github.com/w0x7y/vis-plugins-w0x7y/tree/main/pkgbuild) builds it, and on gentoo its [`gentoo/` overlay](https://github.com/w0x7y/vis-plugins-w0x7y/tree/main/gentoo).

```sh
git clone https://github.com/w0x7y/vis-peek ~/.config/vis/plugins/vis-peek
```

then in `visrc.lua`, after vis-lspc and anything that unmaps its `K`:

```lua
require("plugins/vis-peek")
```

### config

```lua
local peek = require("plugins/vis-peek")
peek.max_lines = 30    -- source lines shown; a longer definition says how many more
peek.max_width = 100
peek.docs = 8          -- comment lines above the definition shown, 0 for none
peek.styles.popup = "back:#2b3038" -- also title, number, current, text
```

`K` is mapped in normal mode; to use another key, map `peek.peek`:

```lua
vis:unmap(vis.modes.NORMAL, "K")
vis:map(vis.modes.NORMAL, "gp", peek.peek, "Peek at the definition")
```

### layout

```text
init.lua    the popup: the request, the source and drawing
extent.lua  how far a definition reaches, its comment, hover markdown and tabs, no vis needed
```

### limits

without a full range from the server, the extent goes by indentation, so a definition written all on one line with its body after it shows as that one line. wide characters count as one cell

_license: [mit](./LICENSE)_

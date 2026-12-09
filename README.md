# cmp-doxygen
>[!CAUTION]
>This is WIP it is not working yet

>[!IMPORTANT]
>This is an updated version of [paopaol/cmp-doxygen](https://github.com/paopaol/cmp-doxygen) in order to work with the main branch of [nvim-treesitter/nvim-treesitter-textobjects](https://github.com/nvim-treesitter/nvim-treesitter-textobjects).

cmp-doxygen is an [nvim-cmp](https://github.com/hrsh7th/nvim-cmp) source for
doxygen keywords. It triggers after typing `@`.

## Installation

```lua
  use {
    "B6HD4/cmp-doxygen",
    requires = {
      "nvim-treesitter/nvim-treesitter",
      "nvim-treesitter/nvim-treesitter-textobjects"
    }
  }
```

## Setup

```lua
require "cmp".setup { sources = { { name = "doxygen" } } }
```

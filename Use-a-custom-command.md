## How to use

The `%s` will be replaced by the appropriate shell command.

```
" Use a vim command
let g:gv_custom_cmd = 'VimCommand %s'
let g:gv_custom_cmd = ['VimCommand %s', 0]

" Use a shell command
let g:gv_custom_cmd = '!ShellCommand %s &'
let g:gv_custom_cmd = ['!ShellCommand %s &', 0]

" Use a command where double quotes are escaped
let g:gv_custom_cmd = ['VimCommand %s', 1]
let g:gv_custom_cmd = ['call vimFun("%s")', 1]
let g:gv_custom_cmd = ['!ShellCommand "%s"', 1]
```

## Examples

The following examples show how to use vim plugins or external applications.
Feel free to add yours.

### [Vimux](https://github.com/benmills/vimux) plugin
```
let g:gv_custom_cmd = ['VimuxRunCommand "clear && %s"', 1]
```

### [Dispatch](https://github.com/tpope/vim-dispatch) plugin
```
let g:gv_custom_cmd = 'Start! %s'
```

### Xterm
```
let g:gv_custom_cmd = ['!xterm -e "%s" &', 1]
```

### [Neoterm](https://github.com/kassio/neoterm) Neovim's plugin
```
let g:gv_custom_cmd = 'T clear && %s':
```
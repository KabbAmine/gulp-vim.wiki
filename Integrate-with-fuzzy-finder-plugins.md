## How to get gulp task names

The function `gulpVim#GetTasks()` returns a string containing task names separated by `\n` if they exist, otherwise returns 0.

Most fuzzy finder plugins accept a list as a source, so `split(gulpVim#GetTasks())` is the right way to get it (Or `split(gulpVim#GetTasks(), "\n")` to be more specific).

## Examples

### [FZF](https://github.com/junegunn/fzf)

A simple `FzfGulp` command:

```
command! FzfGulp call fzf#run({
			\ 'source': split(gulpVim#GetTasks()),
			\ 'sink': 'GulpExt'
			\ })
```
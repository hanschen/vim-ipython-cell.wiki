# Tips and snippets shared by users

This is a collection of tips and configuration snippets shared by users.
Note that anyone can edit this page,
so make sure you understand what the commands do before you add them to your `.vimrc`.


## Automatically reload modules in IPython

To automatically reload e.g. imported modules before executing scripts, add the following lines to `~/.ipython/profile_default/startup/00_autoreload.ipy` (create the directory/file if it does not exist):

```
%load_ext autoreload
%autoreload 2
```

See IPython documentation on [autoreload](https://ipython.readthedocs.io/en/stable/config/extensions/autoreload.html) for more information.


## Open IPython in the current working directory

These settings will make Vim set its global current directory to match the location of the current buffer,
and map `<Leader>st` (`<Leader>` is `\` by default) to launch IPython in the current working directory.

```vim
" Change automatically current directory to open file directory
autocmd BufEnter * silent! lcd %:p:h

" map to start ipython in current file directory
nnoremap <Leader>st :execute 'SlimeSend1 cd 'fnameescape(expand('%:p:h')):execute 'SlimeSend1 clear':SlimeSend1 ipython3
```
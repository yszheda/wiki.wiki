# References
* [Vim Reference](https://www.gitbook.com/book/learnbyexample/vim-reference/details)
* [Vim resources](https://github.com/learnbyexample/scripting_course/blob/master/Vim_curated_resources.md)
* [所需即所获：像 IDE 一样使用 vim](https://github.com/yangyangwithgnu/use_vim_as_ide)
* [Learn Vim the Smart Way](https://learnvim.irian.to/)
* [Learn Vimscript the Hard Way](https://learnvimscriptthehardway.stevelosh.com/)
* https://jovica.org/

# Set off auto indentation
* http://vim.wikia.com/wiki/Indenting_source_code#Methods_for_automatic_indentation
* http://stackoverflow.com/questions/7053550/disable-all-auto-indentation-in-vim
* http://stackoverflow.com/questions/2514445/turning-off-auto-indent-when-pasting-text-into-vim

# Reload
* https://superuser.com/questions/286985/reload-vimrc-in-vim-without-restart
* [Vim macro very slow](https://stackoverflow.com/questions/8380749/vim-macro-very-slow)

# cursor
* [Vim: Move cursor to its last position](https://stackoverflow.com/questions/5052079/vim-move-cursor-to-its-last-position)


* [Moving to the end of the last word on a line](https://vi.stackexchange.com/questions/21635/moving-to-the-end-of-the-last-word-on-a-line)

```
g_          To the last non-blank character of the line and
            [count - 1] lines downward |inclusive|.
```

* http://vim.wikia.com/wiki/Jumping_to_previously_visited_locations

# copy a block
* [vi/vim editor, copy a block (not usual action)](https://stackoverflow.com/questions/13447066/vi-vim-editor-copy-a-block-not-usual-action)

# lazyredraw
* [Improve macro replay speed?](https://vi.stackexchange.com/questions/4300/improve-macro-replay-speed)

# remove tailing blank/empty chars
* [What's the simplest way to strip trailing whitespace from all lines in a file?](https://vi.stackexchange.com/questions/454/whats-the-simplest-way-to-strip-trailing-whitespace-from-all-lines-in-a-file)

```
:%s/\s\+$//e
```

# highlight space errors

* [Highlight unwanted spaces](https://vim.fandom.com/wiki/Highlight_unwanted_spaces)

* http://www.pixelbeat.org/settings/.vimrc

# repeat last substitution
* [How can I repeat last substitution and with the same flags](https://vi.stackexchange.com/questions/18106/how-can-i-repeat-last-substitution-and-with-the-same-flags)
* [How to repeat a command with substitution in Vim?](https://stackoverflow.com/questions/382155/how-to-repeat-a-command-with-substitution-in-vim)

```
:&&
```

# YouCompleteMe (YCM)
## YCM: python crash
* https://github.com/Homebrew/legacy-homebrew/issues/13654
* https://github.com/Valloric/YouCompleteMe/issues/18
* http://stackoverflow.com/questions/11148403/homebrew-macvim-with-python2-7-3-support-not-working/
* http://bbs.pku.edu.cn/fox/bbs/bbstcon.php?board=Apple&threadid=15511527

## undefined symbol: PyUnicode_FromFormat
* https://github.com/vim/vim/issues/2840

## .ycm_extra_conf.py
* [Vim + YouCompleteMe + C: a minimal .ycm_extra_conf.py?](https://stackoverflow.com/questions/25593632/vim-youcompleteme-c-a-minimal-ycm-extra-conf-py)
* [A better YouCompleteMe Config](https://jonasdevlieghere.com/a-better-youcompleteme-config/)


# Format json
* [Format JSON in vim](https://coderwall.com/p/faceag/format-json-in-vim)
```
:%!python -m json.tool
```
* [How to auto format JSON on save in Vim](https://stackoverflow.com/questions/26214156/how-to-auto-format-json-on-save-in-vim)


# HTML
* http://stackoverflow.com/questions/6264012/vim-delete-html-tag-but-not-content
* http://superuser.com/questions/182355/how-can-i-select-an-html-tags-content-in-vim

# binary file
* [How can I use Vim as a hex editor?](https://vi.stackexchange.com/questions/2232/how-can-i-use-vim-as-a-hex-editor)
* [VimTip: Hex dump](http://vim.wikia.com/wiki/Hex_dump)
* [How to edit binary files with Vim?](https://vi.stackexchange.com/questions/343/how-to-edit-binary-files-with-vim)
* [Display file in binary format](https://stackoverflow.com/questions/8953369/display-file-in-binary-format)

```
:%!xxd
```

# show color console
* [How to make Vim display colors as indicated by color codes?](https://unix.stackexchange.com/questions/7695/how-to-make-vim-display-colors-as-indicated-by-color-codes)

`:terminal` in vim8

* [Can Vim interpret terminal color escape codes?](https://vi.stackexchange.com/questions/485/can-vim-interpret-terminal-color-escape-codes)

# reload config
```
" open .vimrc in vim
:so %
```

* [How do you reload your .vimrc file without restarting vim?](https://superuser.com/questions/132029/how-do-you-reload-your-vimrc-file-without-restarting-vim)

# search visual selection
```
xnoremap * :<C-u>call <SID>VSetSearch()<CR>/<C-R>=@/<CR><CR>
xnoremap # :<C-u>call <SID>VSetSearch()<CR>?<C-R>=@/<CR><CR>
function! s:VSetSearch()
let temp = @s
norm! gv"sy
let @/ = '\V' . substitute(escape(@s, '/\'), '\n', '\\n', 'g')
let @s = temp
endfunction
```

* [Visual selection basics](http://vim.wikia.com/wiki/Search_and_replace_in_a_visual_selection)
* [Search for visually selected text](http://vim.wikia.com/wiki/Search_for_visually_selected_text)
* [Search from Visual Select in VIM?](https://stackoverflow.com/questions/16783017/search-from-visual-select-in-vim)
* [Vim - Find pattern on currently line ONLY](https://stackoverflow.com/questions/16572611/vim-find-pattern-on-currently-line-only)

`<Shift> + <V>` then `/\%Vsearch`

# search without escaping
* [Search without need to escape slash](https://vim.fandom.com/wiki/Search_without_need_to_escape_slash)
* [Searching for expressions which include slashes](https://vim.fandom.com/wiki/Searching_for_expressions_which_include_slashes)

# newline eof
* [Why is Vim adding a newline? Is this a convention?](https://superuser.com/questions/745111/why-is-vim-adding-a-newline-is-this-a-convention)
* [VIM Disable Automatic Newline At End Of File](https://stackoverflow.com/questions/1050640/vim-disable-automatic-newline-at-end-of-file)
```
:set binary
:set noeof
```
* [Vim show newline at the end of file](https://stackoverflow.com/questions/15639511/vim-show-newline-at-the-end-of-file)

# multiple windows
# `windo`
* [Automatically applying change commands in multiple windows in Vim](https://stackoverflow.com/questions/20527562/automatically-applying-change-commands-in-multiple-windows-in-vim)

# Trouble shooting
## not highlight in visual mode (tmux)
`~/.tmux.conf`:
```
set -g default-terminal "xterm"
```

* [vim + tmux visual mode not highlighting](https://stackoverflow.com/questions/21553289/vim-tmux-visual-mode-not-highlighting)
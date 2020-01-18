You can have multiple menu namespaces at the same time, manipulate them with:

```VimL
" change current namespace to abc
call quickui#menu#switch('abc')

" reset current namespace (abc)
call quickui#menu#reset()

" populate the menu in current namespace (abc)
call quickui#menu#install(...)

" change current namespace to abc
call quickui#menu#switch('def')

" reset current namespace (def)
call quickui#menu#reset()

" populate the menu in current namespace (def)
call quickui#menu#install(...)

" switch to the default namespace
call quickui#menu#switch('system')

" F7 to open the menu in namespace abc
noremap <F7> :call quickui#menu#open('abc')<cr>

" F8 to open the menu in namespace def
noremap <F8> :call quickui#menu#open('def')<cr>
```

The default menus is located in the `system` namespace.

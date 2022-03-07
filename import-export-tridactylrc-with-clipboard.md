Except `:source` tridactylrc from URL, one can export current rc to clipboard with built-in function and import it from [data url]. With built-in clipboard function, we can define a command to source from clipboard.

[data url]: https://developer.mozilla.org/docs/Web/HTTP/Basics_of_HTTP/Data_URIs

The main problem is that one can not paste multiple line commands in ex-mode.

## Export current config as tridactylrc to clipboard:

```
:mktridactylrc --clipboard
```

## Import (source) tridactylrc from clipboard
```
:command source_from_clipboard js (async () => { const tridactylrc = await getclip(); const url = 'data:text/plain,' + encodeURIComponent(tridactylrc); await source('--url', url) })()
:source_from_clipboard
```
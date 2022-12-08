To trigger [webscrapbook] capturing page from tridactyl:

```
command webscrapbook_capture_current_page js activeTabId().then(id => browser.runtime.sendMessage("webscrapbook@danny0838.addons.mozilla.org", {cmd:"invokeCapture",args:[{tabId:id}]}))
# bind gs webscrapbook_capture_current_page
```

* [Webscrapbook API](https://github.com/danny0838/webscrapbook/wiki/External-Message-API)
* [Source code](https://github.com/danny0838/webscrapbook/blob/b3b8d2296c625c390d4d674c0fa454f42b316d66/src/core/background.js#L965-L989)

[webscrapbook]: https://github.com/danny0838/webscrapbook
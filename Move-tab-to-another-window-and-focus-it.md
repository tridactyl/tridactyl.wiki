`:tabpush` can move tab to another window, but you will focus to another tab in origin window.
This script will call pushtab and focus the moved tab in another window in little delay:

```
# command tabpush_and_focus jsb void async function(){const tabId=await activeTabId();fillcmdline("tabpush");while(true){if(tabId==await activeTabId())await sleep(50);else break}browser.tabs.update(tabId,{active:true});const tabNow=await browser.tabs.get(tabId);browser.windows.update(tabNow.windowId,{focused:true})}();
```

This will execute tabpush and open a completion dialog.

Origin code:

```js
void async function () {
    const tabId = await activeTabId()
    fillcmdline("tabpush")
    while (true) {
        if (tabId == await activeTabId()) await sleep(50)
        else break
    }
    browser.tabs.update(tabId, {active:true})
    const tabNow = await browser.tabs.get(tabId)
    browser.windows.update(tabNow.windowId, {focused:true})
}()
```
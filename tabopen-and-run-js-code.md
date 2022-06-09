This command will open a url in the new tab, and execute js inside,
so one can *open a website and do some action* with a key or a command.
Any improvement is welcome.

## Usage
First argument is the url, second argument is the javascript in urlencoding.
Following arguments will be passed as `arguments`.

```
# tabopen_and_js url urlencode_javascript
tabopen_and_js https://github.com/ alert('hello%20world!')
tabopen_and_js https://github.com/ alert(arguments[0]+arguments[1]) hello wrold
```

The `await` and `tri.*` API do work, and the whole code is wrapped in a async function.
The arguments are always strings.

### Complex case
Open a online QRCode generator and generate the QRCode with the clipboard content.

```
tabopen_and_js https://www.nayuki.io/page/qr-code-generator-library const%20e=document.getElementById("text-input");e.value=await%20tri.excmds.getclip('clipboard'),e.dispatchEvent(new%20Event("input")),window.scrollTo(0,e.getBoundingClientRect().top) 
```

## Installation
Tridactyl command:

```
command tabopen_and_js js -d@ void function(){async function executeInUrl(url,script,...args){const tab=await tri.excmds.tabopen(url);tri.browserBg.tabs.update(tab.id,{active:true});const code=`void async function () { ${script} }(...${JSON.stringify(args)})`;await tri.browserBg.tabs.executeScript(tab.id,{code:code})}executeInUrl(JS_ARGS[1],decodeURIComponent(JS_ARGS[2]),...JS_ARGS.slice(3))}(); @
```

Pretty JavaScript:

```js
void function () {
	async function executeInUrl(url, script, ...args) {
		const tab = await tri.excmds.tabopen(url)
		tri.browserBg.tabs.update(tab.id, {active: true})
		const code = `void async function () { ${script} }(...${JSON.stringify(args)})`
		await tri.browserBg.tabs.executeScript(tab.id, {code})
	}
	executeInUrl(JS_ARGS[1], decodeURIComponent(JS_ARGS[2]), ...JS_ARGS.slice(3))
}()
```

## Limitation
The context will get lost if the page unload (E.g: submit a form).
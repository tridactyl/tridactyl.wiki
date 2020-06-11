Adding a feature by writing a custom command

Close all tabs based on a keyword in its URL.

`
:command tabcloseallbykeyword jsb -p browser.tabs.query({}).then(tabs => tabs.forEach( t => { if(t.url.includes(JS_ARG)) browser.tabs.remove(t.id) }))
`

Starting development, make sure you're running a recent version of your browser and tridactyl. ( `:version` )

Talk about what you're about to do, get help: https://gitter.im/tridactyl/Lobby 

Writing the example command given above, looking up the help page about :js and :jsb came in handy:  `:help jsb `

To get access to the full console you need to 
`:tabopen about:debugging`, click this Firefox, inspect Tridactyl, click console: a new development tab will open.
That way you can access objects you have logged etc

Try
`:jsb console.log('i logged this from tridactyl')`
this should pop up in the new firefox development console

Play around, developing your custom function

`:jsb -p browser.tabs.query({}).then(tabs => tabs.forEach( t => { if(t.url.includes(JS_ARG)) browser.tabs.remove(t.id) }))`

Create a command for it

`
:command tabcloseallbykeyword jsb -p browser.tabs.query({}).then(tabs => tabs.forEach( t => { if(t.url.includes(JS_ARG)) browser.tabs.remove(t.id) }))`

Test it:

`:tabopen https://www.lipsum.com/`

`:tabopen https://loremipsum.io/`

`:tabcloseallbykeyword ipsum`


Finally, using your text-editor, write the custom command to your `.tridactylrc` file without the `:` (i didn't have one, so I created the file in my user-directory)

`command tabcloseallbykeyword jsb -p browser.tabs.query({}).then(tabs => tabs.forEach( t => { if(t.url.includes(JS_ARG)) browser.tabs.remove(t.id) }))`

Reload the RC-file `:source` and retest your custom command.


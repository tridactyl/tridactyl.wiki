# Slack web app

Various Slack web app settings/bindings etc..

## Shortcuts

Neither Slack web app nor the desktop app lets you define your own custom keybindings but using the web app in combination with Tridactyl we can create our own shortcuts.

Following shortcuts may override some defaults but they are only bound on `*.slack.com`.

### Jumping to most used sidebar links

Pressing `f` does not really work for sidebar links and even worse, a typical Slack window contains quite a lot of links. The following binding only hints sidebar links.

```vimrc
" ;c highlights all sidebar items
bindurl .*.slack.com --mode=normal ;c hint -c div[data-sidebar-link-id]:not([data-sidebar-link-id=""]),div[data-section-channel-index]:not([data-section-channel-index=""])
```

Following bindings are direct shortcuts that takes you a specific Slack window.

```vimrc
" ;u jumps to "All unreads" directly
bindurl .*.slack.com --mode=normal ;u hint -c div[data-sidebar-link-id="Punreads"]
" ;t jumps to "Threads" directly
bindurl .*.slack.com --mode=normal ;t hint -c div[data-sidebar-link-id="Vall_threads"]
" ;d jumps to "All DMs" directly
bindurl .*.slack.com --mode=normal ;d hint -c div[data-sidebar-link-id="Pdms"]
;; ;a jumps to "Mentions & Reactions" directly
bindurl .*.slack.com --mode=normal ;a hint -c div[data-sidebar-link-id="Pactivity"]
```

### Message actions

Hints all messages shown on the screen and let's you select an action (like editing, deleting etc.) that you can apply on a message:

```vimrc
bindurl .*.slack.com ;m composite hint -Jc div[class=c-message_kit__gutter]; hint -Jc button[data-qa=more_message_actions]; hint -Jc button[data-focus-key=message_actions],[role=menuitem]
```

The previous one shows something like the following, after you select a message (notice how it only hints the actions and nothing else on the page):

[[https://user-images.githubusercontent.com/8031017/168489115-06aa2eb0-f73c-429f-9b40-9bfbdf367d73.png|width=400px]]

Hints all messages shown on the screen and let's you edit the selected one directly:

```vimrc
bindurl .*.slack.com ;e composite hint -Jc div[class=c-message_kit__gutter]; hint -Jc button[data-qa=more_message_actions]; hint -Jc button[data-qa=edit_message]
```

Hints all messages shown on the screen and let's you copy the link for selected one directly:

```vimrc
bindurl .*.slack.com ;c composite hint -Jc div[class=c-message_kit__gutter]; hint -Jc button[data-qa=more_message_actions]; hint -Jc button[data-qa=copy_link]
```

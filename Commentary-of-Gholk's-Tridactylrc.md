I would share commentaris about my tridactylrc here,
which may be helpfull. I really think some of they are interesting.
Anyone's commentary or improvement are welcome too.

The masked rc is publicly hosted on a self-host gitlab server:
https://git.ccns.io/gholk/dot-public/-/blob/master/tridactylrc .
The personal information is removed (some bindurl and seturl commands),
and so do the commit log.
Contact me if you really want to read them.

## usage
The commentaries are link to the line number of the commit hash,
since track the line numbers with evolution is hard.

Moreover, the commands (or configs) often require some other commands to work.
Mostly I will not mention the required commands;
you have to find them yourself or just source the whole rc.

### uglify js
All javascript are uglify to one line (but not compressed),
to read or modify them, just prettify it.
(with `uglifyjs -b`, firefox's devtool or something else)
I just work in this way.

## version control about tridactylrc
Tridactyl sometimes mess up the persistent config store in browser,
and it will be hard to maintain a clean rc file without the native messenger and the `source` command.

The [mktridactylrc fix] (alias mktp) command will output a sorted and tidy tridactylrc;
copy it with `composite mktridactylrc_fix | yank` .
It will skip the default binding and sort the rc,
so the line number of rc will be stable and we can track it with git.

[mktridactylrc fix]: https://git.ccns.io/gholk/dot-public/-/blob/ed63271/tridactylrc#L381

The [source clipboard] command can source tridactylrc from clipboard.
note it will not sanitise. To sanitise and source, use the [source clipboard sanitise] command.

[source clipboard]: https://git.ccns.io/gholk/dot-public/-/blob/ed63271/tridactylrc#L402
[source clipboard sanitise]: https://git.ccns.io/gholk/dot-public/-/blob/ed63271/tridactylrc#L403

### bootstrap
To bootstrap my rc, first copy the [source string], then `source_clipboard`,
and you can copy the whole file and `source_clipboard`.

we will be able to use `source --clipboard` directly soon.

[source string]: https://git.ccns.io/gholk/dot-public/-/blob/ed63271/tridactylrc#L407

## UI to drop file
use the [drop with] command to open cmdline and accept droping file on it one time.
you have to set the `onDrop` callback on the `drop with` command.
Eg:

```
drop_with onDrop = dropEvent => fillcmdline('# the file you drop is ' + dropEvent.dataTransfer.files[0].name)
```

will open the ex cmdline, wait you drop the file on it, and show the filename you drop.

[drop with]: https://git.ccns.io/gholk/dot-public/-/blob/ed63271/tridactylrc#L335

To read the file content, you need the `FileReader` or `ArrayBuffer` api;
see the [source drop] command.

## source tridactylrc from droped file
the [source drop] command will wait you drop the rc file on cmdline
and prepare a command to source it (you need to press enter after drop the file).

the rc will be prepand a `sanitise tridactyllocal` command so the config will be clean.
to source without sanitise, remove the `'santise tridactyllocal\n' +` in the cmdline.

[source drop]: https://git.ccns.io/gholk/dot-public/-/blob/ed63271/tridactylrc#L406

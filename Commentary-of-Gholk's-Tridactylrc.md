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

## UI to drop file
use the [drop with] command to open cmdline and accept droping file on it one time.
you have to set the `onDrop` callback on the `drop with` command.
Eg:

```
drop_with onDrop = dropEvent => fillcmdline('# the file you drop is ' + dropEvent.dataTransfer.files[0].name)
```

will open the ex cmdline, wait you drop the file on it, and show the filename you drop.

[drop with]: https://git.ccns.io/gholk/dot-public/-/blob/ed63271/tridactylrc#L335

## source tridactylrc from droped file
the [source drop] command will wait you drop the rc file on cmdline
and prepare a command to source it (you need to press enter after drop the file).

the rc will be prepand a `sanitise tridactyllocal` command so the config will be clean.
to source without sanitise, remove the `'santise tridactyllocal\n' +` in the cmdline.

[source drop]: https://git.ccns.io/gholk/dot-public/-/blob/ed63271/tridactylrc#L406


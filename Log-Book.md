[@gmt4](https://github.com/gmt4/mpvc) mpvc Log Book

### On playing URLs, Wed 30 Mar 2022 &check;

What got me started on using `mpvc` is being able to play urls. This is the cause to start writing what you are reading now (this repo at https://github.com/gmt4/mpvc/)

### On securing mpv socket location, Mon 14 Nov 2022 &check;

One thing that bothers me when using `mpvc`, is that most programs performing ipc on `mpv` socket, just leave the socket at `/tmp/mpvsocket`. A better default location for the mpv socket is `$HOME/.config/mpvc/mpvsocket`

### On load/save functionality, Fri 18 Nov 2022 &check;

A thing that I'd like to be able to do is to perform `mpvc load/save` of the playlist, and, be able of manipulating the playlist using standard Unix commands eg. `grep`. The easiest way that comes to mind, is something a la: `mpvc save | grep -v artist | mpvc load`. This enables to filter out an artist, and drop all the songs by this artist.

### On persistent mpv startup, Sun 20 Nov 2022 &check;

One particular feature where improvement could be done `mpvc -a audio.opus` is finishes playing `audio.opus`, `mpv ` terminates, and, the current playlist is lost. This happens as `mpv` is started with `--idle=once`. A workaround for this is to start, `mpv` separately. For my use of mpvc I think `mpvc` should start `mpv` separately and keep it running once playing finishes

### On a minimal mpvc TUI, Sun 20 Nov 2022 &check;

One thing I keep doing a lot, is typing `mpvc status` and `mpvc -i`, to check the mpv playlist and status. To this end I've quickly hacked a minimal TUI [mpvc-tui](https://github.com/gmt4/mpvc/blob/master/mpvc-tui), that continuously shows the mpvc playlist & status. In addition, while in `mpvc-tui` you can control+c, to get a mpvc prompt to run quick `mpvc` commands, like: `prev, next, pause, toggle, seek, volume, etc`.


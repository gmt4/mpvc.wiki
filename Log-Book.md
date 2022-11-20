The mpvc Log Book

## On persistent mpv startup, Sun 20 Nov 2022

One particular feature that where improvement could be done `mpvc -a audio.opus` is finishes playing `audio.opus`, `mpv ` terminates, and, the current playlist is lost. This happens as `mpv` is started with `--idle=once`. A workaround for this is to start, `mpv` separately. For my use of mpvc I think `mpvc` should start `mpv` separately and keep it running once playing finishes


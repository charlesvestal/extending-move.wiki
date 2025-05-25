After wiping a move, you might reupload your UserLibrary folder, but the system needs to get a little bit of a push to add these back to pads. Here's a script that does that:

```
#!/bin/bash

SONG_COLOR=1
SONG_INDEX=1

for uuid_dir in */ ; do
    if [ -d "$uuid_dir" ]; then
        LAST_MODIFIED=$(date -u +"%Y-%m-%dT%H:%M:%SZ" -r "$uuid_dir")
        setfattr -n user.song-index -v "$SONG_INDEX" "$uuid_dir"
        setfattr -n user.song-color -v "$SONG_COLOR" "$uuid_dir"
        setfattr -n user.last-modified-time -v "$LAST_MODIFIED" "$uuid_dir"
        setfattr -n user.was-externally-modified -v "false" "$uuid_dir"
        setfattr -n user.local-cloud-state -v "notSynced" "$uuid_dir"
        echo "Set attributes for $uuid_dir (index $SONG_INDEX, color $SONG_COLOR)"
        SONG_INDEX=$((SONG_INDEX + 1))
        SONG_COLOR=$((SONG_COLOR + 1))
    fi
done

dbus-send --system --type=method_call --dest=com.ableton.move --print-reply /com/ableton/move/browser com.ableton.move.Browser.refreshCache
```
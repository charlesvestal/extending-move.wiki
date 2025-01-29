If you make a change such as uploading samples or presets and you would like to refresh your library without restarting, run the following command, as root:

```python
dbus-send --system --type=method_call --dest=com.ableton.move --print-reply /com/ableton/move/browser com.ableton.move.Browser.refreshCache
```
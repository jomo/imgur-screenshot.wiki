If might get a notification like

> **Something went wrong :(<br>**
> Information logged to /foo/bar/logfile.log

Common causes are:

* (scrot) You pressed <kbd>any</kbd> key during selection
* (scrot) `sleep 0.1` in the script didn't help. Edit the code and try increasing the value
  * **Note**: A short sleep is required, otherwise scrot handles the hotkey you're using for imgur-screenshot as <kbd>any</kbd> key to cancel the selection
* (screencapture) you didn't make a selection or pressed Esc.
  * **Note**: This is a bug which I have reported to Apple. It's fixed in OS X Yosemite
* You don't have permission to write the file
* One of the dependencies is not installed
* You don't have your display plugged in (wrong terminal?) >_<

If the above didn't help solving the issue, run the tool from the terminal and check the output.

It's also possible that you have trouble with your internet connection or that imgur has server issues.

If that still doesn't help, [open an issue](https://github.com/jomo/imgur-screenshot/issues/new)
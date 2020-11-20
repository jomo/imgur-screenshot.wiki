Make sure you're using the latest version!
```shell
imgur-screenshot.sh -u
```

Make sure you have all dependencies installed! (See [README](https://github.com/jomo/imgur-screenshot#dependencies))

Other common causes of issues might be:

* (scrot) You pressed <kbd>any</kbd> key during selection
* (screencapture) you didn't make a selection or pressed Esc.
  * **Note**: This is a bug which I have reported to Apple. It's fixed in OS X Yosemite
* You don't have permission to write the file
* You don't have your display plugged in (wrong terminal?) >_<
* Your internet is not working
* Imgur's API is down (yes, this does happen)

----

0. If the above didn't help solving the issue, run the script from the terminal and check the output.
0. If that still doesn't help, [open an issue](https://github.com/jomo/imgur-screenshot/blob/master/CONTRIBUTING.md#issues)
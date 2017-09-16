Hangups comes with default keybindings for some actions:

**Next tab:** Ctrl + d

**Previous tab:** Ctrl + u

**Close tab:** Ctrl + w

**Quitting:** Ctrl + e

These however, can be changed by launching the program with an argument for switching them:
```
 --key-next-tab KEY_NEXT_TAB
 --key-prev-tab KEY_PREV_TAB
 --key-close-tab KEY_CLOSE_TAB
 --key-quit KEY_QUIT
```

You can also specify key bindings in a config file. The default location for the hangups config file is provided via the `hangups -h` command. Here is a sample config file:

```
[General]
col-scheme: default
date-format: < %m-%d >
time-format: (%I:%M:%S %p)

[Keybindings]
key-prev-tab: shift tab
key-next-tab: tab
key-close-tab: ctrl w
key-quit: ctrl e
key-menu: ctrl n
key-up: k
key-down: j

[Notifications]
```

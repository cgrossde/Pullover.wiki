Thanks to [@chrishar](https://github.com/chrishar) for figuring this out (see [issue #24](https://github.com/cgrossde/Pullover/issues/24)).

**First steps:**

```Bash
# Logfiles
mkdir /var/local/Pullover
chown YOURUSER:YOURGROUP /var/local/Pullover
``` 

**Libnotify**

**UPDATE:** Starting from [v0.3.2](https://github.com/cgrossde/Pullover/releases/tag/v0.3.2) a x64 release is [available](https://github.com/cgrossde/Pullover/releases). The following instruction may not apply anymore.

You need `libnotify` for Pullover to work on Linux. Even if you use a **64 bit** linux distro, make sure to install the **32 bit version of lib notify!!!** (Pullover is distributed as 32 bit version).
Installing the ia32-libs as well as creating symlinks inside of /usr/lib/ does not seem to work (according to [issue #24](https://github.com/cgrossde/Pullover/issues/24) on Linux Mint, feel free to try it out yourself). Better download the 32 bit version of libnotify.so.4 or libnotify.so.4.0.0 and add it to the library path. The libnotify.so.4.0.0 must be renamed to libnotify.so.4

To start Pullover add an additional library path:

```Bash
LD_LIBRARY_PATH="$LD_LIBRARY_PATH:/path/to/folder/containing/libnotify.so.4/" ./pullover
```

*Note:* After authentication the configuration is placed inside `~/.config/pullover/`
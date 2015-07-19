Recommended setup:
---
- [VirtualBox](https://www.virtualbox.org/) or similar.
- One of the following:

| Distro | Size | Automated? | GUI? (by default) | Support |    
| ------ | ---- | :--------: | :---------------: | :-----: |
| [Ubuntu Server](http://www.ubuntu.com/download/server) | ~580MB+ | Yes | No | Yes |
| [LAMP Stack](https://www.turnkeylinux.org/lampstack) | 204MB | Yes | No | Yes |
| [DamnSmallLinux](http://damnsmalllinux.org/) + [XAMPP](https://www.apachefriends.org/) | 50MB + 126MB | No | Yes | No |
| [LAMPPIX](http://lamppix.tinowagner.com/) | ~157-204MB | Yes | Yes | No |


VirtualBox tips:
----
- Use [VBoxHeadlessTray](http://www.toptensoftware.com/VBoxHeadlessTray/) to keep the running instance out of sight.
- Set the primary virtual network adapter to "Bridged Adapter" using the host's primary network adapter. [(Example)](//i.imgur.com/mHCgrNC.jpg)
 - This will allow remote connections across the host's network.

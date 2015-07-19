Recommended setup:
---
- [VirtualBox](https://www.virtualbox.org/) or similar.
 - [Ubuntu Server](http://www.ubuntu.com/download/server) (Large, automated LAMP install, no GUI by default)
 - [LAMP Stack](https://www.turnkeylinux.org/lampstack) (Small)
 - [DamnSmallLinux](http://damnsmalllinux.org/) + [XAMPP](https://www.apachefriends.org/) (Quick, small, GUI)
 - [LAMPPIX](http://lamppix.tinowagner.com/) (Quick, automated, small, GUI)

VirtualBox tips:
----
- Use [VBoxHeadlessTray](http://www.toptensoftware.com/VBoxHeadlessTray/) to keep the running instance out of sight.
- Set the primary virtual network adapter to "Bridged Adapter" using the host's primary network adapter. [(Example)](//i.imgur.com/mHCgrNC.jpg)
 - This will allow remote connections across the host's network.

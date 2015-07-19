Recommended setup:
---
- [VirtualBox](https://www.virtualbox.org/) or similar.
- One of the following:

| Distro | DL Size | Automated | GUI (default) | Support |    
| ------ | ------- | :--------: | :---------------: | :-----: |
| [Ubuntu Server](http://www.ubuntu.com/download/server) | 580MB | ✔ | ✘ | [✔](http://www.ubuntu.com/download/server) |
| [LAMP Stack](https://www.turnkeylinux.org/lampstack) | 204MB | ✔ | ✘ | [✔](http://www.turnkeylinux.org/docs/automatic-security-updates) |
| [LAMPPIX](http://lamppix.tinowagner.com/) | 204MB | ✔ | ✔ | ✘ |
| [DSL](http://damnsmalllinux.org/) + [XAMPP](https://www.apachefriends.org/) | 50+126MB | ✘ | ✔ | ✘ |

**Troubleshooting notes:**

 - *LAMP Stack* does not include GD (*php5-gd*) by default.

VirtualBox tips:
----
- Use [VBoxHeadlessTray](http://www.toptensoftware.com/VBoxHeadlessTray/) to keep the running instance out of sight.
- Set the primary virtual network adapter to "Bridged Adapter" using the host's primary network adapter. [(Example)](//i.imgur.com/mHCgrNC.jpg)
 - This will allow remote connections across the host's network.

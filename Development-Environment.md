Recommended setup:
----
- [VirtualBox](https://www.virtualbox.org/) or similar.
 - Portable
- One of the following:

| Distro | DL Size | Automated | GUI (default) | Support |    
| ------ | ------- | :--------: | :---------------: | :-----: |
| [Ubuntu Server](http://www.ubuntu.com/download/server) | 580MB | ✔ | ✘ | [✔](http://www.ubuntu.com/download/server) |
| [LAMP Stack](https://www.turnkeylinux.org/lampstack) | 204MB | ✔ | ✘ | [✔](http://www.turnkeylinux.org/docs/automatic-security-updates) |
| [LAMPPIX](http://lamppix.tinowagner.com/) | 204MB | ✔ | ✔ | ✘ |
| [DSL](http://damnsmalllinux.org/) + [XAMPP](https://www.apachefriends.org/) | 50+126MB | ✘ | ✔ | ✘ |

 - *LAMP Stack* does not include GD (*php5-gd*) by default.

VirtualBox Alternatives: (standalone)
----
| Software | DL Size | Automated | System |
| -------- | ------- | :-------: | :----: |
| [WAMP](http://www.wampserver.com/en/) | 42MB | ✔? | Windows |
| [XAMPP](https://www.apachefriends.org/) | 126MB | ✔ | Multi |

[List of Apache–MySQL–PHP packages.](//wikipedia.org/wiki/List_of_Apache%E2%80%93MySQL%E2%80%93PHP_packages) (Wikipedia)


VirtualBox tips:
----
- Use [VBoxHeadlessTray](http://www.toptensoftware.com/VBoxHeadlessTray/) to keep the running instance out of sight.
- Set the primary virtual network adapter to "Bridged Adapter" using the host's primary network adapter. [(Example)](//i.imgur.com/mHCgrNC.jpg)
 - This will allow remote connections across the host's network.

General:
----
- We mainly use and prioritize Apache, MySQL, and PHP (Linux optional).
 - Ensure your environment utilizes Apache-specific files (like *.htaccess*) properly while testing.
 - If developing for other web servers, keep in mind your contributions may need explaining.
- While potential users may use Saguaro on a more restricted hosting platform, assume and develop as if full system access (e.g. [WebM](https://github.com/spootTheLousy/saguaro/blob/master/_core/regist/process/video.php)) is available.
 - Contributions can eventually be tailored down/disabled to support restricted platforms.

Recommended setup:
----
- [VirtualBox](https://www.virtualbox.org/) or similar.
 - Portable
- One of the following:

| Distro | DL Size | Automated  | GUI (default)     | Support |    
| ------ | ------- | :--------: | :---------------: | :-----: |
| [Ubuntu Server](http://www.ubuntu.com/download/server) | 580MB | ✔ | ✘ | [✔](http://www.ubuntu.com/download/server) |
| [LAMP Stack *](https://www.turnkeylinux.org/lampstack) | 204MB | ✔ | ✔ | [✔](http://www.turnkeylinux.org/docs/automatic-security-updates) |
| [LAMPPIX](http://lamppix.tinowagner.com/) | 204MB | ✔ | ✔ | ✘ |
| [DSL](http://damnsmalllinux.org/) + [XAMPP](https://www.apachefriends.org/) | 50+126MB | ✘ | ✔ | ✘ |

 - *LAMP Stack* does not include GD (*php5-gd*) by default.

VirtualBox alternatives: (standalone)
----
| Software | DL Size | System |
| -------- | ------- | :----: |
| [WAMP](http://www.wampserver.com/en/) | 42MB | Windows |
| [XAMPP](https://www.apachefriends.org/) | 126MB | Multi |

- [List of Apache–MySQL–PHP packages.](//wikipedia.org/wiki/List_of_Apache%E2%80%93MySQL%E2%80%93PHP_packages) *(Wikipedia)*


VirtualBox tips:
----
- Use [VBoxHeadlessTray](http://www.toptensoftware.com/VBoxHeadlessTray/) to keep the running instance out of sight.
- Set the primary virtual network adapter to "Bridged Adapter" using the host's primary network adapter. [(Example)](//i.imgur.com/mHCgrNC.jpg)
 - This will allow remote connections across the host's network.

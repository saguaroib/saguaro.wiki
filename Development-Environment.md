General:
----
This page is intended as a starting point for newcomers. It is not definitive nor limits development environments to Linux, Apache, MySQL, and PHP. The only true constant is PHP, but that's a given.

- We mainly use and *prioritize* Apache, MySQL, and PHP.
 - If using Apache, ensure your environment utilizes Apache-specific files (like *.htaccess*) properly while testing.
 - If developing for other web servers (like nginx), keep in mind your contributions may need explaining.
- While potential users may use Saguaro on a more restricted hosting platform, assume and develop as if full system access (e.g. [WebM](https://github.com/spootTheLousy/saguaro/blob/master/_core/regist/process/video.php)) is available.
 - Contributions can eventually be tailored down/disabled to support restricted platforms.

Recommended (not only!) setup:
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
 - While all the above distributions use Apache and are flavors of Linux, *nginx or alternatives* and *Windows or alternatives* are also suitable.

VirtualBox alternatives: (standalone)
----
| Software | DL Size | System |
| -------- | ------- | :----: |
| [WAMP](http://www.wampserver.com/en/) | 42MB | Windows |
| [XAMPP](https://www.apachefriends.org/) | 126MB | Multi |

- [List of Apache–MySQL–PHP packages.](//wikipedia.org/wiki/List_of_Apache%E2%80%93MySQL%E2%80%93PHP_packages) *(Wikipedia)*
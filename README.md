# ZAMPP Component Updates

Official component update packages and compatibility manifests for ZAMPP on Windows.

This repository is being initialized for the ZAMPP 5.0.1 Update Manager. No installable component packages are currently published by this catalog.

## Component catalog

| Component | Directory | Release tag |
| --- | --- | --- |
| Apache HTTP Server | [apache/](apache/) | `apache` |
| MariaDB Server | [mariadb/](mariadb/) | `mariadb` |
| OpenSSL | [openssl/](openssl/) | `openssl` |
| phpMyAdmin | [phpmyadmin/](phpmyadmin/) | `phpmyadmin` |
| Perl | [perl/](perl/) | `perl` |
| Apache Tomcat | [tomcat/](tomcat/) | `tomcat` |
| Sendmail | [sendmail/](sendmail/) | `sendmail` |
| FileZilla | [filezilla/](filezilla/) | `filezilla` |
| Webalizer | [webalizer/](webalizer/) | `webalizer` |
| WebDAV | [webdav/](webdav/) | `webdav` |
| ZAMPP Control Panel | [control-panel/](control-panel/) | `control-panel` |
| ZAMPP Upgrade Engine | [upgrade-engine/](upgrade-engine/) | `upgrade-engine` |

The [central registry](components.json) points to each component manifest. ZIP archives and checksum files will be hosted in [GitHub Releases](https://github.com/zampp-project/component-updates/releases), not committed to the source tree. Release tags identify permanent distribution categories; a published category alone does not indicate an installable package.

## Release safety

A component package must be tested for ZAMPP compatibility before it is advertised. Each future package must identify its target architecture, supported installed versions, dependencies, file destinations, SHA-256 digest, protected paths, and recovery requirements. An upstream release or an empty manifest is not authorization to install an update. OpenSSL packages must explicitly identify their supported consumers; MariaDB migrations require separate validation and database recovery planning. SHA-256 checksums verify file integrity, not publisher identity by themselves.

All component manifests start with an empty package list. The installation contract and package authentication policy must be finalized before automated upgrades are enabled.

## Related repositories and support

- [ZAMPP distributions and upgrades](https://github.com/zampp-project/xampp4)
- [PHP add-ons](https://github.com/zampp-project/php-addons)
- [Community support and discussions](https://github.com/zampp-project/xampp4/discussions)
- [Official website](https://zampp.org/)

## Licensing

Component binaries and associated materials remain subject to their respective upstream licenses. Applicable license and redistribution notices must accompany future packages.

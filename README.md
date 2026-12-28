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

## ZAMPP intellectual property and AI usage (ZAIPP 1.0)

Copyright © 2026-2027 ZAMPP Project.

Published December 28, 2026. This notice covers eligible original ZAMPP component integration, packaging, documentation, Control Panel and Upgrade Engine work. Upstream software and its existing license permissions remain unaffected. The ZAMPP Project reserves applicable rights in its original contributions and identifiable modifications. Public availability does not itself grant unrestricted rights. Use, redistribution and automated processing remain subject to applicable licenses and law, including existing open-source permissions and lawful exceptions. Modified or unofficial packages must not be falsely represented as official ZAMPP releases.

ZAMPP.org is the authoritative public policy source:

- [ZAMPP AI Usage and Intellectual Property Policy (ZAIPP)](https://zampp.org/zaipp.php)
- [ZAMPP Copyright and AI Usage Notice](https://zampp.org/ai-policy.php)
- [Legal & Official Project Notice](https://zampp.org/legal.php)
- [Publication Statement & Official Source Policy](https://zampp.org/publication_statement.php)
- [Machine-readable ZAIPP policy](https://zampp.org/.well-known/zampp-ai-policy.json)

This documentation notice does not alter existing licenses, third-party rights, previously released packages or their integrity information. It does not imply that historical packages contain ZAIPP notices.


<!-- ZAMPP-TRADEMARK-CLAIMS:BEGIN -->
## ZAMPP trademark and project identity

ZAMPP™, ZAMPP.ORG™, ZAMPP-PROJECT™ and ZAMPP PROJECT™ are trademarks claimed by the ZAMPP Project.

These claims are subject to actual use and applicable law and do not imply federal trademark registration. Lawful third-party use, applicable licenses and third-party trademark rights remain unaffected.

- [Legal & Official Project Notice](https://zampp.org/legal.php)
- [ZAIPP 1.0](https://zampp.org/zaipp.php)
- [Machine-readable policy](https://zampp.org/.well-known/zampp-ai-policy.json)
<!-- ZAMPP-TRADEMARK-CLAIMS:END -->

# ZAMPP Upgrade Engine

Official ZAMPP-compatible packages will be listed in [manifest.json](manifest.json). No packages are currently listed.

Planned release tag: `upgrade-engine`.

Updates to upgrade.exe and its required supporting files. Self-replacement must use a separately validated staging and recovery mechanism; never overwrite the running updater.

Packages require publisher authentication, SHA-256 verification, compatibility checks, backup and rollback before installation.

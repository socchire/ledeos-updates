# LedeOS updates

The packages that computers with LedeOS update themselves from. Software Update in System Preferences finds them here, together with the updates of Fedora.

LedeOS (Legacy Design Operating System) is a desktop with apps of its own, built on Fedora and KDE.

## Adding this source

LedeOS 0.3 doesn't know this address yet. Once, in Terminal:

```
sudo dnf install https://socchire.github.io/ledeos-updates/ledeos-repos-1-1.fc45.noarch.rpm
```

Then: System Preferences, Software Update.

## The key

Every package and the list of packages are signed. The key's fingerprint:

```
5265 BD06 0364 EB5F EFFE  50B0 1B2D CD99 CCF1 3F55
```

## Source and license

The source of each version lies next to its packages: `https://socchire.github.io/ledeos-updates/source/ledeos-<version>.tar.xz`

LedeOS is free software under the GNU General Public License, version 2 or (at your option) any later version. Files changed from KDE's keep their own license (LGPL). It comes without any warranty.

Made with software from the Fedora Project, some of it changed. It is not provided or supported by the Fedora Project or Red Hat, Inc. Official Fedora software is available at https://fedoraproject.org. Fedora is a trademark of Red Hat, Inc.

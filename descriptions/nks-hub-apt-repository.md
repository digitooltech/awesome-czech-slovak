The repository is for administrators who need several PHP versions side by side, or PHP on a system that other sources have stopped building for. It has PHP 5.6 to 8.5 for Debian 10 to 13 and Ubuntu 18.04, 20.04, 22.04 and 24.04. Packages are signed.

## Where the packages come from

- For Debian 12 and 13 and Ubuntu 22.04 and 24.04 it is a mirror of [packages.sury.org](https://packages.sury.org/php/), refreshed every night.
- For Debian 10 and Ubuntu 18.04 and 20.04 PHP is built from the same source packages, for amd64 only.
- For Debian 11 the last packages on sury.org came out on 10 November 2026. Newer revisions are built here, also for amd64 only.

PECL extensions such as imagick, redis and xdebug are included. Some are missing from the local builds, for example grpc and uploadprogress.

## How to add it

The page at [repo.nks-hub.cz](https://repo.nks-hub.cz/) has commands to copy: download the key, write the source file and install with apt. Debian 10 and 11 need their base sources from archive.debian.org, otherwise the installation fails. The page also lists the current version of each branch.

## Price

The repository is public and free, without registration. The scripts that build the packages are not public. The same repository carries packages of the Textida editor and of LiberShare.

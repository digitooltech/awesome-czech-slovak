NKS WebDev Console manages a local web development environment from a desktop window, the command line, a REST API and MCP. Plugins provide Apache, PHP, MySQL or MariaDB, Redis, Mailpit and other services. Each site can have its own PHP version and settings, and the application takes care of local domains and HTTPS certificates.

It suits a developer who maintains older sites on PHP 7 while writing new ones on PHP 8, and a team split between Windows and Mac.

## What it does

- Creates a site with a .local or .test domain, adds it to the hosts file and issues a certificate from the local mkcert authority.
- Migrates sites, certificates and databases from MAMP PRO. It first shows what it would do, and the real migration is a separate step.
- Exposes a site in progress to the internet through a Cloudflare tunnel.
- Backs up sites and databases and restores them.
- Gives an AI agent tools for sites, databases and services. Deleting and other irreversible steps need a person's approval, and every call is logged.

## Where it runs and what it costs

Public packages are for Windows 10 and 11 x64, macOS 14 and later on Apple silicon, and Linux x86_64 with glibc 2.28 or later. The program is free under the MIT licence. The local REST API is protected by a token, and the bundled MCP server uses stdio.

## Where to start

Installers are in the [GitHub releases](https://github.com/nks-hub/webdev-console/releases). On Windows the application asks for administrator rights once at launch. On macOS and Linux you add the wdc command to the path yourself.

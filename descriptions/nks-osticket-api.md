NKS osTicket API is a plugin for the osTicket help desk. The built-in API can only create tickets. This plugin adds a single JSON endpoint through which another system or an AI agent can also read, search, update and answer them. The core files of osTicket are not modified.

## What it can do

- List and search tickets, and read whole threads and statistics.
- Answer a customer by e-mail in the name of a specific agent, with attachments.
- Create, update, assign and delete a ticket.
- Link related tickets as a parent and its children.
- Download an attachment sent by the customer.

Writes go through the classes of osTicket, so alerts and logs work as they do in the staff panel.

## Permissions

It uses the API keys of osTicket itself, which are bound to an IP address. Every action needs its own permission, and all of them are off by default. The osTicket administration does not show the new permissions, so they are granted with a database command. The error response prints that command in full.

## What it needs and how to start

PHP 8.0, bash and access to the osTicket web root. It is developed against version 1.18, and older versions have not been tried. The script deploy.sh in the [GitHub repository](https://github.com/nks-hub/nks-osticket-plugin) installs it, and the API works as soon as the files are copied. The plugin is free under the MIT licence. A separate server, NKS osTicket MCP, makes it available to AI agents.

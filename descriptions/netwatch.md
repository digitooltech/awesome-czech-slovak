NetWatch answers the complaint that "the VPN is slow". It measures the Wi-Fi, the router, the internet and the VPN tunnel at the same time and shows which of them adds latency or loss. It is a Windows console program that support sends to a user, who runs it without installation or administrator rights.

## What it measures

- The active network adapter and, on Wi-Fi, the signal strength, channel and negotiated rate.
- Response times of the router, public addresses, the DNS server and hosts behind the tunnel, with the average, jitter and loss of each.
- The route to a target with host names, and a notice when the route changes.
- Download and upload speed through Cloudflare, or Ookla when that fails. Other probes pause during the test, so that a saturated line does not look like an outage.

It recognizes the VPN adapter by itself, including WireGuard, OpenVPN, FortiClient, Cisco AnyConnect and Tailscale.

## Records for support

A log and daily CSV files are written to the logs folder as the program runs. The `-report` switch turns them into a page with charts, and `-once` does a single round and prints a report to paste into a ticket. The records contain addresses and network names, so read them before sending them outside the company.

## Where it runs and how to start

It needs Windows 10 or 11, which already include .NET Framework 4.8. There is no account or telemetry, and the program is free under the MIT licence. The [GitHub release](https://github.com/nks-hub/netwatch/releases) has two files to copy next to each other. Hosts behind a company VPN go into netwatch.conf.

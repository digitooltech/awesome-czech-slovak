nks-talk-notify delivers notifications from Nextcloud to mobile apps that are not published by Nextcloud GmbH. Only the services of Apple and Google can wake a closed app, and they accept messages only from the owner of that app's keys. The gateway keeps those keys on your own server. It was written for the OwnTalk client, but any app that speaks the push-v2 protocol can use it.

## What it does

- Sends iOS an alert that the app decrypts before showing it, and incoming calls through PushKit.
- Sends Android a data message with the priority taken from Nextcloud.
- Serves several Nextcloud servers at once.
- Verifies the signature of each registration and message and drops repeated deliveries.

## What it knows about users

The text of a notification is encrypted with a key that exists only on the phone, so the gateway cannot read it. It does not store names, server addresses, IP addresses or message metadata. While passing a message on, it sees which device receives it and when.

## What to keep in mind

Nextcloud allows only one such gateway to be configured. There is no retry queue: a message refused by Apple or Google is reported as failed.

## What it needs and how to start

A public HTTPS address, Docker or Python 3.12, and an APNs key or a Firebase project for your own app. It has been verified against Nextcloud 34. No Docker image is published; you build it from the [GitHub repository](https://github.com/nks-hub/nks-talk-notify), which also has instructions for the Nextcloud administrator. The licence is GPL-3.0-or-later.

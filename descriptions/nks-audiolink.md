NKS AudioLink plays the sound of a Windows computer on the sound card of a Linux machine in the same network. It helps when the amplifier and speakers are connected to a home server, while music, films and calls run on a computer elsewhere.

## What it does

- Captures the whole output of a sound card, one selected application, or another input. It installs no driver of its own.
- Runs on Linux as a service under an unprivileged account. ALSA and systemd are enough; it needs no desktop session or PulseAudio.
- Adjusts its buffer by how the packets arrive, or uses a value you set.
- Reconnects after a server outage or after the computer wakes up.
- Shows signal levels, lost frames and network response. The server has an optional read-only dashboard in the browser.

## What to expect

Audio is sent uncompressed as 48 kHz, 16-bit stereo, and the server accepts one sender at a time. Packets can be authenticated with a shared key but are not encrypted, so the stream belongs on a trusted local network or a VPN. The delay from the source to the speaker has not been measured physically yet. There is no multi-room playback.

## Where it runs and how to start

The client is for Windows 10 and later on x64, the server for Linux x64. The licence is MIT. As of December 2026 the pre-release 0.1.0-rc.3 is available, with both archives in the [GitHub releases](https://github.com/nks-hub/nks-audiolink/releases). By default the server accepts only local connections, so allowed addresses and the sound device have to be set in its configuration.

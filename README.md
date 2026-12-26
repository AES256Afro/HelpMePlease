# HelpMePlease

HelpMePlease is a planned remote support app for helping friends and family with their computers. **It is not built yet.** This repository holds the design and the build plan. There is nothing to install.

![Requests screen of the management portal: five open requests with their status, and the details of a printer problem](docs/screenshots/requests.jpg)

Try the design in a browser: the [demo](https://helpmeplease.getnerp.com/) links the ten screens on made-up people and devices. It connects to no computer and sends nothing. The [presentation demo](https://helpmeplease.getnerp.com/guide.html) explains each screen.

## What it will do

- Friends and family ask for help from a desktop app (Windows, macOS, Linux), a web page or a browser extension.
- One person answers from a web portal on a home server.
- After the person approves it, the helper sees or controls the screen and copies files in both directions. Each tool is approved separately, and files are limited to approved folders.
- Each device has its own certificate from a private certificate authority. A helper without one can only send messages. The administrator deploys, renews, replaces and revokes certificates in the portal.
- The portal shows the status, health and recent changes of each computer, and a log of sessions, permissions, file copies, certificates and sign-ins.

## Limits

- Phones and tablets cannot be controlled. iPhones and iPads with iOS 27 or later can share their screen from the web page. Android browsers cannot.
- Control needs the desktop app on both computers.
- Covering private windows depends on the operating system and is not available on Linux with Wayland.

## Files

| Path | Contents |
|---|---|
| [`docs/BUILD_PLAN.md`](docs/BUILD_PLAN.md) | Parts, libraries, security design, nine milestones, performance targets and cost |
| [`mockups/`](mockups) | Source of the ten screens, made as a Claude Design canvas. They do not open correctly as plain files. Use the demo to see them. |

The first milestone is a test of remote control on Windows, macOS and Linux.

## License

AGPL-3.0-only, see [`LICENSE`](LICENSE). [`NOTICE`](NOTICE) adds terms under section 7: a copy or fork, including one run as a network service, keeps the attribution line "Based on HelpMePlease by AES256Afro", says it has been changed, and does not use the HelpMePlease name.

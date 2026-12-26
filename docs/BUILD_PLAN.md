# HelpMePlease build plan

Written 2026-12-25. Screens: [demo](https://helpmeplease.getnerp.com/), source in `mockups/`. No code exists yet.

Facts marked "to test" are assumptions that milestone 1 must prove. Sources are at the end.

## 1. Recommendation

| Question | Recommendation |
|---|---|
| Remote control | Write our own desktop app in Rust. Use RustDesk code for the parts where milestone 1 shows it is better, most likely Linux, and MIT, Apache-2.0 and BSD libraries for the rest. Do not deploy MeshCentral. |
| Access from outside the home | Publish only the family-facing API and web page through the existing Cloudflare Tunnel. Keep the management portal on the private Tailscale network. |
| Server | Node 24, TypeScript, Express 5, React, SQLite. BoxPilot already uses this stack except SQLite. Ships as a BoxPilot catalog app. |
| Certificates | step-ca runs beside the server as a private certificate authority. The root key stays offline. |
| License | AGPL-3.0 with a NOTICE file, as chosen for BoxPilot and Porchlight. It allows RustDesk code to be used, and requires the source of released versions to be available. |

Milestone 1 tests the largest risk, remote control on three systems, before anything else is built. If it fails, section 3 gives the fallback.

## 2. Parts

| Part | Runs on | Purpose |
|---|---|---|
| Server | Home server, BoxPilot catalog app | Accounts, requests, messages, permissions, certificates, audit log, session setup |
| Certificate authority (step-ca) | Home server, second container of the same app | Issues and renews certificates. Not reachable from outside. |
| Management portal | Browser, private network only | Screens 1 to 4 and 8 to 10 |
| Desktop app | Windows, macOS, Linux | Family: request help, approve and stop sharing. Helper: the same app in helper mode, which holds the helper's certificate. |
| Web page | Any browser | Requests, messages, photos, and screen viewing where the browser supports it |
| Browser extension | Chrome, Edge, Firefox | Connects the browser to the support platform: requests and their status, messages, sharing one tab after approval, and an optional picture of the page |

The desktop app uses Tauri 2 with a Rust core. Tauri 3 is still an alpha release.

Screen, sound, control and files travel directly between the two devices over WebRTC, encrypted end to end. The server sets up the session and does not receive the content. When a direct connection is not possible, a relay (TURN) forwards the encrypted data without being able to read it.

## 3. Remote control options

| | Own app | RustDesk product | MeshCentral |
|---|---|---|---|
| License | AGPL-3.0 | AGPL-3.0; Server Pro is paid | Apache-2.0 |
| Approval screens as in the mockups | Yes | Its own dialogs, unless we fork it | Its own prompts, set per server, device group, device or user |
| Our certificate checked on the device | Yes | Not documented | No client certificate login found in its settings |
| File access limited to chosen folders | Yes | Not documented | No limit found in the agent's file listing code |
| Session control from our portal | Yes | The docs we read name an API but do not describe starting sessions | Can be embedded with login tokens |
| What a compromised server can do | Ask to connect. The person still has to approve. | Not assessed | Send new agent code to every device |
| Work for us | Largest | Smallest | Medium |

**Libraries for our own app.** Licenses and versions read from crates.io and GitHub on 2026-12-25.

| Function | Library | License |
|---|---|---|
| Connection, video and sound | `libwebrtc` from LiveKit's Rust SDK, or `webrtc` (webrtc-rs) | Apache-2.0; MIT or Apache-2.0 |
| Screen capture, all systems | The desktop capturer included in LiveKit's `libwebrtc` | Apache-2.0 |
| Screen capture, Windows | `windows-capture` | MIT |
| Screen capture, macOS | `screencapturekit` | MIT or Apache-2.0 |
| Screen capture, Linux on Wayland | `ashpd` with `pipewire` | MIT |
| Mouse and keyboard | `enigo`; `reis` for Wayland | MIT |
| Clipboard | `arboard` | MIT or Apache-2.0 |
| H.264 video, if needed | `openh264` | BSD-2-Clause. H.264 also has patents, so VP8, VP9 or AV1 is preferred. |

**Where RustDesk code is expected to help.** RustDesk is allowed where it improves the platform (owner, 2026-12-25).

| Part | Starting point | Reason |
|---|---|---|
| Linux capture on Wayland, including the login screen | RustDesk | It captures without the selection dialog on supported devices. No library in the list above does this. |
| Linux mouse and keyboard on Wayland | Compare both | `enigo` lists its Wayland support as experimental |
| Windows and macOS capture and input | Libraries above | Smaller to maintain. Change to RustDesk if it measures better. |
| Connection, approval, certificates, files | Our own code and the libraries above | These enforce our security rules |

Milestone 1 compares them on delay, processor use and reliability. Capture without the selection dialog removes a system prompt, so our own approval screen is required before it starts. Copied RustDesk code is kept in its own folder with its origin and version recorded, and its security fixes are followed.

**Rule for outside code (owner, 2026-12-25).** Free code that asks only for credit is allowed. RustDesk code is also allowed where it improves the platform.
- Allowed: MIT, Apache-2.0, BSD, ISC and Zlib. CI refuses any other license until it is reviewed.
- Credit: a `THIRD_PARTY_NOTICES` file is generated for every release and shown in the app under About. It contains each license text and the Apache NOTICE files.
- RustDesk (AGPL-3.0): allowed, with credit and with our source published. Other GPL and AGPL code is reviewed case by case.
- Before a library is added: check that it is maintained, has no open known vulnerability, and is pinned to an exact version. CI checks all libraries for new vulnerabilities every day.

**Why not MeshCentral.** Its server sends the agent the code it runs, so whoever controls the server controls every family computer. That conflicts with the certificate and approval requirements. It also had two high severity cross-site WebSocket hijacking advisories (CVE-2024-26135 and CVE-2026-66420) and a third high severity advisory fixed in 1.1.60. It is actively maintained; version 1.3.3 is from 2026-12-23.

**Why not RustDesk as it is.** Access control, audit log and web console need Server Pro ($11.88 a month for 1 user and 20 devices, or $23.88 for 10 users and 100 devices, billed yearly). It would still have separate approval screens and no use of our certificates.

**Fallback.** If milestone 1 fails, that system gets screen viewing only until control works, and the portal shows this for the device. A separately installed RustDesk app remains possible for those devices. Its sessions have none of our folder limits, approval screens or certificate checks.

## 4. API for other tools

The server gets a versioned API (`/api/v1`), so that other tools can request sessions and read device health later. They do not share a database, accounts or code with HelpMePlease.

## 5. Network access

| Address | Reachable from | Contents |
|---|---|---|
| Portal | Private Tailscale network only | Everything in the management portal |
| Family API and web page | Internet, through Cloudflare Tunnel | Requests, messages, photos, invitations, health reports, session setup |
| Certificate authority | Inside the app only | Issue and renew |

- The public name is a subdomain of a domain you already own. Some networks block newly registered domains.
- The portal must be refused on the public name by the server itself, in addition to the tunnel settings.
- Other helpers, such as Sam in the mockups, need Tailscale access to open the portal.
- Relay: Cloudflare TURN at $0.05 per GB. One hour at 1.5 Mbit/s is about 0.7 GB, so about $0.04. Direct connections cost nothing. Running our own relay would need open ports on the home router.
- Cloudflare can read messages, photos and health reports in transit, because it handles the encryption for the public name. It cannot read session content. If that is not acceptable, message contents can be encrypted in the apps as well, which adds work.

**Certificates and the tunnel.** Cloudflare accepts a private certificate authority for client certificates only on Enterprise plans. The app therefore proves its certificate to the server itself: the server sends a random value and the device signs it with its private key. This works through the tunnel and does not depend on Cloudflare. Tailscale Funnel could pass connections through unopened, but it is in beta and has unpublished bandwidth limits.

## 6. Certificates and access

**Issuing**
1. The administrator selects Deploy. The server creates a link that works once and expires in 30 minutes.
2. The app creates a private key on the device: TPM on Windows, Secure Enclave on macOS, TPM on Linux where available. Without that hardware the key is stored in the system's protected storage, and the portal shows this.
3. Both sides show a 6-digit number calculated from the device's public key. The administrator approves only if the numbers match.
4. The certificate is valid for 90 days and renews 14 days before it expires.

**Changing**
- Renew: new key and certificate. The old one is revoked after the device confirms the new one.
- Edit: issues a replacement, because an issued certificate cannot be changed.
- Revoke: the server checks its own revocation list on every connection and ends open sessions immediately. Devices also receive the list.
- Renew all: both certificates work for 7 days so that offline devices are not locked out.
- The last administrator device cannot be revoked. The recovery kit (printed codes and the encrypted offline root key) restores access.

**Before a certificate is deployed,** a user can sign in and send messages. Every other tool is refused by the server and by the device being helped, not only hidden in the portal.

**Web page users** cannot hold a device certificate. They get a token limited to messages, photos and screen sharing they start themselves. It expires after 30 days.

**Portal in a browser:** sign-in uses a passkey. Remote sessions start in the helper's desktop app, because that is where the certificate is.

## 7. How a session starts

1. The helper asks to connect. The server checks the account, certificate, allowed tools, allowed people and end date.
2. The server issues a permit for one session that expires after 60 seconds.
3. The family device checks the permit, the helper's certificate and its own local settings. The strictest setting applies.
4. The person sees who is asking and for what, and selects Allow or Do not allow.
5. Both devices sign their WebRTC connection details with their private keys. The check number is calculated from both, so a changed connection shows two different numbers.
6. The family device checks every action (mouse, file, clipboard, restart) against what was allowed. Stop sharing works without the server.

## 8. Threats and protections

| Threat | Protection |
|---|---|
| Stolen helper password | Passkey, plus a certificate on an approved device |
| Stolen helper laptop | Revoke in the portal; key cannot be copied where hardware protects it; approval still needed |
| Home server compromised | The person approves every session; file folders are enforced on the device; root key is offline |
| False update sent to devices | Updates are signed with a key that is not stored on the home server |
| Connection intercepted | Signed connection details and matching check number |
| Scammer pretends to be Alex | Only enrolled helpers can ask; the app shows the scam steps; Alex never asks for codes |
| Harmful file from the public page | Photos are re-encoded; size and rate limits; other file types refused |
| Audit log edited | Each entry includes the hash of the previous one; a copy is backed up |

Remaining risk: a person who approves a request without checking it. Unattended access removes the approval step, so it stays off until milestone 8 and needs a setting made on the device.

## 9. Limits found while planning

These change what the mockups promise. The screens should be corrected as each milestone reaches them.

| Mockup | What is possible |
|---|---|
| Phones cannot share their screen | iPhone and iPad can from iOS 27. Android browsers cannot. The mockups are corrected. |
| Password windows are always covered | Reliable on macOS (to test), best effort on Windows, not available on Wayland. The app must show which applies. |
| Every file is scanned | Microsoft Defender can be called on Windows. macOS has no public scanner to call, so files are marked as downloaded and checked when opened. Linux needs ClamAV. |
| Run as administrator | On Windows the approval prompt is on a protected screen, which needs a system service. Planned for milestone 8. |
| Restart and reconnect | Needs the same service. Milestone 8. |
| Linux remote control | Wayland asks the person to choose a screen. The permission can be remembered where the desktop supports it. |
| macOS screen permission | macOS asks again about once a month (reported for macOS 15; to test on current versions). |

## 10. Milestones

Each milestone ends with a release that can be used or a decision. Work on the next one starts after its checks pass.

### 1. Remote control test
Small programs, not the product. Test on Windows 11, macOS, and Linux on both Wayland and X11.
- Show the screen on another computer, control mouse and keyboard, and copy a file, over WebRTC.
- Connect from outside the home network, directly and through the relay.
- Choose the WebRTC library: `webrtc-rs` or LiveKit's `libwebrtc`, used without a LiveKit server.
- Compare LiveKit's desktop capturer, the separate capture library for each system, and RustDesk's capture and input code.
- Create a private key in the TPM and Secure Enclave and sign with it.
- **Passes when** text is readable and typing is usable on all three systems through the relay. Otherwise use the fallback in section 3.

### 2. Server, requests and messages
First version family can use.
- Server, database, accounts with passkeys, audit log, portal screens 1, 3 and 4.
- Web page with invitation link, messages, photos and notifications to you.
- Container image, BoxPilot catalog entry, backup and restore.
- **Passes when** someone outside your home sends a request from a phone and gets your reply, and a restored backup works.

### 3. Certificates and user access
- step-ca, offline root, enrollment, renew, replace, revoke, renew all, recovery kit. Screens 8 and 9.
- **Passes when** a user without a certificate is refused every sensitive API call, a revoked device is disconnected within 5 seconds, and the recovery kit restores a lost administrator.

### 4. Desktop app with screen viewing
- Screen 5: requests, messages, approval, stop sharing, scam steps, large text.
- Helper mode with screen 2 in view only, monitor switching, drawing and voice.
- Installers, signing and automatic updates.
- **Passes when** a family member installs it from the invitation without help and you view their screen.

### 5. Control, file manager and clipboard
- Mouse and keyboard, file manager limited to approved folders, clipboard, recording with approval.
- **Passes when** attack scripts cannot read outside the approved folders (including links and `..` paths) or send input after control is withdrawn.

### 6. Device health
- Screen 10: status, changes, alerts, privacy, and approved fixes.
- **Passes when** each check matches the system's own value on all three systems.

### 7. Browser extension
- Screen 7. Covering is applied before the picture leaves the browser.
- **Passes when** card and password fields never appear in the sent image, checked by reading the image.

### 8. System service
- Run as administrator, restart and reconnect, access when nobody is present within set hours.
- Highest privilege in the product, so it gets its own security review before release.
- **Passes when** the review has no open high findings.

### 9. Release review
- Security review of the whole product, restore test, accessibility check with a screen reader and 200% text, guide for family.

Milestones 6 and 7 do not depend on each other. Milestone 7 needs only 2.

### Demo
The mockups are published with invented data at [helpmeplease.getnerp.com](https://helpmeplease.getnerp.com/), with a [presentation demo](https://helpmeplease.getnerp.com/guide.html) (2026-12-25).

## 11. Testing

- Server and portal: unit and API tests in CI, browser tests for each screen.
- Permissions: one test for every combination of role, certificate state and tool. A new tool fails CI until it has a rule.
- Desktop app: built in CI for all three systems. Capture and input need real desktops: your Mac, the Windows PC, and a Linux virtual machine on the home server.
- Security code: a throwaway attack script for each milestone, in addition to normal tests.

### Performance targets

These are our own targets. Milestone 1 measures them and adjusts any that prove unrealistic.

| Measure | Target |
|---|---|
| Delay from mouse or key press to the change on the helper's screen | Under 100 ms on the same network, under 200 ms over the internet with a direct connection |
| Frame rate at 1080p | 30 per second, falling to 10 on a slow connection while text stays sharp |
| Processor use on the family computer while sharing | Under 15% with hardware video encoding, under 35% without |
| Processor use while idle | Under 1% |
| Memory while idle | Under 150 MB |
| File copy | At least 70% of the connection speed, without freezing the screen picture |

Methods: hardware video encoding where the system has it, sending only changed screen areas, direct connections before the relay, and a separate data channel so that file copies do not delay mouse and keyboard input.

## 12. Cost

| Item | Cost |
|---|---|
| Home server, tunnel, domain, step-ca | None added |
| Apple signing | Uses an existing Apple Developer Program membership |
| Windows signing (Microsoft Artifact Signing) | About $10 a month, to confirm in the Azure portal |
| Relay | $0.05 per GB, only when a direct connection fails |

Without Windows signing, family members see a SmartScreen warning when they install the app. Both paid items can be left out: the app still works without signing, and without the relay some connections between two strict networks will fail.

## 13. Needed from you

| When | What | Where |
|---|---|---|
| Before 1 | Confirm the own app and the public name. | Reply in chat |
| Before 1 | A Cloudflare TURN key | [TURN documentation](https://developers.cloudflare.com/realtime/turn/). In the [Cloudflare dashboard](https://dash.cloudflare.com/), open Realtime, then TURN, and create a key. |
| Before 2 | A tunnel route for the public name. BoxPilot's Cloudflare token needs the permission Account, Cloudflare Tunnel, Edit. | [Cloudflare API tokens](https://dash.cloudflare.com/profile/api-tokens), then BoxPilot's Connect Cloudflare screen |
| Before 4 | Windows signing account. Microsoft lists 1 to 30 business days for identity checks, so start during milestone 2. Individuals in the USA are eligible. Needs a paid Azure subscription. | [Artifact Signing quickstart](https://learn.microsoft.com/en-us/azure/artifact-signing/quickstart) |
| Before 4 | One family member with each system who will test | Your choice |

## 14. Sources

Read 2026-12-25.
- RustDesk: [pricing](https://rustdesk.com/pricing), [self-hosting](https://rustdesk.com/docs/en/self-host/), [Linux client](https://rustdesk.com/docs/en/client/linux/), [source](https://github.com/rustdesk/rustdesk)
- Libraries: [LiveKit Rust SDK](https://github.com/livekit/rust-sdks), [webrtc-rs](https://github.com/webrtc-rs/webrtc), [windows-capture](https://github.com/NiiightmareXD/windows-capture), [screencapturekit](https://github.com/doom-fish/screencapturekit-rs), [ashpd](https://github.com/bilelmoussaoui/ashpd), [pipewire](https://gitlab.freedesktop.org/pipewire/pipewire-rs), [enigo](https://github.com/enigo-rs/enigo), [reis](https://github.com/ids1024/reis), [arboard](https://github.com/1Password/arboard), [openh264](https://github.com/ralfbiedert/openh264-rs)
- MeshCentral: [source](https://github.com/Ylianst/MeshCentral) (`meshagent.js`, `agents/meshcore.js`, `webserver.js`, `meshcentral-config-schema.json`), [agent source](https://github.com/Ylianst/MeshAgent), [advisories](https://github.com/Ylianst/MeshCentral/security/advisories), [CVE-2026-66420](https://nvd.nist.gov/vuln/detail/CVE-2026-66420)
- Cloudflare: [own certificate authority](https://developers.cloudflare.com/ssl/client-certificates/byo-ca/), [TURN](https://developers.cloudflare.com/realtime/turn/)
- Tailscale: [Funnel](https://tailscale.com/docs/features/tailscale-funnel)
- Microsoft: [Artifact Signing](https://learn.microsoft.com/en-us/azure/artifact-signing/quickstart), [signing options and price](https://learn.microsoft.com/en-sg/windows/msix/package/signing-package-overview)
- Browser screen sharing: [MDN compatibility data](https://github.com/mdn/browser-compat-data/blob/main/api/MediaDevices.json)
- Wayland permissions: [RemoteDesktop portal](https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.RemoteDesktop.html)
- macOS monthly prompt: [9to5Mac](https://9to5mac.com/2024/08/14/macos-sequoia-screen-recording-prompt-monthly/)
- Certificate authority: [step-ca](https://github.com/smallstep/certificates)

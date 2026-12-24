<div align="center">

<img src="assets/birush-logo.webp" alt="BIRUSH logo" width="112" />

# BIRUSH

### Two Peers. One Rush.

**A browser-native peer-to-peer collaboration workspace.**

<a href="https://birush.vercel.app/">
  <img src="https://img.shields.io/badge/Visit%20site-OPEN%20BIRUSH-171923?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Visit site" />
</a>
<a href="https://github.com/Lohesh-Kumar-K-N/BIRUSH-Support/issues">
  <img src="https://img.shields.io/badge/Report%20a%20problem-GitHub%20Issues-d9534f?style=for-the-badge&logo=github&logoColor=white" alt="Report a problem" />
</a>
<a href="https://github.com/Lohesh-Kumar-K-N/BIRUSH-Support/discussions">
  <img src="https://img.shields.io/badge/Join%20the%20community-Discussions-2867b2?style=for-the-badge&logo=github&logoColor=white" alt="Join discussions" />
</a>

**[Visit site: birush.vercel.app](https://birush.vercel.app/)**

</div>

---

## Collaboration, without the usual cloud middleman

Most collaboration platforms depend on accounts, central application servers, databases and cloud storage to make people work together.

**BIRUSH takes a different route.** It brings browsers together using a lightweight signaling handshake, then uses direct WebRTC connections for the actual collaboration.

Share files, chat, make voice or video calls, synchronize a clipboard, draw together and play chess — all within a temporary peer session.

**The key idea:** the signaling service helps peers find and connect to each other. It is not the server that carries your everyday chat messages or file contents.

## What makes BIRUSH different?

<table>
  <tr>
    <td width="50%" valign="top">

### Chat without a central chat server

Messages travel over WebRTC data channels between connected browsers. BIRUSH does not need a central application server or a persistent chat database to store and forward every conversation.

    </td>
    <td width="50%" valign="top">

### No Redis. No session database.

Session-code rendezvous is handled through MQTT broker topics. Guests can identify the broker from the code prefix, so joining does not require a Redis lookup, shared KV store or central session registry.

    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">

### Files move peer to peer

Files are transferred directly between browsers through WebRTC data channels. They are not first uploaded to a BIRUSH cloud file bucket for the other peer to retrieve.

    </td>
    <td width="50%" valign="top">

### Signaling is not content delivery

MQTT is used for temporary rendezvous and WebRTC connection negotiation. Chat, files and collaboration data use the established peer connection instead of being sent through the MQTT broker.

    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">

### Two brokers, automatic fallback

BIRUSH uses EMQX as its primary MQTT signaling broker and Mosquitto as its fallback. The invitation identifies the active broker, and the host can issue a replacement code if it has to fail over before a guest joins.

    </td>
    <td width="50%" valign="top">

### No account wall

Peers can start a temporary session using a code, invitation link or QR code. There is no user registration requirement to begin collaborating.

    </td>
  </tr>
</table>

## One session. A complete workspace.

BIRUSH brings multiple tools into the same connected experience:

- **File Transfer** — direct browser-to-browser file sharing, with binary-safe chunk transfer and SHA-256 integrity verification.
- **Secure Chat** — real-time messages, quoted replies, ephemeral voice notes and live polls.
- **Voice Links** — peer-to-peer voice calls.
- **Video Streams** — camera video and screen sharing.
- **Shared Clipboard** — synchronized text across connected devices.
- **Studio Canvas** — collaborative drawing with tools such as shapes, eraser, flood fill and undo/redo.
- **Chess** — live peer chess with host-authoritative moves and synchronized clocks.

## How a connection works

1. **The host starts a session.** BIRUSH connects to an available MQTT signaling broker.
2. **BIRUSH creates an invitation.** The host can share a broker-prefixed six-digit code, a direct invitation link or a locally generated QR code.
3. **The guest joins.** The prefix identifies the signaling broker, so the guest does not need a central database lookup to discover it.
4. **The browsers negotiate WebRTC.** MQTT carries the temporary connection setup information, including the WebRTC offer/answer and ICE candidates.
5. **The peers communicate directly.** Once the WebRTC connection is established, supported application data and media travel peer to peer.

### A note about the code

The session code uses one broker-identifying letter followed by six digits. `B` identifies the EMQX primary broker and `M` identifies the Mosquitto fallback broker. The displayed code is grouped for readability; the broker prefix is part of the connection information, not a second user identity.

## Under the hood

BIRUSH is built with browser-native HTML, CSS and JavaScript. Its networking model separates connection setup from the actual collaboration traffic:

| Component | Responsibility |
|---|---|
| **WebRTC** | Direct data channels and real-time audio/video between peers. |
| **MQTT over secure WebSockets** | Temporary session rendezvous and WebRTC signaling only. |
| **EMQX + Mosquitto** | Primary and fallback public signaling brokers. |
| **STUN** | Helps browsers discover network paths for direct WebRTC connectivity. |
| **Browser memory** | Holds temporary session content and received file data during use. |

BIRUSH currently uses public STUN servers and does not depend on a paid TURN relay service. This keeps the infrastructure lean, but it also means some restrictive networks may prevent a direct peer connection.

## Privacy by design — and its boundaries

BIRUSH is designed to avoid a central content store:

- Files, chat, polls, clipboard updates, canvas operations and chess state are sent through WebRTC data channels.
- Audio and video use WebRTC media streams.
- MQTT carries connection setup and signaling metadata, not the contents of conversations or files.
- Temporary session content is held in browser memory rather than a persistent BIRUSH chat or file database.
- Voice-note object URLs are released when cleared or when the session ends.

**A useful distinction:** direct peer-to-peer transport does not mean that no infrastructure is involved. MQTT brokers assist with finding and connecting peers, and STUN assists with network traversal. WebRTC encrypts its transport, but users should still avoid sharing sensitive information with people they do not trust.

## Screenshots

A small look at the product — the screenshots below show the entry page and the connected workspace. The individual tools are available from within that workspace, so this README keeps the gallery intentionally short.

<div align="center">

**BIRUSH landing page**

<img src="assets/homepage.webp" alt="BIRUSH landing page with Connect, File Transfer and Enter Code options" width="100%" />

**The connected workspace**

<img src="assets/workspace.webp" alt="BIRUSH workspace with File Transfer, Secure Chat, Voice Links, Video Streams, Shared Clipboard, Studio Canvas and Chess" width="100%" />

</div>

## Honest trade-offs

BIRUSH's lightweight, direct-connection approach has practical limits:

- **Direct connections are not guaranteed everywhere.** Without a TURN relay, strict NAT configurations, corporate firewalls or blocked UDP paths can prevent WebRTC from connecting.
- **The signaling brokers still matter during setup.** If the available MQTT brokers are unreachable, new peers may not be able to establish a session.
- **The host is important in multi-peer rooms.** The current multi-peer design uses a host-centred topology for shared collaboration state. If the host leaves, the shared session ends.
- **Large received files use device memory.** File chunks are assembled and verified in browser memory before the browser receives the completed file. Very large files are therefore limited by available RAM.
- **Temporary means temporary.** Session content is not intended to be a permanent cloud backup. Users should save files they want to keep on their own device.

## Help improve BIRUSH

This repository is the public place to report problems, suggest improvements and ask questions. It is separate from the application source-code repository.

- **Found a bug?** [Open a GitHub Issue](https://github.com/Lohesh-Kumar-K-N/BIRUSH-Support/issues).
- **Have a feature idea?** [Start a Discussion](https://github.com/Lohesh-Kumar-K-N/BIRUSH-Support/discussions).
- **Need help or want to ask a question?** [Join Discussions](https://github.com/Lohesh-Kumar-K-N/BIRUSH-Support/discussions).
- **Found a possible security vulnerability?** Please do not post it publicly. Read [SECURITY.md](SECURITY.md) for private reporting instructions.

When reporting a bug, include the steps to reproduce it, what you expected, what happened instead, and your browser/operating system. Do not post passwords, private session codes, tokens or personal information.

---

<div align="center">

### BIRUSH — Two Peers. One Rush.

<a href="https://birush.vercel.app/">
  <img src="https://img.shields.io/badge/Visit%20site-OPEN%20BIRUSH-171923?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Visit site" />
</a>

[Support](https://github.com/Lohesh-Kumar-K-N/BIRUSH-Support/issues) · [Community](https://github.com/Lohesh-Kumar-K-N/BIRUSH-Support/discussions)

</div>

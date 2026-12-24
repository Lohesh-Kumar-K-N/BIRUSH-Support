<div align="center">

<img src="assets/birush-logo.webp" alt="BIRUSH logo" width="104" />

# BIRUSH

### Two Peers. One Rush.

**A browser-native workspace for direct peer-to-peer collaboration.**

<a href="https://birush.vercel.app/"><img src="https://img.shields.io/badge/VISIT%20SITE-Open%20BIRUSH-171923?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Visit site" /></a>
<a href="https://github.com/Lohesh-Kumar-K-N/BIRUSH-Support/issues/new?template=bug_report.yml"><img src="https://img.shields.io/badge/REPORT%20A%20BUG-GitHub%20Issues-d9534f?style=for-the-badge&logo=github&logoColor=white" alt="Report a bug" /></a>
<a href="https://github.com/Lohesh-Kumar-K-N/BIRUSH-Support/issues/new?template=feature_request.yml"><img src="https://img.shields.io/badge/SUGGEST%20A%20FEATURE-Share%20an%20idea-7c4dff?style=for-the-badge&logo=github&logoColor=white" alt="Suggest a feature" /></a>
<a href="https://github.com/Lohesh-Kumar-K-N/BIRUSH-Support/discussions"><img src="https://img.shields.io/badge/COMMUNITY-Discussions-2867b2?style=for-the-badge&logo=github&logoColor=white" alt="Community discussions" /></a>

</div>

---

## Collaboration, without the usual cloud middleman

BIRUSH brings people together in a temporary browser session. Connect with an invitation code, link or QR code, then use a shared workspace for messaging, file transfer, voice and video, collaborative tools and chess.

The central design choice is simple: **use signaling to help peers connect, then let the browsers communicate directly wherever the network allows.**

## What makes BIRUSH different?

<table>
<tr>
<td width="50%" valign="top">

### Chat without a central chat server

In a two-peer session, chat messages travel directly between browsers over a WebRTC data channel. There is no central BIRUSH chat service storing and forwarding every message.

</td>
<td width="50%" valign="top">

### No Redis. No session database.

A joining peer can identify the signaling broker from the invitation code prefix. Session rendezvous uses MQTT topics instead of a Redis lookup, shared KV store or central session registry.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Your files do not take a cloud-storage detour

File data is transferred browser to browser over WebRTC. BIRUSH does not require the sender to upload a file to a central BIRUSH storage bucket before the receiver can download it.

</td>
<td width="50%" valign="top">

### MQTT signals. WebRTC carries the collaboration.

MQTT is used for short-lived rendezvous and WebRTC negotiation. Once peers establish their connection, supported chat, file and collaboration data travel over WebRTC rather than through the MQTT broker.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Two signaling brokers, one fallback path

EMQX is the primary broker and Mosquitto is the fallback. If the host changes broker before a guest joins, the old invitation code is invalidated and a new broker-prefixed code is issued.

</td>
<td width="50%" valign="top">

### No account wall

Start a temporary session using a code, direct invitation link or QR code. BIRUSH does not require users to register or sign in before collaborating.

</td>
</tr>
</table>

## One session. A complete workspace.

- **File Transfer** — direct peer-to-peer file sharing with binary-safe chunk framing, adaptive sending and SHA-256 integrity verification.
- **Secure Chat** — real-time messages, quoted replies, ephemeral voice notes and live polls.
- **Voice Links** — direct voice calls with independent mute and leave controls.
- **Video Streams** — peer video, camera switching and screen sharing.
- **Shared Clipboard** — synchronized text across connected devices.
- **Studio Canvas** — collaborative drawing with pen, eraser, shapes, flood fill and undo/redo.
- **Chess** — live peer chess with host-authoritative moves and synchronized clocks.

## How a connection works

1. **The host starts a session.** BIRUSH connects to an available MQTT signaling broker.
2. **An invitation is created.** The host shares a broker-prefixed six-digit code, a direct invitation link or a locally generated QR code.
3. **The guest joins.** The code prefix identifies the broker, so the guest does not need a central database lookup to discover it.
4. **The browsers negotiate WebRTC.** MQTT carries the temporary signaling exchange, including the WebRTC offer, answer and ICE candidates.
5. **The peers communicate.** After the WebRTC connection is established, application data and media use the peer connection.

The code contains one broker-identifying letter and six digits. `B` identifies the EMQX primary broker; `M` identifies the Mosquitto fallback. The space used to group the digits is only for readability.

## The architecture, in plain language

| Part | What it does | What it does not do |
|---|---|---|
| **WebRTC** | Carries peer data channels and real-time media between browsers. | It is not a central message or file-storage service. |
| **MQTT over secure WebSockets** | Helps peers rendezvous and exchange connection-negotiation messages. | It does not carry normal chat messages or file contents. |
| **EMQX and Mosquitto** | Provide primary and fallback signaling paths. | They are not BIRUSH content databases. |
| **STUN** | Helps browsers discover network paths for direct connections. | STUN is not a media relay. |
| **Browser memory** | Holds temporary session data and file assembly while the session is active. | It is not a permanent cloud backup. |

## Privacy by design — with honest boundaries

- Chat, files, polls, clipboard updates, canvas operations and chess state use WebRTC data channels.
- Audio and video use WebRTC media streams.
- MQTT is used for connection setup and signaling metadata, not the contents of conversations or files.
- Session content is temporary and held in browser memory rather than a persistent BIRUSH chat or file database.
- Voice-note object URLs are released when cleared or when the session ends.

**Peer-to-peer does not mean infrastructure-free.** Signaling brokers help peers find and connect to each other, and STUN assists with network traversal. WebRTC encrypts its transport, but users should still connect only with people they trust.

## Screenshots

A representative look at the landing page, connected workspace and two workspace tools. This gallery is intentionally selective rather than a screenshot for every feature.

<p align="center"><strong>BIRUSH landing page</strong></p>
<p align="center"><img src="assets/homepage.webp" alt="BIRUSH landing page showing Connect, File Transfer and Enter Code" width="100%" /></p>

<p align="center"><strong>The connected workspace</strong></p>
<p align="center"><img src="assets/workspace.webp" alt="BIRUSH workspace showing its collaboration tools" width="100%" /></p>

<p align="center"><strong>Secure Chat</strong></p>
<p align="center"><img src="assets/secure-chat.webp" alt="BIRUSH Secure Chat showing messages, an ephemeral voice note and a live poll" width="100%" /></p>

<p align="center"><strong>Chess</strong></p>
<p align="center"><img src="assets/chess.webp" alt="BIRUSH Chess interface showing the board, team information and clocks" width="100%" /></p>

## What to know before using BIRUSH

- **A direct connection is not guaranteed on every network.** BIRUSH currently uses public STUN and does not rely on a TURN relay. Strict NAT configurations, corporate firewalls or blocked UDP paths can prevent WebRTC from connecting.
- **Signaling broker availability matters when connecting.** If both available MQTT brokers are unreachable, new peers may not be able to establish a session.
- **The host matters in multi-peer rooms.** The current multi-peer design uses a host-centred topology for shared collaboration state. If the host leaves, the shared session ends.
- **Large file transfers use device memory.** Received chunks are assembled and verified in browser memory before the completed file is handed to the browser's download manager. Available RAM limits very large transfers.
- **Sessions are temporary.** BIRUSH is not a cloud backup service. Save files you want to keep on your own device.

## Get help and help improve BIRUSH

This is the official public support and community repository. The application source code is maintained separately and is not published here.

<div align="center">

<a href="https://github.com/Lohesh-Kumar-K-N/BIRUSH-Support/issues/new?template=bug_report.yml"><img src="https://img.shields.io/badge/REPORT%20A%20BUG-Open%20bug%20form-d9534f?style=for-the-badge&logo=github&logoColor=white" alt="Report a bug" /></a>
<a href="https://github.com/Lohesh-Kumar-K-N/BIRUSH-Support/issues/new?template=feature_request.yml"><img src="https://img.shields.io/badge/REQUEST%20A%20FEATURE-Share%20an%20idea-7c4dff?style=for-the-badge&logo=github&logoColor=white" alt="Request a feature" /></a>
<a href="https://github.com/Lohesh-Kumar-K-N/BIRUSH-Support/discussions"><img src="https://img.shields.io/badge/ASK%20A%20QUESTION-Join%20Discussions-2867b2?style=for-the-badge&logo=github&logoColor=white" alt="Ask a question" /></a>

</div>

- **Bug report:** use the bug form for something that is not working.
- **Feature request:** use the feature form to explain a problem and suggest an improvement.
- **Questions and general feedback:** use GitHub Discussions.
- **Security vulnerability:** do not post it publicly. Follow [SECURITY.md](SECURITY.md) and use private vulnerability reporting.

When reporting a problem, include the steps to reproduce it, what you expected, what happened instead, and your browser and operating system. Never post passwords, private session codes, invitation links, access tokens or personal information.

---

<div align="center">

**BIRUSH — Two Peers. One Rush.**

<a href="https://birush.vercel.app/"><img src="https://img.shields.io/badge/VISIT%20SITE-Launch%20BIRUSH-171923?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Visit site" /></a>

</div>

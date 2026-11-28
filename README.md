<p align="center">
  <img src="logo.png" alt="ChatVoice Logo" width="160">
</p>

<h1 align="center">ChatVoice</h1>

Real-time voice chat for Android, to use while playing Minecraft or any other game. The backend is a Paper plugin that you host yourself. You do not need to join the Minecraft game, and no mod is needed in your launcher.

> **Icon not showing?** After downloading the APK, your file manager may show no icon or a default one. Don't worry: this is a known issue and we plan to fix it soon. For now, install and use the app normally.

## What this is for
ChatVoice is made for players of **"Minecraft Rust Edition"**, the community name for unofficial Rust rewrites such as Horizon. Java voice chat mods (Forge, Fabric) do not run there, and as far as we know it has no official voice chat. Community voice mods may exist; check their server support.

- It is **not a Minecraft mod** and is not designed as a voice mod for Java Edition players. It is a separate Android app.
- The backend is still a **Paper plugin**, so you need a Paper 26.3 server. It cannot be installed on a Rust-hosted server.
- Not affiliated with or approved by Mojang, Microsoft or the Horizon project.

## Check before you download the APK
1. Can your host give you an **extra port**? Without one, ChatVoice will probably not work.
2. Does that port allow **both TCP and UDP**? If the panel does not say, ask the host.
3. Is the server **Paper 26.3** on **Java 25**?
4. Install the plugin, set the ports and check `chatvoice status` (steps below).
5. Then download the APK from **Releases**. The app runs the real UDP test: **CONNECTED** means it works. Later you can use **Connection status > Run connection test**.

`chatvoice status` only shows that the port is open inside the server, not that it is reachable from the internet.

## Preview
These are illustrations with example names and an example IP. The look on your phone may differ.

![Setup preview](preview-setup.png)

![Voice preview](preview-voice.png)

## Full process, step by step

### Server owner (once)
1. Get a Paper 26.3 server with 
2. Upload `ChatVoice-Plugin.jar` to `plugins/` and start the server.
3. Add extra ports in the hosting panel.
4. Put them in `plugins/ChatVoice/config.yml` and restart.
5. Run `chatvoice status` and copy the **TLS SHA-256**.
6. Give your friends the backend IP, Minecraft port, API port and SHA-256 **privately**.

### First person
1. Download `ChatVoice.apk` from **Releases** and install it (allow "Install unknown apps" if asked).
2. Tap **Get started**, allow microphone and notifications, then **Continue**.
3. Choose a username and password.
4. Enter the backend IP, Minecraft port and API port.
5. Compare the certificate with the SHA-256 and tap **It matches**.
6. Wait for **Connected**, then open the main menu.

### Second person (your friend)
1. Install the same APK on their own phone.
2. Repeat the steps above with the **same server details** but a **different username**.

### Become friends (optional)
1. Open **Friends**, enter the other username and tap **Send request**.
2. The other person opens **Friends** and taps **Accept**.

### Start talking
- **Everyone:** both open **Wild Server > Normal** and tap **Join Normal voice**.
- **Private:** one opens **Wild Server > Group**, creates a group with a name and password and invites the other. The other joins with the same name and password. Both open the group and tap **Join group voice**.

Then open your game. Use **Mute**, **Stop voice** or **Exit app** when needed.

## Features

### Voice channels
| Feature | What it does |
|---|---|
| Normal voice | One shared channel. Everyone on your server who joins it hears each other |
| Private group | A separate channel with a name and password. Only its members hear it |
| Invitation-only group | The password is not enough; the owner must also invite the person |

### While you play
| Feature | What it does |
|---|---|
| Background voice | Keep talking and listening while a game is open; a notification stays visible |
| Mute / Unmute | Releases your microphone; you still hear others |
| Stop voice | Leaves the channel |
| Exit app | Leaves voice and closes the app; you stay signed in |
| Reconnect | Tries again automatically after the network drops |

### Friends and groups
| Feature | What it does |
|---|---|
| Friends | Send, accept and remove friend requests; see who is online |
| Group management | Create, join, leave, invite, remove members and delete the group |

### Safety and tools
| Feature | What it does |
|---|---|
| Accounts | Username and password; passwords are stored as Argon2id hashes |
| Encryption | HTTPS/WSS for login and signaling, DTLS 1.2 for voice |
| Devices | See your signed-in devices and sign others out |
| Permissions screen | Microphone, notification and battery settings in one place |
| Connection test | Shows exactly which part of the connection fails |
| Admin commands | Status, users, groups, reload, database check and backup |

## How it works
```
Your phone  <---->  Your Paper server (ChatVoice plugin)  <---->  Friend's phone
             TCP: login, friends, groups, signaling
             UDP: encrypted voice
```
1. The server owner installs the plugin and opens the ports.
2. Each person installs the app and creates an account on that server.
3. The app checks the server over the **TCP** API port and signs in.
4. When you tap **Join**, your voice is recorded, compressed (Opus), encrypted and sent over **UDP**.
5. The server sends it only to the other people in the same channel.
6. Their phones play it, even while they are in a game.

Players do not talk directly phone to phone, so they can be anywhere in the world with internet, as long as the server is running. The plugin does not record audio.

## Requirements
| Part | Requirement |
|---|---|
| Phone | Android 6.0 (API 23) or newer |
| Server | Paper 26.3 with Java 25 |
| Network | Minecraft port, plus a port for the ChatVoice API (TCP) and voice (UDP) |

## Default ports
| Purpose | Default | Protocol | `config.yml` |
|---|---|---|---|
| Minecraft server | `25565` | TCP | not a ChatVoice port |
| ChatVoice API | `8765` | TCP | `api.port` |
| ChatVoice voice | `24454` | UDP | `voice.udp-port` |

**Replace these with the ports of your own server.** Most hosting panels give you different numbers. Do not post your real IP and ports in public screenshots or issues.

## Install the plugin
1. Put `ChatVoice-Plugin.jar` in the server's `plugins/` folder and start the server once.
2. In your hosting panel, add **extra ports** (look for *Ports*, *Network* or *Allocations*).
3. Edit `plugins/ChatVoice/config.yml` and put your own ports here:
```yaml
voice:
  bind-address: "0.0.0.0"
  udp-port: 24454   # your UDP voice port
api:
  bind-address: "0.0.0.0"
  port: 8765        # your TCP API port
```
4. Restart the server and run `chatvoice status` in the console. Check that it shows your ports, and note the **TLS SHA-256**.

If your host gives only one extra port, you can try the same number for both. This works only if the host opens both TCP and UDP on it.

### The normal Minecraft port will not work
Do **not** put your Minecraft port (the main port, often `25565`) in `api.port`. Minecraft is already using it. Add a separate extra port and use it in `config.yml`. The app still asks for the Minecraft port, only to check that the server is reachable.

### What the config settings do
| Setting | What it does |
|---|---|
| `server.address`, `server.port` | Information only; changing them does not change the connection |
| `voice.enabled` | Turns voice on or off |
| `voice.bind-address` | Keep `0.0.0.0` on shared hosting |
| `voice.udp-port` | UDP port that carries the voice |
| `api.enabled` | Needed for the app to connect |
| `api.port` | TCP port for login, groups and signaling |
| `tls.enabled` | Keep `true`. `false` is only for a reverse proxy on the same machine |
| `tls.certificate-file`, `tls.key-file` | Your own certificate; empty means one is generated |
| `websocket.enabled`, `websocket.path` | Live signaling; needed for voice |
| `database.file` | Where accounts, friends and groups are saved |
| `connection.auto-start` | Start ChatVoice when the server starts |
| `security.allow-registration` | Set `false` after your friends register, to block new accounts |
| `limits.max-groups-per-user` | Groups one person can own |
| `limits.max-group-members` | People in one group |
| `limits.max-voice-sessions` | People in voice at the same time |
| `logging.enabled` | `false` shows only warnings and errors |

Leave `audio`, `database.type`, `security.require-authentication` and `security.encryption` unchanged; other values are rejected. Restart the server after editing.

## Configuration examples
File: `plugins/ChatVoice/config.yml`. Restart the server after editing. Keep the indentation (spaces, not tabs).

### 1. Default config
This is what the plugin creates on first start.
```yaml
server:
  address: "example.server.com"
  port: 25565

voice:
  enabled: true
  bind-address: "0.0.0.0"
  udp-port: 24454

api:
  enabled: true
  bind-address: "0.0.0.0"
  port: 8765

tls:
  enabled: true
  certificate-file: ""
  key-file: ""

websocket:
  enabled: true
  path: "/ws"

database:
  type: "sqlite"
  file: "data/chatvoice.db"

connection:
  auto-start: true
  auto-reconnect: true
  verification: true

audio:
  codec: "OPUS"
  sample-rate: 48000
  channels: 1

security:
  require-authentication: true
  encryption: true
  allow-registration: true

limits:
  max-groups-per-user: 20
  max-group-members: 20
  max-voice-sessions: 100

logging:
  enabled: true
```

### 2. Filled-in example (private server)
An imaginary server. **Do not copy these values; use your own.**

| Item | Example value |
|---|---|
| Domain | `play.example.fun` |
| Backend IP | `203.0.113.10` |
| Minecraft port | `25570` |
| Extra port for the API (TCP) | `30001` |
| Extra port for voice (UDP) | `30002` |

```yaml
server:
  address: "play.example.fun"   # CHANGED: your domain (information only)
  port: 25570                   # CHANGED: your Minecraft port

voice:
  enabled: true
  bind-address: "0.0.0.0"
  udp-port: 30002               # CHANGED: your extra UDP port

api:
  enabled: true
  bind-address: "0.0.0.0"
  port: 30001                   # CHANGED: your extra TCP port

tls:
  enabled: true
  certificate-file: ""
  key-file: ""

websocket:
  enabled: true
  path: "/ws"

database:
  type: "sqlite"
  file: "data/chatvoice.db"

connection:
  auto-start: true
  auto-reconnect: true
  verification: true

audio:
  codec: "OPUS"
  sample-rate: 48000
  channels: 1

security:
  require-authentication: true
  encryption: true
  allow-registration: false     # CHANGED: set only AFTER your friends have registered

limits:
  max-groups-per-user: 20
  max-group-members: 20
  max-voice-sessions: 100

logging:
  enabled: true
```

The app user then enters:

| App field | Value |
|---|---|
| Server address | `203.0.113.10` (the backend IP, **not** `play.example.fun`) |
| Minecraft TCP port | `25570` |
| ChatVoice API port | `30001` |

`server.address` and `server.port` are notes for the owner. Writing your domain there does not change how the app connects.

### How to block outsiders
1. Keep `allow-registration: true` while you and your friends create accounts.
2. Change it to `false` and restart the server. Nobody new can register; existing accounts still work.
```yaml
security:
  require-authentication: true
  encryption: true
  allow-registration: false
```
3. To add someone later, set it to `true`, let them register, then set it back to `false`.

**Normal voice is open to every registered account.** If strangers may already have registered, talk in a private group with **Invitation required to join** turned on. Share its password privately.

## Connect from the app
Install `ChatVoice.apk`, allow the microphone, create a username (3-16 letters, digits or `_`) and a password (8 or more characters), then enter:

| Field | What to enter | Example |
|---|---|---|
| Server address | The **numeric backend IP** of your server | `203.0.113.10` |
| Minecraft TCP port | Your server's main port | `25565` |
| ChatVoice API port | Your `api.port` | `8765` |

The UDP voice port is read from the plugin automatically. Compare the certificate shown with `chatvoice status` and tap **It matches** only if they are the same.

### Use the backend IP, not the play address
Do **not** enter the address players type to join, such as `play.example.fun`. Enter the numeric **backend IP** shown next to your ports in the hosting panel.

| Server address field | |
|---|---|
| `203.0.113.10` | Correct |
| `play.example.fun` | Do not use |
| `203.0.113.10:25565` | Wrong: the port has its own field |
| `http://203.0.113.10` | Wrong: no `http://` |

Why: a play address often does not point to the machine or address where your extra ports are open (for example, it may resolve to an IPv6 address). Minecraft can still connect while ChatVoice shows `TCP_UNAVAILABLE`.

`203.0.113.10` is only an example IP and `play.example.fun` only an example name. Use your own server's details.

## Talking
- **Everyone:** Wild Server > Normal > Join.
- **Private:** Wild Server > Group. One person creates a group (name and password); the others join with the same name and password.
- **Friends:** your friend must first register on the same server. Send a request; they tap Accept. Being friends does not start voice; join the same channel.

## Troubleshooting
| Message | Meaning and fix |
|---|---|
| `TCP_UNAVAILABLE` / `Failed to connect` | Server stopped or asleep, wrong address or port. Use the numeric backend IP. |
| `PLUGIN_NOT_FOUND` | Plugin not loaded, or wrong API port. Check the console. |
| `UDP_UNAVAILABLE` | Plugin could not open the UDP port. Check `udp-port`. |
| `UDP_BLOCKED_OR_UNREACHABLE` | Host or firewall does not pass UDP. Use an allocated port. |
| `VOICE_SERVICE_OFFLINE` | Voice disabled or not running. Check config and console. |
| `AUTHENTICATION_FAILED` | Wrong password, or the name is already taken. |
| `No such user` | That person has not registered on this server. |
| Voice stops in background | Set the app's battery use to Unrestricted. |

Free hosting that sleeps will also stop voice chat.

## Still stuck? Ask an AI assistant
Send screenshots of the app's error, your panel's ports page, `config.yml` and the `chatvoice status` output to an AI assistant and ask it to explain what is wrong. **Hide passwords, tokens and account details first, and never share `tls/key.pem`.**

## Admin commands
`/chatvoice [status|reload|users|groups|database|backup|debug]` (permission `chatvoice.admin`)

## Limitations
- Not end-to-end encrypted: the server relays and can access audio. The server owner also controls account data.
- Not WebRTC; no TURN relay.
- No password reset or account deletion screen.
- Echo cancellation depends on the phone; headphones are recommended.
- The APK is a debug build for testing.
- Many features have not been tested on many devices or hosts.
```
# ChatVoice configuration
server:
  # Informational only: what players type into the app.
  address: "rapidlegends443.mcsh.gg"
  port: 25565

voice:
  enabled: true
  bind-address: "0.0.0.0"
  # Public UDP port. Must be opened in your firewall / hosting panel.
  udp-port: 10001

api:
  enabled: true
  bind-address: "0.0.0.0"
  # Public TCP port for HTTPS + WSS. Must be opened too.
  port: 10001

tls:
  # false is accepted ONLY when api.bind-address is a loopback address (TLS reverse proxy on the same machine).
  enabled: true
  # PEM files relative to plugins/ChatVoice. Leave empty to auto-generate a self-signed certificate.
  certificate-file: ""
  key-file: ""

websocket:
  enabled: true
  path: "/ws"

database:
  type: "sqlite"
  file: "data/chatvoice.db"

connection:
  auto-start: true
  # Read by clients from /health.
  auto-reconnect: true
  verification: true

audio:
  codec: "OPUS"
  sample-rate: 48000
  channels: 1

security:
  require-authentication: true
  encryption: true
  allow-registration: true

limits:
  max-groups-per-user: 20
  max-group-members: 20
  max-voice-sessions: 100

logging:
  enabled: true
```

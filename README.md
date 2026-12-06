TopHandler — quick start
=========================

This folder has everything needed to run a call bridge between a Teams
computer and an operator, elsewhere:

  TopHandler.exe                        - the operator app (desktop shell)
  call-bridge-server.zip / .tar.gz       - the bridge server
  teams-call-answerer-extension.zip      - the Chrome/Edge extension for the Teams computer

Three machines are involved:

| Machine | Runs |
|---|---|
| **A server** (VPS or any always-on host) | `call-bridge-server` |
| **The Teams computer** | Chrome/Edge + Teams web + the extension |
| **Your computer** (the operator) | `TopHandler.exe` |

Set these up in this order: **1) server, 2) extension, 3) operator app.**

1. Server
---------
Unzip `call-bridge-server.zip` (Windows) or `.tar.gz` (Linux/macOS) on the machine that
will host it, then run its setup:

- **Windows:** double-click `setup.cmd` (asks for administrator rights).
- **Linux (systemd):** `sudo bash setup.sh`.

Setup installs Node.js/Caddy if missing, creates the two secret tokens, sets up free HTTPS
(Let's Encrypt, no domain required), opens the firewall, and runs the server, HTTPS front
and TURN relay (for camera control) as services that start at boot. It finishes by printing
every address the server answers on (your own domain if you passed `-Domain`/`--domain`, or
an `<ip>.sslip.io` / `<ip>.nip.io` / bare-IP address) and where the two tokens live:

| Token | Used by | Where to find it |
|---|---|---|
| **Access token** (`BRIDGE_TOKEN`) | the extension's side panel | `.env` in the server folder — on Windows, `monitor.bat`; on Linux, `sudo callbridge tokens` |
| **Operator token** (`OPERATOR_TOKEN`) | `TopHandler.exe` | same `.env` file |

Keep both like passwords. Day-to-day server management:

| | Windows | Linux |
|---|---|---|
| Status / live log | `monitor.bat` | `callbridge status` / `callbridge logs` |
| Start / restart | `start.bat` | `sudo callbridge start` / `restart` |
| Uninstall | `uninstall.bat` | `sudo callbridge uninstall` |

Full details, options, and how to host it elsewhere (Docker, Render, Fly.io, etc.) are in
the server package's own `README.md`.

2. Teams computer: the Chrome/Edge extension
---------------------------------------------
On the computer that's actually signed in to Teams and takes the calls:

1. Unzip `teams-call-answerer-extension.zip`.
2. Open `chrome://extensions` (or `edge://extensions`) and turn on **Developer mode**.
3. Click **Load unpacked** and select the unzipped folder.
4. Open Teams in a browser tab (`teams.microsoft.com`, `teams.cloud.microsoft` or
   `teams.live.com` — the desktop Teams app can't load extensions). Allow the microphone
   when asked.
5. Click the extension's toolbar icon on the Teams tab. Its side panel opens — this both
   starts sending "Teams audio" and is where you configure the connection.
6. In the side panel, enter the **Server URL** (`wss://<server-address>/call`) and the
   **Access token** (`BRIDGE_TOKEN` from step 1). The extension connects automatically once
   both are valid.

From then on, every call that rings on this computer also rings in the operator app, and
everything the Teams tab plays (callers, meetings, ringtones, notifications) streams to the
server continuously — this computer itself stays silent while that's happening. See the
extension's own `README.md` for side-panel status meanings and troubleshooting.

3. Operator: TopHandler.exe
-----------------------------
On your own computer:

1. Run `TopHandler.exe`. It lives in the system tray — click the tray icon to open it.
2. The first time it runs, it asks for the Call Bridge server's address instead of showing
   the console. Enter it (same address as step 1), then enter the **Operator token**
   (`OPERATOR_TOKEN`) and connect. Allow the microphone and notifications when asked.
3. "Teams computer linked" confirms the extension is online.

Once connected you can:

- Answer or decline a ring; take over a call an operator is already on ("Live calls");
  mute/unmute, hand a call back to the Teams computer, or end it outright.
- Turn your own camera on/off independently of any call — it attaches to whichever call is
  active automatically ("Take full control (camera)" / "Stop camera").
- Pick a camera quality preset and an optional background effect.
- Watch the "From Teams" and "Your microphone" level meters, always visible, and switch
  between your headset and camera microphone with **Not Headset** / **Use headset**.
- Use **Send audio** to hold your voice from the caller without muting Teams.

The camera and microphone status indicators never depend on being on a call — you can turn
the camera on ahead of time, and it'll send into the call as soon as one connects. The app
reconnects by itself after a network drop or server restart, without losing audio from the
last minute.

To start the app automatically with Windows, right-click the tray icon and use its server
address menu, or set it to launch at sign-in from Windows' own Startup Apps settings.

> **Consent.** This bridges other people's voices through a server. In many places, including
> several US states and the EU, everyone on a call must be told, or must agree, before it's
> recorded or relayed. Check the rules that apply to you and your organization's Teams policy.

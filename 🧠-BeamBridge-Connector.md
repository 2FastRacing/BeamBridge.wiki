# 🧠 BeamBridge Connector (Node.js Application)

This is the **BeamBridge Connector**: a Node.js-based RCON bridge system that allows you to manage **multiple BeamMP servers** from one central UDP RCON interface.

It works in tandem with the `wrapper.js` file inside each BeamMP server directory.

---

## 📦 Step 1: Extract & Setup

Extract the `BeamBridge.zip` **anywhere** on your machine (e.g., `C:\BeamBridgeConnector\`).

After extracting, your structure should look like this:

```
BeamBridgeConnector/
│   bridge.js         # Main connector service
│   config.json       # Configuration file
│   package.json      # Node dependencies
│   ...
```

---

## 📁 Step 2: Install Dependencies

Open a terminal or Command Prompt in the folder you extracted to, then run:

```bash
npm install
```

This will install required packages like `dgram`, `net`, etc.

---

## ⚙️ Step 3: Configure the Bridge

Open `beam-bridge.js`. It looks like this:

```js
{
  "port": 28016,
  "logCommands": true
}
```

| Setting       | Description                                     |
|---------------|-------------------------------------------------|
| `port`        | Port to listen for RCON connections (UDP)       |
| `logCommands` | Log each received command to console (true/false) |

You can change the port and password to suit your setup.  
Just make sure the wrapper scripts use the same port and host (`127.0.0.1`).

---

## 🚀 Step 4: Start the Connector

In your terminal, run:

```bash
node bridge.js
```

If successful, you'll see:

```
[RCON Bridge] Listening for RCON UDP on 28016
```

This means the bridge is ready to receive commands from IceCon or other clients.

---

## 🧩 Step 5: Link Your Servers

Make sure each BeamMP server:

- Has `wrapper.js` configured to connect to this bridge:

```js
const BRIDGE_HOST = '127.0.0.1';
const BRIDGE_PORT = 28016; // Match the bridge config
```

- Is launched using `startServer.bat` or manually with Node.js:

```bash
node wrapper.js
```

Once a server connects, you’ll see:

```
[RCON Bridge] Wrapper connected: ::ffff:127.0.0.1
```

---

## 🧪 Step 6: Test With IceCon

Use [IceCon](https://github.com/BeamMP/IceCon) to connect:

- IP: `127.0.0.1` (or external IP if allowed)
- Port: `28016` (or your chosen port)
- Password: `secret123`

Then try a command:

```
status
ce help
ce say Hello world!
```

---

## 🛑 Auto-Restart? Remote Shutdown?

- ✅ Yes, the `wrapper.js` auto-restarts BeamMP servers if they crash
- 🚫 No, remote shutdown/restart via RCON is **disabled** for safety

---

## 🛠 Troubleshooting

### 🟥 `Socket error: ECONNREFUSED` in wrapper.js?

> The bridge wasn't started before the wrapper tried to connect.

**Fix:**  
Start `bridge.js` first, then launch `startServer.bat`.

---

## 💡 Advanced

- Run the bridge as a **Windows Service** with `nssm` or PM2
- Forward the UDP port if you want to control servers remotely
- Add logging or authentication layers to `bridge.js` if needed

---

## 📜 License

MIT (No-Sell) — You may use and modify freely, but **do not sell** this software.

---
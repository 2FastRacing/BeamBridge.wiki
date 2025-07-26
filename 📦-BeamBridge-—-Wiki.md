```
# 🔗 BeamBridge

**BeamBridge** is a universal RCON bridge for BeamMP servers that allows remote execution of console commands via tools like [IceCon](https://github.com/BeamMP/IceCon). It supports:

- ✅ Multi-server RCON command forwarding  
- 🔁 Auto-restarting BeamMP servers on crash  
- 💬 Real-time command dispatch via Node.js  
- 🧩 Native BeamMP plugin integration  

---

## 📁 Folder Structure

```
BeamBridge/
│   startServer.bat        # Starts BeamMP server with wrapper
│   wrapper.js             # Node.js wrapper that connects to RCON bridge
│
└───Resources
    └───Server
        └───BeamBridge-Server
            ├── json.lua
            └── main.lua
```

---

## 🚀 Installation & Setup

### 🧱 Prerequisites

- [Node.js](https://nodejs.org/) installed  
- BeamMP server already set up  
- Optional: [IceCon](https://github.com/BeamMP/IceCon) for remote command access  

---

### 1. Extract Files

Extract the contents of `BeamBridge.zip` into your BeamMP server directory (e.g. `D:\BeamMP\MyServer\`).

---

### 2. Enable the Plugin

Edit your `ServerConfig.toml` or `Config.toml`:

```toml
[Plugins]
"BeamBridge-Server" = true
```

---

### 3. Configure `wrapper.js`

Open `wrapper.js` and modify the top variables:

```js
const BRIDGE_HOST = '127.0.0.1';       // IP of the central bridge service
const BRIDGE_PORT = 29282;            // Port the bridge service listens on
const SERVER_NAME = 'Development01';  // Used in console log output
```

Each BeamMP server should use a unique `SERVER_NAME`.

---

### 4. Launch the Server

Use the included batch file:

```bash
startServer.bat
```

This will:  
- Start the Node.js wrapper  
- Launch BeamMP  
- Automatically restart if it crashes  

---

## 💻 Using IceCon with BeamBridge

1. Open [IceCon](https://github.com/BeamMP/IceCon)  
2. Connect to the RCON bridge host and port (default `127.0.0.1:28016`)  
3. Enter your configured password (e.g. `"secret123"`)  

### ✅ Example Commands:

```
status
ce help
ce say Hello from IceCon!
```

---

## ⚙️ Customization

### 🔐 Change RCON Password

If using the Lua JSON-based version, edit `main.lua`:

```lua
if password ~= "secret123" then
```

If using socket mode via wrapper, the bridge service handles authentication.

---

### 🌐 Change Port

Edit both the `wrapper.js` and bridge service config to use a different port:

```js
const BRIDGE_PORT = 29282;
```

### 🖥 Change Server Name (for logging)

In `wrapper.js`:

```js
const SERVER_NAME = 'MyAwesomeServer';
```

---

## 🔄 Auto-Restart Behavior

- The wrapper auto-restarts BeamMP if it crashes or is closed.  
- Remote shutdown/restart via RCON is intentionally **disabled for safety**.  

---

## 🛠 Troubleshooting

### ❌ `Socket error: ECONNREFUSED`

> The wrapper is trying to connect before the bridge is ready.

**Solution:**  
Start the RCON bridge before running `startServer.bat`.

---

### ⚠️ IceCon connected, but no output?

> Some BeamMP commands don’t return visible output via RCON.

Try commands like:

```
status
ce say Hello!
```

---

## 📜 License

**MIT with Non-Commercial Restriction**  
You are free to use and modify BeamBridge, but **you may not sell it**.

---

> 💡 Tip: You can run multiple servers using multiple copies of `wrapper.js` — each with its own name, port, and directory.
```

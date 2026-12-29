# SSH Workspace & SFTP Commander

The **SSH** workspace (`/ssh` in the left sidebar) is a full browser-based SSH client, dual-pane SFTP file manager, and inline text editor — no external terminal or WinSCP client required.

![SSH Workspace — Host Candidates & Multi-Tab Connect](../img/ssh-terminal.png)

---

## 1. Hosts Sidebar & Multi-Tab Sessions

- **Auto-Discovered SSH Candidates (Paginated):** Automatically lists every discovered device with TCP port `22` (`ssh`) open, alongside any host with saved SSH credentials (even on custom ports), with backend search and pagination (`10` hosts per page) for large networks.
- **Custom Host Quick-Connect:** Enter any IP address and custom port at the top of the Hosts panel to open a tab immediately.
- **Hide / Show Hosts:** Click **Hide Hosts** in the header to reclaim horizontal space when working in Side Split or WinSCP layout; the terminal automatically refits via `ResizeObserver`.
- **Device Details Deep-Link:** Clicking the **Terminal (`>_`)** icon on any device's Open Ports card navigates directly to `/ssh` with that host pre-selected in a new tab.
- **Multi-Tab Concurrency:** Open multiple independent tabs (even multiple sessions to the same host), each with its own live status dot (`Connected`, `Connecting`, `Disconnected`), live elapsed uptime timer (`MM:SS` / `H:MM:SS`), inline **Reconnect** button after disconnect, copy screen text, clear, font zoom (`A-` / `A+`), and disconnect controls.
- **Light & Dark Terminal Themes:** In light mode the terminal uses a crisp white background (`#ffffff`) with high-contrast ANSI colors, switching live with the app theme toggle.
- **Terminal Right-Click Menu & Quick Commands:** Right-click inside the terminal for **Copy Selection**, **Paste**, **Clear Terminal**, **Save Selection as Command**, and a **Quick Commands ▸** fan-out submenu featuring **100 alphabetically sorted built-in commands** (Linux, Raspberry Pi, OpenWrt, Docker, Networking, Systemd) plus user-saved custom snippets with live substring search. Selecting a command inserts it into the prompt without executing so you can edit flags or arguments before pressing Enter.

![Terminal Right-Click Menu with Quick Commands Fan-Out](../img/ssh-context-menu.png)

---

## 2. Authentication, SSH Keys Vault & Security

### Password & SSH Key / Certificate Auth
- **Password:** Standard username + password authentication.
- **SSH Key:** Supports **Ed25519**, **RSA**, and **ECDSA** PEM/OpenSSH private keys, optional passphrases, and optional **OpenSSH `*-cert.pub` certificates**.
- **SSH Keys Vault:** Click **SSH Keys** in the header to store reusable keys (paste or load from file). Keys are listed by name, type, and SHA-256 fingerprint — raw private keys and passphrases are never returned to the browser.

![SSH Keys Encrypted Vault Modal](../img/ssh-keys-modal.png)

### Opt-In Encrypted Credential Saving
- Enable **Save credentials (encrypted)** before connecting to save the host's username and password (or key reference) for future sessions.
- Saved credentials pre-fill the tab connect form so reconnecting is one click. Hover any saved host in the left sidebar and click the trash icon to forget its saved credentials.
- **Encryption at Rest:** Passwords, private keys, and passphrases are **Fernet-encrypted** in DuckDB (`ssh_keys` and `ssh_profiles` tables) using a key derived from `/data/.secret_key` and decrypted server-side only when opening a session.

> [!NOTE]
> Rotating or deleting `/data/.secret_key` invalidates previously encrypted SSH credentials; simply re-enter them in `/ssh`.

### Host-Key Verification (TOFU) & Keepalive
- **Trust-On-First-Use (TOFU):** On first connection to a host, IPLoom displays the server's **SHA-256 host key fingerprint** and saves it to `/data/ssh_known_hosts` only after you click **Trust & Connect**. If a previously trusted host's key changes, IPLoom blocks the connection with a MITM mismatch warning until explicitly approved.
- **Session Keepalive & Live PTY Resize:** Each session sends 30-second SSH transport keepalives (preventing silent drops behind NAT/proxies) and syncs terminal dimensions (`cols × rows`) to the remote PTY whenever you resize panes or switch layouts.

---

## 3. WinSCP-Style Layout Presets & Resizable Splitters

Once connected, use the layout switcher in the session toolbar to rearrange the workspace without disconnecting or losing terminal state (saved in `localStorage`):

| Preset | Arrangement | Best For |
|---|---|---|
| **Side Split** *(Default)* | **Left:** Terminal · **Right (stacked):** Target Remote Files (top) + Local Files (bottom) | Running commands alongside file transfers |
| **WinSCP Split** | **Top (dual pane):** Local Files (left) + Target Remote Files (right) · **Bottom:** Full-width Terminal | Heavy dual-pane file browsing + quick shell |
| **Terminal Only** | Full-width `xterm.js` terminal | Pure CLI administration |
| **Files Only** | Full-width dual-pane Local + Target file commander (terminal stays alive in background) | Dedicated SFTP file management |

- **Drag-to-Resize Splitters:** Drag the divider between Terminal and Files (or between Target and Local) to customize pane ratios (`20%–80%`, persisted in `localStorage`). Double-click any splitter to reset to `50/50`.

![Connected SSH Session — Side Split with Target SFTP and Local Files](../img/ssh-workspace-connected.png)

---

## 4. Dual-Pane SFTP File Manager

SFTP reuses the active authenticated SSH session (no second login, strict per-user session ownership, 64 KB streamed transfers for Raspberry Pi memory efficiency):

### Target (Remote) Pane
- **Navigation:** Clickable breadcrumb trail, **Jump-to-Path** edit bar with live folder autocomplete (`↑`/`↓` + `Tab` completion), **Up (`..`)**, **Home (`~`)**, **Show/Hide Dotfiles**, and **Refresh**.
- **Per-Host Directory Memory:** Automatically remembers the last opened Target directory per host (`ip:port`) in `localStorage` and restores it on reconnect (falling back to home if the directory was removed).
- **Filter, Sort & Right-Click Menu:** Live filename filter bar, click-to-sort by **Name** or **Size**, symlink indicators, and full right-click context menus on files, folders, and empty space.
- **File Operations:**
  - **Upload (`↑`)** via file picker, drag-and-drop onto the Target pane, single-file send, or confirmed recursive folder upload from the Local pane (100 MB cap per file).
  - **Download (`↓`)** to browser downloads — or directly into your open Local PC folder when using the File System Access API.
  - **New File**, **New Folder**, **Rename**, **Permissions (`chmod`)** with `644`/`755`/`600` quick presets, **Copy Path**, and **Delete** (guarded by confirmation modal; protects non-empty directories).

### Local (Client PC) Pane
- On Chromium browsers (`localhost` or HTTPS), click **Open Local Folder** (File System Access API) to browse a folder on your PC, upload individual files or all contents of the current folder (recursively creating remote subdirectories after a confirmation prompt showing file count, subfolders, total size, and destination path), and save downloaded Target files directly into that local folder.
- **Per-Host Local Folder Memory:** Persists the last opened local folder handle and navigated subpath per host (`ip:port`) in browser `IndexedDB` — auto-reopening when permission is still granted, or offering a one-click **Reopen `<folder>`** button after page reload.
- On browsers/origins without File System Access API support, the Local pane falls back cleanly to folder selection (`webkitdirectory`) and drag-and-drop uploads.

---

## 5. Inline Syntax-Highlighted File Editor

Double-click any remote text file (or click its **Edit** icon) — or create one with **New File** — to open the built-in modal editor:

- **Syntax Highlighting:** Automatic zero-dependency highlighting for `.json`, `.yaml`/`.yml`, `.sh`, `.py`, `.conf`/`.ini`/`.env`, `.js`/`.ts`, `.sql`, `.css`, and `Dockerfile` (toggleable to plain text; auto-disabled above 120 KB for smoothness).
- **Line Numbers & Navigation:** Synced line-number gutter, **Find (`Ctrl+F`)** with match count, **Go to Line**, **Word Wrap** toggle, **Tab** indentation, and **`Ctrl+S`** to save directly back over SFTP.
- **Safety Guards:** Detects binary files (NUL-byte probe) and enforces a 2 MB text-edit cap (pointing to Download instead), plus an inline unsaved-changes discard warning if you close while dirty.

![Inline Syntax-Highlighted Remote File Editor](../img/ssh-file-editor.png)

---

## 6. VNC & RDP Remote Access

The hosts sidebar merges **SSH**, **VNC**, and **RDP** into one unified host list with inline protocol chips (`SSH` / `VNC` / `RDP`) and a protocol selector on the custom host form — no extra container dependencies or Raspberry Pi memory bloat.

### In-Browser VNC (`@novnc/novnc`)
- **Auto-Discovery:** Lists devices with TCP ports `5900–5909` or services matching `vnc` / `rfb`, plus any custom host with saved VNC credentials.
- **Direct WS↔TCP Relay:** Connects through `/api/v1/remote/ws/vnc` (validated with `verify_ws_token()`, closing unauthorized or invalid-IP sockets with `1008`, with `TCP_NODELAY` enabled for low-latency input).
- **Optional VNC-over-SSH Tunnel:** When a matching saved `ssh_profiles` entry exists for the host, enable **Tunnel via SSH** to forward traffic over a Paramiko `direct-tcpip` channel to `127.0.0.1:<vnc_port>` (reusing saved SSH password or key credentials). Open the host in the **SSH** tab once first to trust its host key.
- **Shared Encrypted Credentials:** Opt in to **Save credentials (shared, encrypted)** when authenticating. For OS/PAM-auth VNC servers (e.g., macOS Screen Sharing, TigerVNC PAM), an optional **Use saved SSH password** button appears when the matching SSH profile uses password auth.
- **Viewer Controls:** Live status dot (plus an **SSH Tunnel** lock badge when tunneled), **HQ / Fast** quality-compression toggle, **Paste** text helper (`clipboardPasteFrom`), **Fit** scaling toggle, **Ctrl+Alt+Del**, **Fullscreen**, and **Disconnect / Reconnect**.

![VNC Viewer — In-Browser Remote Desktop Tab](../img/ssh-vnc-viewer.png)

### Native RDP Launcher (`.rdp` Download & `rdp://`)
- **Auto-Discovery:** Lists devices with TCP port `3389` or services matching `ms-wbt-server` / `rdp`, plus any custom host with saved RDP credentials.
- **Saved Shared Credentials:** Store optional **Username**, **Domain**, and **Password** (Fernet-encrypted in `remote_profiles`). Passwords are **never** embedded in `.rdp` files or `rdp://` URIs.
- **Download `.rdp`:** Generates a standard `.rdp` file (`full address`, `username`, `smart sizing`, clipboard redirection, `prompt for credentials:i:1`) — works out of the box on Windows `mstsc.exe`.
- **Open in App (`rdp://`):** Launches native clients directly where registered (macOS/iOS/Android Windows App, Linux Remmina).
- **Copy Password:** When a password is saved or entered, click **Copy** to copy it to the clipboard before launching.

![RDP Connect Modal — .rdp Download & rdp:// Launch](../img/ssh-rdp-modal.png)

> [!NOTE]
> Stock Windows 10/11 does not register the `rdp://` protocol handler by default. Use **Download `.rdp`** for zero-setup launch with `mstsc.exe`.

# Give the agent its own Mac: Tart VM + VNC

One line: a macOS virtual machine (Tart) runs the desktop app the agent needs (here: WeChat),
and the agent drives it over VNC through a small MCP server — screenshot, click, type, paste,
scroll. It never touches your own mouse and doesn't need a browser in between.

This is a write-up, not a packaged skill. It covers the setup, the tool surface, the guards,
and the operating notes that took a weekend of trial and error. Use it as a prompt: paste the
relevant sections into your agent's instructions, or hand the whole file to it before it builds
its own version.

> **Warning:** automating a personal messaging account can break that app's terms and get the
> account limited. Keep every outgoing message human-confirmed, keep volume low, and don't use
> this for bulk outreach. What it's good at is the tedious, local stuff: reading profile cards,
> fixing remarks, applying tags.

## Why a VM and plain VNC

- **No fight over the mouse.** On your own Mac, computer use and you share one cursor. In a VM
  the agent has its own screen; you watch from a read-only viewer.
- **VNC directly beats VNC-in-a-browser.** I measured both on the same VM and the same 20
  read-only tasks (find a contact, read their ID):

  | | VNC direct (vncdotool) | Browser + noVNC |
  |---|---|---|
  | Screenshot | median 0.03 s (incremental) | 0.29 s |
  | Screenshot resolution | full native pixels | ~60% |
  | Click → visible change | median 0.12 s | median 0.45 s, worst 1.27 s |
  | Scroll one page | instant | ~100 s with native wheel events |
  | Tasks read correctly in the end | 19/20 | 19/20 |
  | Read correctly 0.8 s after the click | 19/20 | 7/20 |
  | Median time per task | 12.8 s | 15.2 s |

  Same final accuracy; the browser path is slower, lags, and gives blurrier screenshots. So the
  agent drives over direct VNC, and the human watches through noVNC with `view_only=true`.

## Architecture

```
Host Mac
├── Tart VM (macOS, 4 cores / 8 GB)
│   ├── the app (WeChat), with its own local data
│   └── Screen Sharing on :5900  (VNC, macOS account auth / ARD)
├── vnc-desktop MCP server (Python, stdio)
│   ├── one VNC connection per target, auto-reconnect
│   ├── guards (below)
│   ├── action log  ~/.local/share/vnc-desktop/actions.jsonl
│   └── targets     ~/.config/vnc-desktop/targets.json   (not in git)
└── noVNC + websockify, view_only  →  the human watches here
```

The same server can target any Mac with Screen Sharing on; change the host in `targets.json`.

## Setup

```bash
# 1. Tart and a base image
brew install cirruslabs/cli/tart            # or download the release and check the signature
tart clone ghcr.io/cirruslabs/macos-tahoe-base:latest agent-vm
tart set agent-vm --cpu 4 --memory 8192

# 2. Run headless with VNC
tart run agent-vm --vnc --no-graphics &
tart ip agent-vm                            # usually 192.168.64.x

# 3. Inside the VM: enable Screen Sharing, install the app, sign in.
tart exec agent-vm open /Applications/WeChat.app

# 4. Python side
python3 -m venv ~/.local/share/vnc-desktop/venv
~/.local/share/vnc-desktop/venv/bin/pip install vncdotool mcp pillow
```

The server code isn't in this repo; the tool table and guards below are the spec. An agent can
build it from them in one session (mine is ~500 lines of Python on vncdotool + the `mcp` SDK).
Register it with `claude mcp add --scope user vnc-desktop -- <venv>/bin/python <server.py>`.

`tart exec` runs commands inside the VM without the network. It is the easiest way to set the
VM clipboard, move files in, or take a second screenshot to cross-check VNC.

## The tools

| Tool | Does | Default permission |
|---|---|---|
| `targets` | List targets, connected or not, in use or not | allowed |
| `screenshot` | Full screen or a region, returned as an image scaled to 1200 wide; a region keeps native pixels for small text | allowed |
| `click` / `drag` / `scroll` | Coordinates are in the last screenshot's size; the server converts | VM: allowed. Real Mac: ask every time |
| `key` | Keys and combos (`cmd-v`, `esc`, `tab`) | same |
| `type_text` | ASCII only | same |
| `paste_text` | Chinese and long text: put it on the target's clipboard (`tart exec … pbcopy` or `ssh … pbcopy`), then `cmd-v` | same |
| `send_confirmed` | The **only** way to press Enter in a messaging target; takes "to whom, what"; a confirm dialog every time | ask every time |
| `click_confirmed` | Buttons with outside effect (Send, Like, Comment); takes a sentence on what the click will do; confirm every time | ask every time |

Server instructions (the part the model reads on every session):

```
Drive a whole Mac desktop over VNC (a Tart VM or a Mac with Screen Sharing on).
Take a screenshot first; coordinates always refer to the size of the most recent screenshot.
Use paste_text for Chinese and long text. If an action is refused, tell the user the reason
as given; do not work around it. In a messaging target you cannot send messages yourself;
only send_confirmed can. For web pages, use the browser tool, not this.
```

## Guards (in the tool, not in the prompt)

1. **Someone is using it → stop.** Before every action, read the target's input idle time
   (`ioreg -c IOHIDSystem`, `HIDIdleTime`). If a human touched keyboard or mouse in the last
   60 s, refuse with "someone is using it". Screenshots are never blocked. The agent's own VNC
   input also resets the idle timer, so the server remembers its own last action and subtracts it.
2. **No Enter in a messaging target.** For targets marked `wechat: true`, `key` and `type_text`
   refuse `enter`, `return`, `cmd-enter` and newlines. `paste_text` pastes but never sends.
3. **One agent per target.** A file lock; another session gets "who holds it, since when".
4. **Read-only mode for cron.** `VNC_DESKTOP_MODE=readonly`: screenshot, click, scroll,
   `esc`/`cmd-w` only. No typing, no pasting, no sending.
5. **Action log.** One line per action: time, session, target, tool, coordinates. Typed text is
   logged as length + first 10 characters only. Screenshots are not stored by default.

Known hole: a click on the app's own Send button also sends. The tool can't tell which button it
is, so the rule "never click Send, use `click_confirmed`" stays in the prompt as well.

## Operating notes (paste these into the agent's instructions)

**Before starting**
- Maximize the window first. More on one screen means fewer screenshots and scrolls. Auto-hide
  the Dock, then `Window → Fill`. Check with
  `osascript -e 'tell application "System Events" to tell process "WeChat" to get {position, size} of window 1'`.
- If a screenshot looks stale, take one with `tart exec <vm> screencapture -x` and compare.
  Same picture means the click didn't land, not that the screenshot is stuck.

**Keyboard**
- Hold each key ~0.05 s between press and release. Without it, macOS Screen Sharing drops keys.
- Command is `super` in vncdotool, not `meta`.
- Chinese and long text go through the clipboard. Use `env LANG=en_US.UTF-8 pbcopy` inside the
  VM, or you get mojibake.
- Fill the clipboard **before** focusing an input. Writing the clipboard while a field is in
  edit mode makes it lose focus and drop the edit.
- Don't type character by character as a fallback. A Chinese IME in the VM eats spaces and
  holds letters in its candidate box.
- Finish one edit on one VNC connection. A new connection unfocuses the field and the edit is lost.

**Mouse and scrolling**
- One wheel notch is tiny (~1 px in a long list). Scroll slowly: 200–300 notches, pause 1.2 s.
  Fast bursts trigger macOS acceleration and skip rows.
- "Scrolled to top" may not be the top. Confirm the first row with a screenshot.
- Before clicking by window-relative coordinates, confirm which window is in front. A click meant
  for a dialog that never opened landed on the main window's close button.
- Move the mouse out of the area you are about to read. Hover adds text and breaks OCR.

**WeChat-specific**
- Search box: click it, `cmd-a`, `delete`, then paste. Pasting the same text again does not
  re-run the search.
- Don't click a name in search results: that opens the chat and marks messages as read. In the
  Contacts tab, single-click a name in the left column to see only the profile card.
- In Manage Contacts, clicking a row selects it and shows Edit Permissions / Tag / **Delete**.
  Delete sits ~47 px right of Tag. Refuse any click in that corner in code, not just in the prompt.
- To tag: search by the contact's ID (unique, immune to OCR typos) → select → Tag → paste the tag
  name → pick or create → `esc` ("Modified" = saved) → search again and read it back.
- OCR on a whole Chinese table misreads names. Recognize column by column, and crop a native-size
  region when a field must be exact (IDs mix up `l` and `i`).

**Messages**
- Never press Enter in a chat and never click Send. Every message goes through `send_confirmed`,
  and a human approves each one.

## Pitfalls from setup

- **Routing.** After each VM boot, a VPN/exit-node client on the host may add a route for the VM
  subnet via the Wi-Fi interface. Then host → VM and VM → internet both fail. Delete that route
  and point the subnet at `bridge100`.
- **Default password.** On recent macOS the base image's admin password can't be changed without
  unlocking the secure token. Keep the VM reachable only from the host instead.
- **App version gates.** A fresh QR login on some older WeChat builds is refused ("version too
  old"); a newer build works.
- **One desktop session per account.** Signing in inside the VM signs out the host's copy.
- **Disconnect banner.** Each VNC disconnect pops "Viewer has disconnected" in the top right; it
  covers that corner in screenshots.

## Recording a demo

Open a second VNC connection that saves a frame every 0.5 s, then stitch to a 30 fps video
(15× speed). The frames contain contacts: crop the menu bar, blur names, remarks, tags and the
search box, and cut any segment where a full list is on screen before sharing.

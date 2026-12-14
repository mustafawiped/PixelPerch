# A lock that lets agents keep working

## Why

The owner leaves AI agents running that see the screen and click and type
(computer use). Windows' own lock (Win+L) stops those: a locked desktop gives
no screenshots and takes no input. The owner wants to step away and stop
anyone at the PC from using it, while the agents go on.

## Goals

- A button locks. From then on, input from the real keyboard and mouse does
  nothing; input that programs send (agents) works as before.
- When someone touches the real keyboard or mouse, a full-screen page opens on
  every screen, for a moment, where only a password can be typed.
- Its own password, not the notes' one.
- 3 tries, then waits that grow: 3 min, then 5, then 10 (more below).
- When nobody touches anything for a while, the page goes away and the agents
  see the desktop again.

## Non-goals

- Hiding the screen while the page is away: the desktop stays visible.
- Locking other users or remote sessions.

## Anti-goals

- An agent stopped or confused because of the lock while nobody is at the PC.
- The owner shut out of their own PC with no way back.
- Input from the real keyboard reaching any app while locked.

## Approaches

1. **Low-level hooks that drop real input (chosen).** `WH_KEYBOARD_LL` and
   `WH_MOUSE_LL`, each on a thread of its own as `window/keyhook.rs` already
   does for the keyboard. Events with `LLKHF_INJECTED` / `LLMHF_INJECTED` pass;
   others are dropped (or sent to the lock page). No administrator needed.
2. `BlockInput`. Rejected: needs administrator and blocks agents' input too.
3. Windows' lock with a policy change. Rejected: agents can't see a locked
   desktop, which is the point.

The page is full screen, as the owner chose: the person at the PC sees
nothing behind it. While it is shown, an agent's screenshots show it too, so
it stays only briefly.

## Design

**Locking.** A "Lock for agents" tile in Quick Controls, a line in the dock's
and the tray icon's right-click menus, and an optional hotkey
(`[lock] hotkey`, off by default). The first time, the island asks for a new
password twice (masked fields, as in Notes) before locking.

**While locked.**
- Real keys and mouse buttons, wheel and moves are dropped; injected ones pass.
- A real key or click (not a mere small mouse move: a few pixels of jitter
  are ignored) opens the page.
- The island and dock keep working for agents; nothing of ours closes or moves
  other windows.

**The page.** A topmost window over every screen with the time, one masked
password field and, while waiting, "Try again in 2:41". Real keys go only to
it; Win, Alt+Tab, Alt+Esc, Ctrl+Esc and Alt+F4 are dropped. After 15 s
without real input it hides, gives the foreground back to the window that had
it, and agents carry on. The right password ends the lock.

**Tries.** 3 free tries per round. After each wrong round a wait: 3 min, 5 min,
10 min, then 30 min, then 1 hour for every further round (the owner named
3/5/10; the rest is our proposal, like an iPhone's). Kept in `data\lock-tries.json`
so a restart of the app doesn't reset it; a right password clears it. A clock
set back never makes a wait longer than 1 hour.

**The password.** Never stored: `data\lock.json` holds a PBKDF2-SHA256 hash
(random salt, 600 000 iterations) through `kept.rs`, checked on a
`net::spawn` thread. Uses the notes vault's derivation (`notes/vault.rs`), so
it is built after the notes work. Change it in Settings, which asks for the
old one.

**The way back.** Nothing can block Ctrl+Alt+Del or Win+L: Windows handles
them itself. That is also the owner's way out if the password is forgotten:
Ctrl+Alt+Del, sign out or restart, then Windows' own sign-in. The lock is not
remembered across a restart of PixelPerch. So no reset codes are needed.

**Honest limits** (to say in Settings and the README): someone can still press
Ctrl+Alt+Del, Win+L or the power button, which stops the agents but gets them
into nothing; Windows drops a low-level hook whose answer is late, so the hook
threads do nothing slow; programs run as administrator may not see their
input filtered for them, which matters only to the agent.

## Left to the builder

- Layout and wording of the page and the setup, translations (Turkish first).
- Where exactly the tile, menu lines and hotkey are wired.
- Tests: the wait schedule, injected vs real decisions, jitter threshold,
  which keys are dropped on the page, `picture_` tests of the page and setup.

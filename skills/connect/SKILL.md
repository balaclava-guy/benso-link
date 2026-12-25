---
name: connect
description: Connects this Mac to Benso, the desk pet, or finds out why he is quiet. Use when the user asks to connect, reconnect or check Benso.
---

1. Run `"${CLAUDE_PLUGIN_ROOT}/mac/benso" check` and read what it says about the pet.
2. If the pet is not reachable, tell the user to check that Benso is plugged in and that this Mac is on the same Wi-Fi. Stop there.
3. If this computer is not connected, tell the user: a window with a number is about to open, and Benso will hold up a sign with a number too. If they match, click "Same number" and hold the green button on him. Then run `"${CLAUDE_PLUGIN_ROOT}/mac/benso" connect`, allowing three minutes. Never answer the window for them.
4. Say in one sentence how it went. Do not mention paths or commands.

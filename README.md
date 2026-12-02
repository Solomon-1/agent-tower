# Agent Tower

Elisha's Agent Tower as a home-screen app. Open https://solomon-1.github.io/agent-tower/ and sign in with Google.

- `index.html`, `loader.js`: sign-in and loading.
- `shim.js`: answers the tower's Drive, Gmail and Calendar calls with Google's APIs, using your own sign-in.
- `site.bin`: the tower build, sealed. The key to open it is only in your Google Drive, so this public repo holds no readable personal data.
- `site.json`: which build is current.
- `signal.html`: Signal Desk, fast blind picks (tap, swipe, or hands-free voice) that train the agent engine. Reads asks from Drive Agent Tower/Evolution Lab/asks and writes answers to Evolution Lab/signals. Open https://solomon-1.github.io/agent-tower/signal.html.

- `pair.html`: Which First, tap the higher-priority of two open tickets; deterministic Elo ratings go to Drive Agent Tower/Signal Training/pairs and nudge the Google Tasks top 5. Open https://solomon-1.github.io/agent-tower/pair.html.
- `sort.html`: Ticket Sort, swipe open tickets left (noise, moved to Tickets/Archive, restorable), right (signal) or up (already done). Labels and the rules learned from them go to Drive Agent Tower/Signal Training (contract in its README.md). Open https://solomon-1.github.io/agent-tower/sort.html.

The Agent Tower UI thread publishes new builds here. Do not edit `site.bin` by hand.

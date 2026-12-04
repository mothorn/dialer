# Dialer

Dialer is a voice intercom for your own network. Everyone who opens the page gets a 4-digit number, and you dial someone's number to talk. The audio goes straight between the browsers; the server only serves the page and introduces the two sides. Calls can grow past two people, since anyone in a call can add someone else.

## The hard parts

- Getting audio through routers. A direct connection works between most home networks but often fails from school or mobile networks, so the server runs its own relay and finds its public address by itself when it starts.
- Browser rules. Browsers block sound until you click the page and only allow the microphone on secure pages, so the page checks both as soon as it loads and says what to do.
- Keeping numbers stable. Your number survives reloads, server restarts and short Wi-Fi drops, and a number nobody uses for a month is freed.

## Running it

You need Node.js.

```bash
npm install
node server.js
```

It prints one address for this computer and one for other devices on the same Wi-Fi. Put three sounds in `sounds/`: `call.mp3`, `join.mp3` and `leave.mp3`. Other devices need a secure page for the microphone, and the startup message explains how. To take calls from outside your network, put the page behind HTTPS and forward UDP port 3478 and UDP ports 49160 to 49200 on your router to this computer.

## Limits

- Everyone sends their audio to everyone else, so three or four people sound fine and six or more get rough.
- There are no accounts. Anyone who can open the page can call anyone, so limit who can reach it before putting it on the internet.

## The code

Everything is in one file, `server.js`, with the web page inside it. It uses `socket.io` to connect callers and `node-turn` for the relay, with no build step.

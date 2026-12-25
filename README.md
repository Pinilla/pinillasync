# pinillasync

Play a YouTube video for two people at the same moment. Open the page, paste a link, and press play. Play, pause, seek and skip apply to everyone in the room. Videos added while one plays wait in a shared queue, and the next one starts for everyone when the current one ends.

There is one room and no login. Anyone with the URL can join and control playback.

## Set it up with Claude

Install [Claude Code](https://claude.com/claude-code), open it in an empty folder, and paste this prompt. On Windows, run Claude Code inside WSL.

```text
Set up pinillasync from https://github.com/Pinilla/pinillasync on this computer for me.
Read its README first. Ask me when a step needs a choice, and ask before you
install system software, change the firewall or use sudo.

1. Check that git and Node 24 or later are installed. If not, help me install them. Clone the repo.
2. Run `npm install`, then `npm test`. Stop and tell me if a test fails.
3. Start the app with `npm start`.
4. Check that http://127.0.0.1:3200 answers, and have me open it. Set PORT if something else uses 3200.
5. Ask how I want to open it, and set up only that:
   - Only on this computer. This already works.
   - From other devices on my home network. Set HOST=0.0.0.0, allow the port in the firewall for the local network only, and give me the address to open.
   - From anywhere. Keep HOST=127.0.0.1 and put a reverse proxy with HTTPS in front, on a domain I own. deploy/ has an example systemd unit and nginx block. Replace the example.com names, the certificate paths and the path to Node.
6. Ask if it should start when the computer starts, and set that up if I say yes.
7. Finish by telling me the address, how to stop, start and update it, and what to back up.

Things to know:
- There is no login. Anyone who can open the address can control playback, so tell me this before I pick how to open it.
- If I put it on the internet, set SYNC_ORIGINS to its https address, and make sure the proxy passes WebSocket connections.
- What to back up: nothing that matters. The `data` folder only holds the current queue.
```

## How the sync works

The server keeps the room state: the current video, whether it's playing, and its position at a server timestamp. Each browser measures its clock offset to the server from the fastest of its recent pings. It works out where the video should be and checks its player four times a second. A median drift over 50 ms changes the playback rate to 0.95 or 1.05 until it's back under 20 ms. A drift over 0.5 s makes it seek. If YouTube refuses those rates, it seeks at 0.2 s instead.

Things the app can't fix:

- Bluetooth headphones add their own delay, often 100 to 300 ms.
- Browsers block sound until you click the page, which is why the page asks you to join first.
- YouTube ads play separately for each person. Whoever gets one falls behind and catches up by seeking afterwards.
- Some videos, mostly label music videos, don't allow playing on other sites. The app shows a message and skips them.

## Running it

Node 24 or later runs the TypeScript directly, with no build step.

```sh
npm install
npm test
npm start          # http://127.0.0.1:3200
```

`npm install` also turns on a pre-commit hook, `.githooks/pre-commit`. It runs `npm run format`, stages the fixes in files you staged in full, and stops the commit if `npm run check-format` still fails.

| Variable | Default | Meaning |
|---|---|---|
| `HOST` | `127.0.0.1` | Address to listen on |
| `PORT` | `3200` | Port to listen on |
| `SYNC_DATA` | `./data` | Folder for `state.json`, which keeps the queue across restarts |
| `SYNC_ORIGINS` | empty | Comma-separated page origins allowed to open the WebSocket. Empty allows any |

`deploy/` has an example systemd unit, nginx block and deploy script for a Linux server. They expect Node in `/opt/node`, the app in `/opt/pinillasync` and a system user named `pinillasync`.

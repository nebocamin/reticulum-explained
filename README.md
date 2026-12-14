# Reticulum, explained with dots and lines

A friendly, playful page that explains how the [Reticulum](https://reticulum.network/) network works and what makes it special. In English and German, with a small game where you announce, send, cut lines and use propagation nodes yourself.

**▶ Read:** <https://nebocamin.github.io/reticulum-explained/> · **▶ Play the full game:** <https://nebocamin.github.io/reticulum-explained/reticulum-game.html>

The language follows your browser; switch with EN/DE at the top or add `?lang=de` / `?lang=en` to the link.

![The explainer page](screenshots/01-explainer.png)

| | |
|---|---|
| ![You are your key](screenshots/02-keys.png) | ![Shout, listen, remember](screenshots/03-mesh.png) |

## The explainer page

`index.html` walks through Reticulum in six steps:

1. **You are your key**: roll an identity and watch its addresses appear. Click any byte and almost the whole address changes. The hashing is exactly what Reticulum does (checked against `RNS.Destination.hash`).
2. **Shout, listen, remember**: announces, next-hop tables, path requests, cutting lines and self-healing, on a small mesh map.
3. **Sealed envelopes without a sender**: what a relay sees and what the recipient sees.
4. **Slow is fine**: a slider from 5 bit/s to 1 Gbit/s.
5. **What's special about it**.
6. **Try it with my projects**: [Retchat](https://github.com/nebocamin/retchat), [Driftline](https://github.com/nebocamin/driftline), [madpico](https://github.com/nebocamin/madpico) and [kulupulipu](https://github.com/nebocamin/kulupulipu).

## The game

![The Reticulum game](screenshots/04-game.png)

`reticulum-game.html` puts everything on one screen:

- announce Mia (Driftline), madpico, kulupulipu, yourself (Retchat) and the propagation nodes;
- send from your Retchat, or receive from Mia and from the kulupulipu group chat;
- switch yourself or Mia offline, make Mia's phone a transport node;
- cut and repair lines by clicking them and watch paths being forgotten and found again;
- propagation nodes as mailboxes: Plan B when direct delivery fails, Driftline's 5-minute check, Retchat's "sync messages";
- give Mia her own propagation node: the two nodes peer automatically within 4 hops and pass messages on to each other;
- click any node to see its path table: everyone only knows the next step.

![Das Spiel auf Deutsch](screenshots/05-game-de.png)

The behaviour follows the real code where it matters: path selection like RNS, LXMF autopeering up to 4 hops, no "delivered" for propagated messages, Driftline falling back to the propagation node (v1.3.3), NomadNet's 6-hour sync interval.

## Sister projects

[Matrix, explained](https://github.com/nebocamin/matrix-explained) shows how messages flow in a Matrix group chat, with homeservers, federation and room copies: <https://nebocamin.github.io/matrix-explained/>

[MeshCore, explained](https://github.com/nebocamin/meshcore-explained) shows a LoRa mesh where only repeaters repeat and messages learn their path: <https://nebocamin.github.io/meshcore-explained/>

## Run it

Two self-contained HTML files, no build, no dependencies, no tracking. Open `index.html` in a browser, also offline.

## License

GPL-3.0, see [LICENSE](LICENSE). Reticulum is created by Mark Qvist.

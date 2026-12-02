# Dota Improviser

<p align="center"><img src="https://dotaimproviser.pages.dev/icon.png" alt="Dota Improviser" width="104" /></p>

<p align="center"><strong>A free desktop companion for Dota 2 — draft help, a live overlay, match review, and achievements, built around your own games.</strong></p>

<p align="center">
  <strong>🌐 Official website: <a href="https://dotaimproviser.pages.dev/">dotaimproviser.pages.dev</a></strong><br>
  <strong><a href="https://dotaimproviser.pages.dev/demo/">Try it in your browser</a> · <a href="https://github.com/abhibizz158/dota-improviser/releases/latest">⬇ Download the latest release</a></strong><br>
  <sub>macOS (Apple Silicon) and Windows (x64) — free, no account required to try it</sub>
</p>

<p align="center">
  <a href="https://dotaimproviser.pages.dev/about">About Dota Improviser</a> ·
  <a href="https://dotaimproviser.pages.dev/how-it-learns">How it learns</a> ·
  <a href="https://dotaimproviser.pages.dev/install">Install guide</a> ·
  <a href="https://dotaimproviser.pages.dev/safety">Safety and fair play</a> ·
  <a href="https://dotaimproviser.pages.dev/updates">What's new</a> ·
  <a href="https://dotaimproviser.pages.dev/support">Help and contact</a> ·
  <a href="https://dotaimproviser.pages.dev/terms">Terms</a> ·
  <a href="https://dotaimproviser.pages.dev/privacy">Privacy</a>
</p>

---

### A fan-made passion project

Built for fun by a Dota player, for Dota players. **Free and not monetized** — no ads, no premium tier, no paywalls, no data selling. Not affiliated with or endorsed by Valve. If you like it, the best thing you can do is just enjoy it and tell a friend.

## In a match

<p align="center"><img src="docs/images/ingame-full.jpg" alt="Dota 2 match with the overlay: stats card, cooldowns under the hero portraits, alerts and a Roshan timer box above the shop" width="900" /><br><sub>The app's overlay drawn on a real match screen, with example numbers. Its black panels carry a light tint of the hero you play. Another player's name is blurred. Roshan, Aegis and buyback timers are in beta.</sub></p>

| After a death | Chat translation | Match end |
| :---: | :---: | :---: |
| ![Respawn card over a match](docs/images/ingame-support.jpg) | ![Chat translation over a match](docs/images/ingame-chat.jpg) | ![End of match card over a match](docs/images/ingame-end.jpg) |

## Screenshots

<p align="center"><img src="docs/images/home.jpg" alt="Home: your signature hero with games, win rate, KDA and benchmark percentiles" width="900" /><br><sub>Home: your most-played hero, how you compare with everyone else on it, and what to work on next</sub></p>

| Your performance | Draft help |
| :---: | :---: |
| ![Performance trend, KPI cards and latest games](docs/images/home-performance.jpg) | ![Draft: three suggested picks with counter, lane fit and comfort meters](docs/images/draft-builds.jpg) |
| Win rate, GPM, XPM and KDA over your recent games | Three suggested picks with counter, lane fit and comfort, plus lineup analysis |
| **Planner simulator** | **Hero database** |
| ![Planner simulator: Desolator vs Force Staff at 20:00](docs/images/planner-simulator.jpg) | ![Hero database](docs/images/heroes.jpg) |
| Two items at a chosen minute, against a chosen enemy | Full hero render with role, win rate and vitals; tabs fit one screen |
| **Abilities** | **Achievements** |
| ![Hero abilities with Valve icons](docs/images/heroes-abilities.jpg) | ![Achievements trophy hall](docs/images/achievements.jpg) |
| Every ability with its tags, plus computed stats by level | Five rarity tiers, from your own games |
| **Know** | **Overlay setup** |
| ![Know: counters and counter items](docs/images/know.jpg) | ![Live Coach overlay setup previews](docs/images/live-overlay.jpg) |
| Who counters a hero and which items answer a lineup | Live Coach → Overlay setup: pick-phase, compact and large cards |

### Match Review

| Story | Replay |
| :---: | :---: |
| ![Match Review Story: takeaways beside a whole-match map](docs/images/review-story.jpg) | ![Match Review Replay: map at a scrubbed time with the fight card](docs/images/review-replay.jpg) |
| Takeaways with their numbers, the team gold lead with turning points, item timings marked elite / on time / late | Scrub or play the match: wards up, towers, each fight with its kill feed in a rail beside the map |
| **Build** | **Team & events** |
| ![Match Review Build: items on a time axis with components and par lines](docs/images/review-build.jpg) | ![Match Review Team and events with the vision map](docs/images/review-events.jpg) |
| Items and their components on a time axis vs public par, then the level 1–25 skill grid | Purchases, kills and objectives by minute, beside where each team warded |

### Strategize and chat

| Strategize | Chat translation |
| :---: | :---: |
| ![Strategize: plan board with both teams set up on Dota's own map](docs/images/strategize.jpg) | ![Chat corner: match chat translated, reply translated and copied](docs/images/chat-corner.jpg) |
| A planning board on Dota's own map: heroes, wards with real vision, arrows, steps you play back. Plan live with teammates in a room that needs its code and a 4-digit PIN | Ctrl/⌘+Shift+T in a match: chat in other languages translated, your reply translated and copied for you to paste |

<p align="center"><img src="docs/images/chat-dictionary.jpg" alt="Chat dictionary: learned phrases, your corrections and the starter set" width="720" /><br><sub>Chat dictionary: phrases it already knows are translated on your PC with no AI call; correct any of them</sub></p>

<p align="center"><img src="docs/images/strategize-wards.jpg" alt="Strategize ward plan: a zoomed close-up of one ward spot with every tree, its vision and the nearest tree distance" width="900" /><br><sub>Ward plan: pick a spot and see the exact cell zoomed in on the real map: trees around it, what an observer there sees, the nearest tree, and a better cell when your wards keep getting found</sub></p>

<p align="center"><img src="docs/images/support-overlay.jpg" alt="Support view: kill participation, wards used and held, save and sustain casts" width="720" /><br><sub>Support view: graded on wards, saves and kill participation instead of last hits</sub></p>

<sub>The screenshots in this section use the browser preview's made-up sample games, not a real player's data.</sub>

## What it does

- **Helps you draft** — shows counters, matchup win rates, and what your team is missing, before the game even starts.
- **Plans the picks** — hero combinations that work together, enemy pairs to watch, counters to fight-deciding spells (who can cancel Black Hole, who shrugs off Echo Slam), and suggestions that fit your usual heroes, your teammates' positions and your pick order. Built from what abilities do, so it isn't a combination win rate.
- **Coaches you live** — a small overlay on top of Dota with your stats, a live win estimate, the item you're building (parts held, gold left, minutes to finish), and reminders for runes, day/night, and stacking. From your own feed it also names the ready item that removes a silence or disarm, and reminds you of a missing teleport scroll, items waiting in your stash and an empty neutral slot. It hides whenever Dota isn't in front.
- **Builds with you (Ctrl/⌘+Shift+B)** — a second click-through panel on the opposite side of the screen: what to buy now (down to the component your gold covers), next and later with minute estimates, counters to the revealed enemies and situational items, each with a short reason and a timing target set by your own games or your rank's farm. All item suggestions live here, not on the main overlay. It follows your hero, role, game phase, gold and inventory, your saved build, and your own recorded games on that hero (what you buy, when, what has won for you, your record against those enemies, your playstyle), so two players on one hero get different lists. It shows through the pre-game and fades at the horn, then pops up for five seconds when something changes (you die, a phase turns, an item is affordable, finished or sold), with finished items ticked and sold ones struck out; the shortcut keeps it open until you press it again. An optional AI pass through your own Puter account can re-order it.
- **Reviews your games** — after the match, from OpenDota's parsed replay: three takeaways with their numbers, a schematic map you can scrub through (wards, team fights, towers), your build on a time axis against the public par time, your skill order, and every purchase, kill and objective by minute. It never draws anything the replay doesn't have.
- **Shows what your play changed** — Match Review's Impact tab compares damage dealt and taken, what each big item changed, where you died and how you've moved across games on a hero, and reads why you built each counter item (from the item's recorded damage where the match has it).
- **Understands supports** — pick Support or Hard support and the overlay stops grading you on last hits. It shows ward charges used and still on your hero, save and sustain item casts (Force Staff, Eul's, Glimmer, Mekansm and similar), denies and kill participation, with a lane job that changes by the minute (harass and deny, pull, stack, runes). After the game, Match Review adds a support report from the replay: how long your observers survived, how many were dewarded, dewards, stacks, healing, and any save item you bought but never pressed, compared with your own earlier support games. It learns where your wards stand from your saved replays: how long they lasted, how often and how fast the enemy found them (and which heroes did), and how many enemy deaths each spot's vision covered. The overlay's ward map knows your lane (where you stand, else your role), ranks spots you keep losing lower, marks a better nearby cell, and shows where the enemy keeps warding you.
- **Knows the game mode** — ranked games are compared with ranked games only, Turbo is kept apart so it never inflates your averages, and ranked results count most when it learns.
- **Single Draft and Ability Draft help** — enter (or, experimentally, let it read from your screen) the heroes Single Draft offers you and it ranks just those against your team and the enemy, with the lanes each one fits. In Ability Draft it sorts the whole ability pool by what each ability does.
- **Gets out of Dota's way** — while you draft or play, the dashboard steps back (fewer updates, background checks paused, and the animations, moving background and blur you choose in Settings switched off) so Dota and the overlay get the resources. A "Game mode" badge shows when it's doing this. Learning, patch checks, update checks and data refreshes wait until the match is over. **Low resource mode** (Settings → App and performance) goes further: smaller screen reads, no in-match top-bar, Aegis or death-snapshot reads, no blur or animation in overlay windows, one reminder at a time. The cards are lifted back above Dota whenever it returns to the front.
- **Place it exactly** — arrange each overlay piece over a picture of a match, by dragging or by typing its position, with warnings when it covers Dota's HUD. Works with the minimap on either side, and you can use your own screenshot as the background.
- **Tracks your achievements** — kill streaks, multi-kills, timed goals, every ten minutes survived, support goals (assists, wards, saves, healing) and per-hero item timings. Only ranked, normal and Turbo matches count, and Turbo has its own shorter, tougher set.
- **Explains your deaths** — how fast your health went, which damage type is hurting you (estimated from the enemy kits and your own past games, since the game gives no live damage numbers), who to watch and what answers it.
- **Battle report (Ctrl/⌘+Shift+P)** — an 8-second card when a match ends, then a full report between matches: your hero with medals for your place among all ten players, highlights, both teams with what each player could do better, your graphs, items and deaths, your last five matches, and a PDF you can send.
- **Roshan, Aegis and buyback timers** — Roshan and the Aegis start from the lines Dota sends your own game feed; you mark enemy buybacks with ⌘+Alt+1–5 (Windows: Ctrl+Alt+F1–F5). A compact box above the shop button shows who holds the Aegis and when Roshan may be back, with the Aegis and buyback cooldowns under that hero’s portrait. The game doesn’t say when an Aegis is used, so press ⌘+Alt+F9 (Windows: Ctrl+Alt+F9) then. Runes, wisdom, lotus and Tormentor are called ahead of time: 15 seconds unless you pick 0 to 30 in Overlay setup.
- **Fits your HUD** — tell it which side your minimap is on and the timers and alerts go to the shop corner (or the minimap, or the top), turning see-through while your cursor is at the shop.
- **Learns and adapts as you play** — every match you finish retrains your own profile: which heroes you're actually comfortable on, which items have genuinely worked out for you, and your real record against lineups shaped like the one you're facing. It starts adapting from your first few games rather than waiting for dozens: a small history nudges advice a little, 10–15 matches nudge it properly. Older matches matter less over time, and matches from before a Dota patch count for even less, so your advice doesn't get stuck on outdated patch habits. It remembers a compact record of the last 8 patches (hero win and pick rates, what each ability does, item costs), so it can show how a hero has trended across patches and exactly what changed in its kit, and an old game on a hero that was reworked since counts for much less than one on a hero that barely changed. It also checks itself: for every finished game it keeps what the live win estimate said at 5, 10 and 20 minutes next to who won, shows how often that was right (Live Coach → What it has learned), and from 15 games corrects the estimate from your own results, only when that is clearly better. This is private per player — your own learning never mixes with or affects anyone else using the app.
- **Follows letter patches** — hero and item numbers update after patches such as 7.42a without an app update. Brand-new heroes and items still need one.
- **Plans builds against the future** — the Planner simulator compares two items at a minute you pick (say Desolator vs Force Staff on Phantom Assassin at 20:00) against a chosen enemy: stat changes, damage and time-to-kill, effective HP, when you can afford it, and the real public win rate for buying it around then. Saved builds are flagged for review when a patch changes one of their items.
- **Finds games like this one** — Match Review lists your most similar past games (same hero, overlapping enemy lineup, similar item timings) and how they went, and your item habits show your win rate when on time vs late against the public par time.
- **Plans with your team** — Strategize is a planning board on Dota's own map: put both lineups in lane, place wards (with their real vision through trees and high ground), draw arrows, and step through the plan like chess moves, played back at each hero's real speed. Host a room and up to 19 teammates can plan with you live: they join with the room code and a 4-digit PIN, and the Share button copies an invite ready to paste into Discord or Steam chat.
- **Replays past matches like you're watching them** — Strategize's video mode downloads a finished match's replay from Valve on request, reads it on your PC, and plays every hero's real movement back with wards, kills, fights and objectives at 0.5×–16×. Pause anywhere and turn that moment into a plan, or watch it together in a room. Only finished matches, never during your own game; Valve keeps replays for a limited time.
- **Learns from your matches** — between games it collects your past matches (the ones the overlay recorded first), asks OpenDota to analyse recent replays, and shows how your whole team plays: fights, first towers, leads at 10:00, wards, heroes you win beside or lose against.
- **Looks after your data** — stored compressed, copied automatically and restored if the file is ever damaged.
- **Translates in-game chat** — spots chat in other languages; Ctrl/⌘+Shift+T shows the whole match translated and keeps translating while it's open. Reply in your language and it's translated and copied for you to paste. A phrase dictionary learns as you go, so repeats cost nothing.
- **Has an optional AI assistant** — ask it a question about your draft or your current game, if you want a second opinion. In game its answer stays pinned on screen while you keep playing, until you press Ctrl/⌘+Shift+O.
- **Stays out of the way** — closes to the system tray, follows Dota's window automatically, and never covers more than a small corner of your screen.

## Keeping it fair

- Only uses what you could already see yourself: public stats, Dota's own opt-in live feed, your own local files, and whatever you type in.
- Never reads hidden information, never touches game memory, never clicks or types for you.
- A narrow, opt-in exception reads hero portraits from *your own screen* during hero picks — the pick bar, plus your offered heroes in Single Draft — since Dota doesn't otherwise tell you who got picked. Off by default, and this reader is never used once a game is live.
- A second opt-in reader, **Learn the top bar**, is off by default. During your match it cuts only the strip with the ten hero portraits, lines the overlay up from the seat colours, learns which hero is in which seat, and clears the Aegis timer when its holder's portrait turns grey (checked only while someone holds it). It looks at nothing else (no map, health, items, cooldowns or chat), and saves no picture. It also works when you join after the picks; a dead hero's grey portrait is matched on light and shade only, to name the hero. Death and respawn timers are not read.
- **Chat translation (on demand):** chat comes from Dota's own live feed, not from your screen. The app spots lines in another language locally; press Ctrl/⌘ + Shift + T to translate them through your own Puter account. Replies are translated and copied for you to paste: the app never types or sends anything in Dota. Short phrases it has translated (and your corrections) are remembered on your PC, so repeats like "gg" or "спасибо" cost no AI call; a starter set of common Dota chat phrases ships with it.
- During a live match it never shows anything the game hides from you: no enemy items or positions and no tower state. It reads the screen only if you switch on an option above or the death snapshot. Roshan and the Aegis come only from the announcements in your own game feed.
- Hero pictures (including cosmetic portraits) and Roshan's face are read from your installed game files and shown only on your computer.
- The maps use Dota's own minimap, read from your installed game files and shown only on your computer (never bundled or uploaded); without Dota installed, the app paints its own map from public map data.
- Strategize rooms are opt-in planning boards shared directly between players' apps. Joining needs the room code and the host's 4-digit PIN. A public PeerJS service only introduces the apps; the room shares the board and each member's Steam name, never anything from your game, and ends when the host closes it.

More detail, if you want it: [Privacy and fair-play notes](docs/privacy-and-safety.md).

## Install

Pictures for each step, including the security warnings: [install guide on the website](https://dotaimproviser.pages.dev/install).

1. **[Download the latest release](https://github.com/abhibizz158/dota-improviser/releases/latest)** — pick the macOS `.pkg` or Windows `.exe`.
2. **macOS:** open the `.pkg` and install. **Windows:** run the installer and choose where to install it (updates reuse that folder; run the installer again and pick another folder to move the app).
3. Open it. A short first-run setup walks you through linking your account, connecting the game feed (with a one-click copy of the launch option), your usual role, and the permissions your OS needs. Every step is optional, and you can reopen it from Settings → Setup guide.

<p align="center"><img src="docs/images/setup.jpg" alt="First-run setup: account, game feed, your game, this computer, AI coach" width="720" /></p>

**Storage and uninstall** (Settings): see where the app and your data live, move your data to another folder (the app copies everything, checks it, then removes the old folder), or uninstall. On Windows that opens the uninstaller, which asks whether to delete your data; on macOS the app moves to the Trash, with your data if you tick the box.

The app checks for updates itself and installs them quietly in the background once you approve. Your downloaded hero data stays across updates: an update only re-downloads what has actually changed.

## Contact

Website: [dotaimproviser.pages.dev](https://dotaimproviser.pages.dev/) ([help and contact form](https://dotaimproviser.pages.dev/support)).

Questions, problems or ideas: [abhishekbizz.156@gmail.com](mailto:abhishekbizz.156@gmail.com) or [open an issue](https://github.com/abhibizz158/dota-improviser/issues). Security problems: see [SECURITY.md](SECURITY.md).

## License

Copyright © 2026 abhibizz158. All rights reserved. This is **not** open source. The [Dota Improviser Personal Use License](LICENSE) lets you use official releases and the [website](https://dotaimproviser.pages.dev/) for your own, non-commercial use ([summary](https://dotaimproviser.pages.dev/terms)). Without written permission:

- **No copying or redistribution**: no mirrors, re-uploads, repackaged or modified builds. Share the official link instead.
- **No commercial use**: no selling, paid services, paid coaching or analytics, ads or bundling.
- **No reverse engineering**: no decompiling, deobfuscating or unpacking the installers, app, website or demo, beyond rights the law does not let anyone remove.
- **No AI or automated extraction**: no using AI assistants, agents or crawlers to extract, rebuild or port it, and no use as training or text-and-data-mining material.

Permission requests and misuse reports: [abhishekbizz.156@gmail.com](mailto:abhishekbizz.156@gmail.com). Third-party credits: [licenses/README.md](licenses/README.md).

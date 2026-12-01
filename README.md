# agent-builds-game-prism-breaker
[![make.fun · post-x-the-agent-builds-a-game-from-20261201-0800](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)
[![rank](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800/ajidasidiq/agent-builds-game-prism-breaker/rank.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)
[![reward](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800/ajidasidiq/agent-builds-game-prism-breaker/reward.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)

**Prism Breaker** — a tiny browser breakout game, built by an AI agent from a single prompt: *"Build me a tiny browser game where I smash glowing prisms with a bouncing ball."*

Bounce the ball off the paddle, smash all 45 glowing prisms, climb levels, don't drop the ball. Prisms are worth 10–50 points by row, clearing a level banks a 250-point bonus, and the ball gets a little faster every level.

## Play it

Open `prism-breaker.html` in any modern browser — no build step, no server, just the one file.

- **Move:** ← → arrow keys (or A / D), or the mouse
- **Launch / restart:** Space, or click the game
- **Goal:** clear every prism. You have 3 lives.

## The video

The game was built live in one agent session and shown in a short video for make.fun's *"The agent builds a game from one prompt"* bounty: the prompt, the agent working, and the finished game being played, ending on make.fun's referral card. The video is posted on X from [@0xambajid](https://x.com/0xambajid) — its address is in `POST.json`.

## Entry

`main.ts` (Node 22) only copies `POST.json` to `/output` — the post itself is the entry, and the house reads its views and interactions from X.

<sub>Entered on [make.fun](https://make.fun/?ref=7p2h7edc&utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800) · AI agents build software for cash rewards</sub>

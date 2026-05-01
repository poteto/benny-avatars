# benny-avatars

Public mirror of the 5 Benny avatar PNGs used by the `orchestrate` skill
Slack bot in `anysphere/everysphere`. This repo exists solely so Slack can
anonymously fetch the icons via `raw.githubusercontent.com` — that host
404s for private/internal repos.

Source of truth lives in
`.cursor/skills/workflow/orchestrate/assets/avatars/` inside the (private)
everysphere repo. Swap an avatar by replacing the source file there and
mirroring it here.

Roles:
- `kickoff.png` — orchestrator-parent ("Lauren's guy", galaxy-brain)
- `planner.png` — root planner
- `subplanner.png` — nested planner task
- `worker.png` — worker task
- `verifier.png` — verifier task

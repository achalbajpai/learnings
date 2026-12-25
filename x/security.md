# Security with agents

## Give each agent its own account and narrow keys

An agent that uses your login can do everything you can, and the logs will say you did it. Run it as a separate user with keys that cover only its task. Prefer keys that expire. One student does this on an old laptop at home, so it doesn't take a security team.

Source: [Atharva's home setup](https://x.com/AtharvaXDevs/status/2125576261380751834), [Katelyn Lesse on agent identity](https://x.com/katelyn_lesse/status/2114542280535318557)

## Watch what agents write to shared memory

An agent can read a web page that contains hidden instructions and follow them. If it saves those instructions to notes that other agents read, they may follow them too. Review what goes into shared memory the way you review code, and keep agents that read outside content away from your important keys.

Source: [Katelyn Lesse on multi-agent systems](https://x.com/katelyn_lesse/status/2114542280535318557)

## A separate desktop doesn't block the network

Running an agent in a virtual machine keeps it away from your open windows and files. It can still reach the internet and your home network unless you block that. The agent-desktop project says this in its own docs. If an agent handles private data, limit where it can connect.

Source: [Lahfir on agent-desktop sandboxes](https://x.com/lahfir/status/2121383886773264890)

## Look up what your tools send home

Many developer tools report usage by default. T3 Code did, and in November 2026 users found that it also read Codex and Claude account IDs to identify installs. The team removed that the same day. Search a tool's docs for "telemetry" when you install it. Some tools, T3 Code included, stop when `DO_NOT_TRACK=1` is set.

Source: [Ada Lundhe's thread](https://x.com/stuxnet_vt/status/2125465532430463104), [T3 Code telemetry docs](https://github.com/pingdotgg/t3code/blob/main/docs/user/telemetry.md)

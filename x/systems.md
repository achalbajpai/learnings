# How systems work

## Docker on a Mac runs inside a Linux virtual machine

Containers share a Linux kernel, and macOS doesn't have one. Docker Desktop starts a small hidden Linux machine and runs your containers there. That explains the memory slider in its settings and why sharing files with your Mac can be slow. On a Linux server the extra machine isn't there.

Source: [Mitchell Hashimoto](https://x.com/mitchellh/status/2119949990533673110), [Seiji](https://x.com/HeapSmasher/status/2119537835879604667)

## A health check needs a limit

A load balancer removes servers that stop answering. If a network fault makes healthy servers look dead, it removes those too, and the few that remain are overloaded. When most of your servers look dead at once, suspect the check and keep sending traffic. Bring servers back with a little traffic at a time. Failed health checks were part of the Microsoft 365 outage of November 2026, though the most detailed account came from an unconfirmed Reddit comment.

Source: [Nikhitha Reddy on the outage](https://x.com/itsmenikhitha/status/2121521726576341477)

## Encrypted in transit doesn't mean only you can read it

With a Cloudflare Tunnel, your traffic is encrypted from your browser to Cloudflare and again from Cloudflare to your machine. Cloudflare decrypts it in between. End-to-end encryption is the kind where nobody in the middle can read the data. Check which one a product means when it says "encrypted".

Source: [Ada Lundhe on how T3 Connect is encrypted](https://x.com/stuxnet_vt/status/2125465532430463104)

## Hash tables need randomness

A hash table uses a rule to choose where each key goes. Someone who knows the rule can pick keys that all land in one place and make every lookup slow. A random rule prevents that. A December 2026 paper proves you can't remove the randomness and keep constant-time inserts and lookups in linear memory, except for very short or very long keys. An automated system wrote the proof, and the Lean proof checker verified the main results. The paper is a preprint. In your own code, use the built-in map for keys that users send you.

Source: [Google Research](https://x.com/GoogleResearch/status/2132923152879759738), [the paper](https://arxiv.org/abs/2612.15100)

## Predicting text and compressing text are the same job

If you can guess the next word, you need fewer bits to store it. Tufa Labs used a language model that learns as it reads to shrink 1 GB of Wikipedia to 105.39 MB with nothing lost. It is far too slow to replace zip. It does give you an accurate picture of what a language model is trained to do.

Source: [Tufa Labs on tufazip](https://tufalabs.ai/research/tufazip), [post](https://x.com/tufalabs/status/2123350647273631907)

# Testing and verification

## Run a new test with and without your change

Three runs tell you whether a test proves anything.

| Code | Test | Expected |
| --- | --- | --- |
| Before your change | Existing tests | Pass |
| With your change | New test | Pass |
| Your change removed | New test | Fail |

If the last run passes, the new test isn't checking your change. Benchmarks for coding agents use the same check to decide whether a task is valid.

Source: [Hack2skill, "Innodata AI Hackathon" session](https://www.youtube.com/watch?v=X6lTYulY04M&t=900s)

## A matching result can hide the wrong fix

When Anthropic moved its API to Rust, one mismatch came from a missing tool description. An agent proposed copying the text into a file. The outputs then matched and the automatic check passed. An engineer rejected it, because the new code still wasn't calling the service that owns that text. Ask why a fix works, even when the check is green.

Source: [Harkirat Singh, "Anthropic's biggest engineering move this year"](https://www.youtube.com/watch?v=l70fi64ZYuY), [Anthropic's post](https://www.anthropic.com/research/migrating-api-to-rust)

## Two agents reviewing each other can both miss the obvious

Keiji Kanazawa let Claude and Codex build a personal project and review each other for three weeks. When he read the code, the parts called "agents" weren't agents. A daily job had been producing empty output for days, and the unit tests were calling a paid AI service. Open one real result yourself, and stop tests from reaching anything that costs money.

Source: [Keiji Kanazawa, "I Let Agents Refactor My Codebase for 3 Weeks"](https://www.youtube.com/watch?v=6TjFjHPjVH0)

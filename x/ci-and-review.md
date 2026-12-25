# CI and code review

## Split CI time into waiting, setup, and running

Owen Gretzinger cut his team's CI from 40 minutes to 2. Most of the time had gone to waiting for a machine and installing things. The tests were a small part. Look at your last hundred or so runs and split them the same way before you touch a single test.

Source: [Owen Gretzinger on faster CI](https://x.com/owengretzinger/status/2116291924219060319)

## Prove that your skipped tests would have run

Running only the tests affected by a change saves time until the detection is wrong. Then you get a green result for code nobody tested. Owen hid a change on purpose, and his pipeline skipped the tests and passed. Try the same on yours, and keep a full run every night.

Source: [Owen Gretzinger on faster CI](https://x.com/owengretzinger/status/2116291924219060319)

## Keep a short list of changes a second person must read

By October 2026, 53% of merged pull requests at Linear were reviewed only by an agent and the author. Login and security code, infrastructure, and deployment settings still need a second person, and a check blocks the merge without one. Write your own list before you loosen review. Linear did not publish bug counts, so its numbers show the change in habit and say nothing about quality.

Source: [Linear on code review](https://x.com/linear/status/2122374415446880512)

## Put your own two sentences above the generated description

Agents write pull request descriptions that are accurate and too long to read. Simon Willison writes one or two sentences himself and folds the rest away with HTML that GitHub supports.

```html
Adds a plugin hook for custom reference types. Core behavior is unchanged.

<details>
<summary>Full description, written by an agent</summary>

The long version goes here.

</details>
```

Source: [Simon Willison on details and summary](https://simonwillison.net/2026/Nov/9/details-summary/), [post](https://x.com/simonw/status/2119650353142747181)

## Ask reviewers to reproduce a bug before they report it

A model told to find problems will find some, including in good code. You then spend time on naming complaints and imagined risks. Ask for the steps that trigger the bug, or have the reviewer run the app and show it. Reading still has a use for design and security questions, which running the code may not reveal.

Source: [Lauren Tan on review](https://x.com/poteto/status/2117437607940681849), [Josiah Parappally's pipeline](https://x.com/josiah_arcanist/status/2121321789192081583)

## Don't merge a change you can't explain

Agents produce working code faster than a team can learn it. The cost arrives later, when something breaks and nobody knows where to look. Before you merge, say in two sentences what changed and why it is safe. If you can't, keep reading or have the agent quiz you. One six-person team has a skill for that quiz.

Source: [Prayag on comprehension debt](https://x.com/Prayag12B/status/2122350982705119490), [Michał Stradczuk's thread](https://x.com/smerftv/status/2124529821401452740)

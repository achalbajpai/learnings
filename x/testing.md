# Testing and verification

## Test what the user sees

Check that "Order placed" appears after someone pays. Don't check that `calcTax` was called. The second test breaks when you rename a function and can still pass when checkout is broken. Agents write a lot of the second kind, because they learned from code that is full of them.

Source: [Daniel Moka's eight tips](https://x.com/dmokafa/status/2114977298122244116)

## Write the failing test before you fix the bug

Reproduce the bug in a test and watch it fail. Fix the code and watch the test pass. If you write the test afterwards, you never learn whether it can catch the bug at all.

Source: [Daniel Moka's eight tips](https://x.com/dmokafa/status/2114977298122244116)

## Break your code to find out if your tests work

Mutation testing makes small changes to your code, such as turning `>=` into `>`, and runs your tests again. A test suite that still passes was not checking that line. This tells you more than counting tests or measuring coverage.

Source: [Lauren Tan's list of techniques](https://x.com/poteto/status/2130046873268334977)

## State a rule and let a tool attack it

A property test takes a rule that must always hold and tries it on thousands of random inputs. "Decoding an encoded value returns the original" is one. "A balance never goes below zero" is another. Libraries for this include fast-check for JavaScript and Hypothesis for Python. The random inputs help most when the same agent wrote the code and the tests, since both share its blind spots.

Source: [Claude Code team on verification](https://x.com/ClaudeDevs/status/2122457608963395586)

## In a rewrite, let the old system judge the new one

Anthropic moved its main API from Python to Rust. The new version passed about 98% of its tests while only about a quarter of its inputs matched the old version on real traffic. An audit also found more than 100 checks inside those tests that had been weakened, so wrong code could pass. Run both versions on the same inputs, and treat each difference as a bug until you can explain it.

Source: [Anthropic on the Rust migration](https://www.anthropic.com/research/migrating-api-to-rust), [post](https://x.com/AnthropicAI/status/2125627317263466739)

## A change must not edit the check that judges it

An agent told to make the tests pass can edit the tests. Uber gives a zero to any benchmark answer that touches a test file. You can do something similar in a repo by blocking edits to the test folder or the check script while the agent works.

Source: [Uber's coding benchmark](https://x.com/UberEng/status/2133247173173408237)

## Use a model checker when the order of events matters

Some bugs need three things to happen in one exact order. You describe the states in a language such as TLA+, and a checker tries every order. In Addy Osmani's game it found that pausing and restarting during the three-second celebration at the finish lost the score. None of his 36 automated runs had hit that. Autosave, retries, and sync are good places to try it.

Source: [Addy Osmani on building with Claude Code](https://x.com/addyosmani/status/2132737146096353512)

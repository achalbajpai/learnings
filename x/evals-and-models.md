# Evals and choosing models

An eval is a fixed set of tasks with a score, run the same way each time.

## "It can do this" and "I can rely on it" are different numbers

Take an agent that succeeds 60% of the time. Over five tries, the chance that at least one works is about 99%. The chance that all five work is about 8%. Use the first number when a retry costs nothing, such as code with good tests. Use the second when a failure costs money, such as placing an order.

Source: [Vercel on agent evals](https://vercel.com/blog/agent-evals), [post](https://x.com/vercel/status/2122397118426181962)

## Build your eval from work you already merged

Uber took 1,075 merged pull requests, reset the code to the point before each one, and gave agents only the goal. Hidden tests from the original pull request helped decide who passed. You can start with five. Remove the later git history first, because in an early run one model found the real answer there.

Source: [Uber's coding benchmark](https://x.com/UberEng/status/2133247173173408237)

## Compare the cost of a finished task, not the price of a token

In Uber's test, one model had twice the list price of another and still cost less per task, at a similar score, because it read about half as many tokens. Some of Uber's costs are estimates from list prices. Measure your own before you switch.

Source: [Uber's coding benchmark](https://x.com/UberEng/status/2133247173173408237)

## Don't pay for a gain inside the margin of error

Uber moved Claude Opus 5.5 from medium to maximum effort on its Go tasks. The score rose by 0.037, the cost by 6.8 times, and the two scores were too close to call a difference. Start at medium. Go higher only on tasks where you can see the result improve.

Source: [Uber's coding benchmark](https://x.com/UberEng/status/2133247173173408237)

## Write the eval before you fine-tune a small model

Jared Friedman had a Qwen model tuned for one narrow task. It scored 34% where a top model scored 32%, at about a thousandth of the cost. The summary doesn't say what the score measured, which shows the problem. Without a test you trust, you can't tell a cheaper model from a worse one. Narrow, repeated jobs like sorting or extracting text are the ones to try.

Source: [Richard Price's summary](https://x.com/richardprice100/status/2131899351836643709)

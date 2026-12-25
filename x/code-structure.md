# Code structure

## Make wrong data impossible to write

Separate `loading`, `error`, and `data` fields allow all three to be set at once. One field that names the state removes that case.

```ts
type Result =
	| { status: "loading" }
	| { status: "error"; error: string }
	| { status: "done"; data: Item[] };
```

The compiler now rejects a combination that a reviewer would have had to spot.

Source: [Maze on signs of careless code](https://x.com/mazeincoding/status/2115575731585507796)

## Put everything for one feature in one folder

If controllers, models, and services each have their own folder, a change to billing touches all three. A `billing` folder keeps the change in one place. It also gives a person or an agent less to search before they can start.

Source: [Maze on signs of careless code](https://x.com/mazeincoding/status/2115575731585507796)

## Check input once, where it enters

Validate data at the edge of the system: the request handler, the file reader, the queue consumer. Code further in can then trust it. Checks scattered through the middle get out of step with each other, and nobody knows which one counts.

Source: [Maze on signs of careless code](https://x.com/mazeincoding/status/2115575731585507796)

## Delete old code that you don't want copied

Agents treat the code around them as the example to follow. One bad pattern left in the repo turns up again in new files, even when a stronger model is writing. T3 Code removed about 11,000 low-value tests in one pull request in October 2026, partly for this reason. A few were restored two days later, so check what you lose.

Source: [Notes on Theo's gardener talk](https://x.com/dreamyskyline/status/2129630887629463793), [the pull request](https://github.com/pingdotgg/t3code/pull/22557), [Lauren Tan's list](https://x.com/poteto/status/2130046873268334977)

## Fix the slow work before you cache it

A cache hides slow work and adds a new kind of bug, where users see an old answer. Try to make the work fast first. In code that runs millions of times, that often means storing the values you read together next to each other in memory, because fetching from main memory is far slower than reading what the processor already holds. Caching still makes sense for things you can't speed up, like someone else's API.

Source: [Jarred Sumner's prompts for fast code](https://x.com/jarredsumner/status/2117037940031496252)

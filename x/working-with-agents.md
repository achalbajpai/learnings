# Working with coding agents

## Give the agent a goal and a check

Say what result you want and how the agent can prove it. "The signup page rejects emails without an @, and `npm test signup` passes" is a better prompt than ten lines of warnings. Anthropic says it removed over 80% of Claude Code's built-in instructions for newer models and saw no measurable loss on its coding tests. Your own long instruction file may have the same room to shrink.

Source: [Addy Osmani on overprompting](https://x.com/addyosmani/status/2115688494865465370)

## Fix a repeated mistake in the code before you write a rule

When an agent gets something wrong twice, there are four places to put the fix. Change the code so the mistake cannot be written. If you can't, add a type or a lint rule. A written instruction comes third, because the agent can skip it. Human review comes last, because you have to notice the mistake every time.

Source: [Lauren Tan on where fixes belong](https://x.com/poteto/status/2130043464859476063)

## Ask the agent what misled it

An agent that writes a pointless test usually copied it from somewhere. Reopen that session and ask what in the repo made the test look right. Then fix or delete that file. Theo's team does this on T3 Code, and it removes the cause where a new rule would only argue with it.

Source: [Notes on Theo's gardener talk](https://x.com/dreamyskyline/status/2129630887629463793)

## Build the app so an agent can run it alone

An agent can only check its work if it can start the app, sign in, and reach the screen it changed. Give it one start command, a test user, and test data that is the same every time. Addy Osmani did this for a browser game. Claude played 36 runs in about ten seconds and found that two of the four riders could win by holding one key.

Source: [Addy Osmani on building with Claude Code](https://x.com/addyosmani/status/2132737146096353512)

## A Claude Code stop hook has to exit with 2

A stop hook is a script that runs when Claude tries to finish. Exit code 0 lets it stop. Exit code 2 sends it back to work with whatever you printed to stderr. Most test runners exit with 1, which Claude Code reads as a broken hook, so Claude finishes anyway. Convert the code yourself, then break a test on purpose to see the hook work.

Source: [Addy Osmani on stop hooks](https://x.com/addyosmani/status/2134453729986560380), [Claude Code guide](https://claude.dev/blog/rethinking-claude-code-best-practices)

## Answer your agents once or twice a day

Fast agents end up waiting for you. Steve Yegge had several hundred items blocked on him and could close about 20 a day. Will Larson runs one command once or twice a day that lists his open work and what each item needs. When the same request keeps coming back, automate it or write down the answer.

Source: [Steve Yegge on attention](https://x.com/steve_yegge/status/2127977854944288923), [Will Larson on 100 PRs a week](https://lethain.com/passing-100-prs-in-a-week/)

## Write down the reason, because summaries drop it

Long agent sessions get summarized to free up space. Files survive that. Reasons often don't. Addy Osmani's game stores its saves under an old name, and nobody had written down why. Changing the name to match the title would have cost every player the boards they had unlocked. Keep a line about things like that in the file the agent reads at the start of each session.

Source: [Addy Osmani on building with Claude Code](https://x.com/addyosmani/status/2132737146096353512)

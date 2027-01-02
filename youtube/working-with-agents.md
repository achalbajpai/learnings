# Working with coding agents

## Give an agent a number to improve

"Add caching to this endpoint" is a task, and you have already picked the fix. "Bring down the slowest 1% of response times" is a job. The agent can measure, try things, and report back each day. Walden Yan of Cognition says his engineers now work this way. Pick something you can measure, and check that the agent isn't making another number worse.

Source: [Walden Yan, "40x More Merged PRs With 2.7x the Engineers"](https://www.youtube.com/watch?v=U92J5mCDLMc&t=470s)

## Put only what the code can't show in your instruction file

An agent can read your code to learn which framework you use. It can't see that an old service still depends on one endpoint. Keep facts like that, along with exact commands, ports, and file paths. Lydia Hallie of Anthropic also suggests removing "IMPORTANT!" and "NEVER!", because newer Claude models do worse with them.

Source: [Lydia Hallie, "Rethinking Claude Code Best Practices"](https://www.youtube.com/watch?v=vlfCjWuv4es), [Nikolay Petrov, "Your SKILL.md Is 70% Stuff the Model Already Knows"](https://www.youtube.com/watch?v=yzx4IuEh_tU)

## Write one page about where the product is going

Agents fix the problem in front of them and don't think about next year. After enough of those fixes, the product is a pile of patches. Y Combinator gives every agent the same document, which covers what the product is for, where it is heading, and how the parts fit together. Keep yours to a page, and update it when the plan changes.

Source: [Y Combinator, "We Built An AI Coworker At YC"](https://www.youtube.com/watch?v=2e0fJekCBxk)

## Plan more when a mistake would be hard to undo

Before a task, ask how likely it is to change later and how hard that change would be. The color of a button needs one line of instructions. A database table needs a plan that you read first. One wrong line in a plan can turn into a hundred wrong lines of code.

Source: [Dex Horthy, "12 Rules for a Software Factory That Doesn't Ship Slop"](https://www.youtube.com/watch?v=-NFMsM2y0Vk), [Dex Horthy, "No Vibes Allowed"](https://www.youtube.com/watch?v=rmvDxxNubIg)

## Ask for a short summary before the final checks

Armin Ronacher has his agent write a summary page when a long task is about 70% done, just before it starts testing. He reads that page to see what changed. At that point it is still cheap to say the approach is wrong.

Source: [Armin Ronacher, "Build the Workshop Before the Software Factory"](https://www.youtube.com/watch?v=JNexz3Tbiu8&t=600s)

## An agent can edit a video by editing its transcript

A speech-to-text tool writes down each word with its time. The agent deletes pauses, "um", and failed takes from the text, and a script cuts the video to match. Simran Sachdeva shares free Claude Code skills for this step and for cleaning the audio. You still have to decide which parts are worth keeping.

Source: [Simran Sachdeva, "how to edit your videos with claude"](https://www.youtube.com/watch?v=ccJkTPjjZ5s)

## Let plain code run a pipeline of agents

Julius Marminge first let one agent hand out work to other agents. It sometimes skipped verification steps, and it forgot pull requests it had opened, so nobody reviewed or merged them. He replaced it with ordinary code that runs the same steps in the same order every time and picks up where it stopped after a crash. Agents still do each step.

Source: [Julius Marminge, "Code Is Cheap, Attention Isn't"](https://www.youtube.com/watch?v=fJNLcpE52qg&t=1250s)

## Label every pull request from one long agent run

When an agent will open many pull requests on its own, ask it to put the same short tag in every title. Theo used "NBR" for a run that was told to cut the data his app sends by half. If the run goes badly, you can find all of them and close them at once.

Source: [Theo, "How I'm Using My 2x Claude Usage Bonus"](https://www.youtube.com/watch?v=vndWIXZtD1A&t=1170s)

## Ask an agent to read your old agent sessions

Claude Code and Codex keep your past sessions on disk, for 30 days by default. Ask an agent to go through them and list where agents were slow or got stuck for silly reasons. Those cases show what to fix in your setup, and you can turn them into tests for your instructions and tools. Raise the history limit first if you want more than a month.

Source: [Theo, "How I'm Using My 2x Claude Usage Bonus"](https://www.youtube.com/watch?v=vndWIXZtD1A&t=2020s)

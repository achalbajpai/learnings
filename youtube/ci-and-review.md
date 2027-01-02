# CI and code review

## Ask for a video of the feature working

An agent that says "done" may be wrong. Ask it to run the app and record itself using the feature, or to send screenshots and the real test output. Lauren Tan says her team's review is now mostly looking at proof like this. It only helps if you watch the video to the end.

Source: [Lauren Tan, "All Code Is Slop (Except Mine)"](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=588s)

## Set a limit on AI review rounds

An AI reviewer finds something new each time you run it. The coding agent then obeys every comment, and the code fills up with checks nobody needed. Decide on a number of rounds before you start. Tell the reviewer which kinds of bugs to look for, using ones you have had before, and which comments to leave out.

Source: [Daksh Gupta, "How to Build an AI Code Review Agent"](https://www.youtube.com/watch?v=4UtrRVtUN_g&t=235s)

## Make a check pass or fail, never warn

A lint warning that doesn't fail the build gets ignored, by people and even more by agents. Thousands of suggestions also fill the agent's context. Julius Marminge, who leads T3 Code, either allows a pattern or blocks it, with nothing in between. When you catch yourself writing the same review comment again, turn it into a check that runs on every pull request.

Source: [Julius Marminge, "Code Is Cheap, Attention Isn't"](https://www.youtube.com/watch?v=fJNLcpE52qg&t=600s)

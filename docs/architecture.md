# From a request to a commit

[Stratus](../README.md) runs a local service alongside T3 Code. Your chat starts a job and reports the result. The service keeps track of the job in a local SQLite database and gives the builder a separate Git worktree.

Here’s how a change moves through a project with tests and a required review.

<p align="center"><img src="how-a-job-moves.svg" width="480" alt="After the request, an agent builds the change. Failed checks or review findings return it to the builder. You may need to confirm the start or approve the result before the commit."></p>

## What gets checked

Stratus runs checks that fit the change and looks for a full project check to run before committing. If it can’t find a test command, a review can still go ahead. Check the report in your chat to see which commands actually ran.

When review is required, a fresh agent compares the change with your request. Stratus prefers a reviewer from another provider when one is available. A failed check or a review finding sends the work back to the builder. If the job stops, the chat explains why.

## When you decide

Stratus can start a coding job automatically. It may ask you to confirm the request first, for example when it starts from a reported problem.

You review screen changes before they go into the project. Stratus also asks when automatic landing is off or it can’t read the project rules. You can accept the result, ask for changes or stop the job.

Publishing a release, spending money, granting access or deleting live data needs separate permission.

## Where the work goes

In a Git project, the builder starts from the last commit. Commit any edits you want it to see first. In a plain folder, Stratus starts a Git history and saves a first version.

Once the required checks and approvals pass, Stratus can commit to the main branch. If that branch tracks GitHub, it can also push the commit. For a local [first job](../README.md#first-job), use a project with no GitHub remote.

Your provider receives the prompts and project context its agents use. The service keeps job state on your computer.

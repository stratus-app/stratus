<h1 align="center"><img src="docs/assets/readme-header.svg" width="960" alt="Stratus — Autopilot for T3 Code"></h1>

<p align="center">
  <a href="#beta-availability"><strong>Private beta</strong></a> ·
  <a href="docs/architecture.md">How it works</a> ·
  <a href="#first-job">First job</a> ·
  <a href="README.ru.md" lang="ru">Русский</a>
</p>

Describe a change in [T3 Code](https://github.com/pingdotgg/t3code) with **Autopilot** on. An agent builds it in a separate copy of your project. Stratus runs your project checks, asks a fresh agent to review the change when needed and sends failures back to the builder.

You get the result in the same chat, including what changed, what passed and what’s still open.

> Turn my Git history into a 3D city. Let me rewind it and see which files changed together.

![Git City demo showing files as buildings. Selecting a file lights up the other files that changed in the same commits.](docs/assets/git-city.png)

## Beta availability

Stratus is in private beta. The source and installers aren’t public yet. To hear when the first [release](https://github.com/stratus-app/stratus/releases) is available, select **Watch → Custom → Releases** at the top of this repository.

You’ll need a working T3 Code chat with Claude, Codex or Antigravity. Stratus runs on your computer. Your provider receives the prompts and project context its agents use.

## First job

If you have beta access, open a project with tests in T3 Code. Select **Autopilot** in the message box and try a change you can check in one file.

> Add a section to the README that explains how to run the tests. Check the command first. Only change the README.

When the chat says **Landed**, open the commit and compare the instructions with the command the agent ran. For a local trial, use a project without a GitHub remote. Stratus can push the finished commit if your main branch tracks GitHub.

Stay in **Chat** to work through an idea. Switch to **Autopilot** when you know what you want to change. For a screen change, you [review the result](docs/architecture.md#when-you-decide) before it goes into the project.

## Contribute

Found a gap in the docs? [Suggest an edit](https://github.com/stratus-app/stratus/edit/main/README.md) or open a pull request. Beta testers can [report a bug](https://github.com/stratus-app/stratus/issues/new/choose) with steps to reproduce it. [Report security issues privately](SECURITY.md).

## License and credits

Stratus uses the [MIT License](LICENSE). It builds on [T3 Code](https://github.com/pingdotgg/t3code) by T3 Tools Inc., also [licensed under MIT](https://github.com/pingdotgg/t3code/blob/main/LICENSE).

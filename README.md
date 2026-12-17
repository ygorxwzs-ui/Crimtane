<p align="center">
  <img src="./assets/crimtane-cover.png" width="100%" alt="Crimtane">
</p>

<p align="center">
  <img src="./assets/icons/languages.svg" width="16" alt="">
  <strong>English</strong> &nbsp; / &nbsp; <a href="./README.pt-BR.md">Português (Brasil)</a>
</p>

<p align="center">
  <strong>Work with an AI agent and review its changes in one Windows app.</strong><br>
  Choose what the agent sees, check each diff and decide what goes into Git.
</p>

<p align="center">
  <a href="https://github.com/ygorxwzs-ui/Crimtane-Preview/stargazers"><img src="https://img.shields.io/github/stars/ygorxwzs-ui/Crimtane-Preview?style=flat&amp;label=Stars&amp;color=b7133d" alt="GitHub stars"></a>
  <a href="https://github.com/ygorxwzs-ui/Crimtane-Preview/watchers"><img src="https://img.shields.io/github/watchers/ygorxwzs-ui/Crimtane-Preview?style=flat&amp;label=Watchers&amp;color=b7133d" alt="GitHub watchers"></a>
  <a href="#readme-views"><img src="https://komarev.com/ghpvc/?username=ygorxwzs-ui-crimtane-preview&amp;label=README+views&amp;color=b7133d&amp;style=flat" alt="Approximate README views"></a>
</p>

<p align="center">
  <a href="./assets/crimtane-windows.png"><img src="./assets/crimtane-preview.png" width="100%" alt="Crimtane on Windows with the project sidebar, a new conversation and the Build and Plan controls"></a>
  <br><sub><a href="https://github.com/ygorxwzs-ui/Crimtane-Preview/releases/tag/v0.5.0-beta">v0.5.0-beta · Public Preview</a> · Built in Rust by <a href="https://github.com/ygorxwzs-ui">Ygor Barbosa</a> · <a href="./assets/crimtane-windows.png">Full screenshot</a></sub>
</p>

## From a failing test to a commit

Suppose a test fails and the terminal fills up with logs. Select the lines that explain the failure, attach them to the project chat and ask the agent where to start.

| Step | What happens in Crimtane |
| :--- | :--- |
| <img src="./assets/icons/list-checks.svg" width="18" alt="">&nbsp; **Plan** | Discuss the cause and a possible fix. The agent can’t edit files or run commands in this mode. |
| <img src="./assets/icons/file-diff.svg" width="18" alt="">&nbsp; **Build** | Review the proposed diff one file at a time. By default, each action waits for your approval. |
| <img src="./assets/icons/square-terminal.svg" width="18" alt="">&nbsp; **Test** | Run the test again in PowerShell. For an agent-requested command, Crimtane reports success or failure and the exit code. You decide which logs to share. |
| <img src="./assets/icons/git-branch.svg" width="18" alt="">&nbsp; **Git** | Inspect the final changes, stage the files you want and commit from the same window. |

## Pick up where you left off

**Find a decision.** Press <kbd>Ctrl</kbd> + <kbd>K</kbd> to search local chats by project. Jump to the exact message, even if you closed the tab.

**Review an interrupted task.** Crimtane reopens the last active chat with the queue paused. **Review** separates recorded results from actions that still need checking. Add notes and choose **Prepare draft** to edit the next request before sending it.

<details>
<summary><strong>Connections and permissions</strong></summary>

Connect a ChatGPT account, use an OpenAI API key or configure a compatible provider. Each conversation remembers its account and model. Provider fees may apply.

Use Git and PowerShell manually without an AI account. PowerShell runs with your Windows permissions. You can change agent permissions per conversation.

</details>

## Release and development

**v0.5.0-beta is a preview of the prototype.** The Windows app is still in testing. GitHub’s ZIP and TAR archives contain only the presentation and [development log](./CHANGELOG.md), not the application or its source code.

A free Windows release is planned. Choose **Watch → Custom → Releases** to follow updates.

<a name="readme-views"></a>
<sub>README views are approximate. The counter tracks image requests across both languages, including repeat visits. It can’t exclude the author.</sub>

---

<p align="center">
  <img src="./assets/icons/heart.svg" width="18" alt=""> <strong>Support Crimtane</strong><br>
  <a href="https://github.com/sponsors/ygorxwzs-ui">GitHub Sponsors</a> &nbsp; · &nbsp;
  <a href="https://buymeacoffee.com/ygorxwzs0">Buy Me a Coffee</a>
</p>

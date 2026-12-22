<p align="center">
  <img src="./assets/crimtane-cover.png" width="100%" alt="Crimtane">
</p>

<p align="center">
  <img src="./assets/icons/languages.svg" width="16" alt="">
  <strong>English</strong> &nbsp; / &nbsp; <a href="./README.pt-BR.md">Português (Brasil)</a>
</p>

<p align="center">
  <img src="./assets/icons/heart.svg" width="18" align="middle" alt=""> <strong>Support Crimtane</strong>
</p>

<p align="center">
  <a href="https://github.com/sponsors/ygorxwzs-ui"><img src="./assets/support/github-sponsors.svg" width="156" height="44" alt="GitHub Sponsors"></a> &nbsp;
  <a href="https://buymeacoffee.com/ygorxwzs0"><img src="./assets/support/buy-me-a-coffee.svg" width="156" height="44" alt="Buy Me a Coffee"></a>
</p>

<p align="center">
  <a href="https://github.com/ygorxwzs-ui/Crimtane/stargazers"><img src="https://img.shields.io/github/stars/ygorxwzs-ui/Crimtane?style=flat&amp;label=Stars&amp;color=b7133d" alt="GitHub stars"></a>
  <a href="https://github.com/ygorxwzs-ui/Crimtane/watchers"><img src="https://img.shields.io/github/watchers/ygorxwzs-ui/Crimtane?style=flat&amp;label=Watchers&amp;color=b7133d" alt="GitHub watchers"></a>
  <a href="#readme-views"><img src="https://komarev.com/ghpvc/?username=ygorxwzs-ui-crimtane-preview&amp;label=README+views&amp;color=b7133d&amp;style=flat" alt="Approximate README views"></a>
</p>

<p align="center">
  <strong>From a failing test to a commit in one Windows app.</strong><br>
  Crimtane brings an AI coding agent, PowerShell and Git into one workspace. Choose what to share with the agent and review changes before you apply them.
</p>

> **Crimtane will be free for Windows.** The app is still in testing. There’s no installer yet.<br>
> To get a release notification, open the [GitHub repository](https://github.com/ygorxwzs-ui/Crimtane) and select **Watch → Custom → Releases**.

<p align="center">
  <a href="./assets/checkout.png"><img src="./assets/checkout.png" width="100%" alt="The checkout project in Crimtane: a chat about free shipping beside PowerShell showing the $50 test failing, then all three tests passing."></a>
  <br><sub>Windows prototype · Illustrative conversation and real test output from a sample project · <a href="./assets/checkout.png">Full screenshot</a></sub>
</p>

## Why does a $50 order still have a shipping fee?

The store promises free shipping **on orders of <span>$</span>50 or more**. The tests pass at <span>$</span>49.99 and <span>$</span>50.01. At exactly <span>$</span>50, checkout still adds a <span>$</span>5 fee.

**Investigate in Plan.** Select the failing line in the terminal and click **Attach**. Add the relevant part of the shipping function, too. Talk through the cause with the agent. In Plan, it can’t run commands or edit files.

**Review in Build.** The proposed fix replaces `-gt` (greater than) with `-ge` (greater than or equal to). Check the file and the exact line. With the default permissions, you can apply or reject the change before the agent writes to disk.

[![Review of shipping.ps1 showing -gt changing to -ge, with Reject and Apply controls.](./assets/shipping-diff.png)](./assets/shipping-diff.png)

**Run the tests again and commit.** All three cases now pass. In the **Git** panel, review the diff and stage just `shipping.ps1`. Enter a message, click **Commit staged** and check the file list before confirming.

![Local commit confirmation on main: only shipping.ps1 will be included.](./assets/checkout-git.png)

## Pick up where you left off

- **Find a decision.** Press <kbd>Ctrl</kbd> + <kbd>K</kbd> and search for “shipping” to jump back to the message, even if you closed the tab.
- **Resume an interrupted task.** The queue reopens paused. Choose **Review** to see what finished and what still needs checking, then **Prepare draft** to edit your next request before sending it.
- **Save project rules.** Open **Context** to set project instructions and review memories for one chat or all chats. Both features are off by default.
- **Check token usage.** Open **Token usage** to compare the latest call with the conversation total. The breakdown depends on what your provider reports.

## Before you start

**Do I need a subscription?** You can use PowerShell and Git manually without an AI account. To chat with the agent, the prototype supports ChatGPT sign-in, an OpenAI API key or an OpenAI-compatible connection. Your provider may charge for a plan or for usage.

**What does the agent receive?** Crimtane stores chat history locally with Windows protection. When you send a message, the provider receives your request, relevant chat history, attachments, active instructions and enabled memories. Previewing a file doesn’t send its contents.

<details>
<summary><strong>Who can run commands and see terminal output?</strong></summary>

PowerShell runs with your Windows permissions. By default, the agent asks for approval before each action in **Build**. You can adjust permissions per conversation.

When the agent requests a command, Crimtane automatically reports success or failure and the exit code when available. To share detailed output, select the lines, review the attachment and send the message.

</details>

## About the preview

Crimtane is a native Windows app built in Rust by [Ygor Barbosa](https://github.com/ygorxwzs-ui). The current interface is in English.

[v0.5.0-beta](https://github.com/ygorxwzs-ui/Crimtane/releases/tag/v0.5.0-beta) documents the first public preview. The screenshots above show a newer development build. GitHub’s ZIP and TAR archives contain only the presentation and [development log](./CHANGELOG.md). The application source code is private.

<a name="readme-views"></a>
<sub>README views are approximate. The counter tracks image requests across both languages, including repeat visits. It can’t exclude the author.</sub>

<h1 align="center">Crimtane</h1>

<p align="center">
  <strong>A native Windows workspace for AI agents, code review and Git.</strong><br>
  Built in Rust by <a href="https://github.com/ygorxwzs-ui">Ygor Barbosa</a>
</p>

<p align="center">
  <a href="#portugues"><img src="./assets/icons/languages.svg" width="16" alt=""> Português (Brasil)</a>
  &nbsp; · &nbsp;
  <a href="./CHANGELOG.md"><img src="./assets/icons/history.svg" width="16" alt=""> Development log</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/sponsors/ygorxwzs-ui"><img src="./assets/icons/heart.svg" width="16" alt=""> GitHub Sponsors</a>
  &nbsp; · &nbsp;
  <a href="https://buymeacoffee.com/ygorxwzs0">Buy Me a Coffee</a>
</p>

<p align="center">
  <a href="./assets/crimtane-windows.png"><img src="./assets/crimtane-preview.png" width="100%" alt="Crimtane on Windows. The project sidebar sits beside a new chat with a crimson crystal and the Build and Plan controls."></a>
</p>

<p align="center"><strong>Working prototype</strong> &nbsp;·&nbsp; Free Windows release planned &nbsp;·&nbsp; No download yet</p>

## What happens between a prompt and a commit?

Say you want to change an editor’s default tab size. In Crimtane, you can search the project for the setting, send the agent just the relevant lines and ask for a plan. When you're ready to edit, switch to **Build** and review the diff before applying it.

<img src="./assets/icons/list-checks.svg" width="18" alt=""> **Plan first.** Explore an idea without running commands or writing files. General chats stay separate from your projects.

<img src="./assets/icons/square-terminal.svg" width="18" alt=""> **Check the result.** Run a test in PowerShell. The agent gets the outcome and exit code, while you choose which lines of output to share.

<img src="./assets/icons/git-branch.svg" width="18" alt=""> **Review in Git.** Inspect the changes, stage the files you want and commit from the same window.

### If the app closes halfway through

Crimtane reopens your last active chat. If a Build task was interrupted, the queue stays paused. **Review** shows which actions have a recorded result and which need checking. **Prepare draft** lets you add notes and edit the next request before sending it.

Press <kbd>Ctrl</kbd> + <kbd>K</kbd> to search local conversations, including closed tabs, and jump straight to a matching message.

<details>
<summary><strong>Permissions, accounts and release updates</strong></summary>

Project tools ask for approval by default. You can change permissions per chat. PowerShell runs with your Windows permissions. AI providers may charge separately for subscriptions or API access.

This repository contains the project overview and [development log](./CHANGELOG.md). The application source is private. Choose **Watch → Custom → Releases** to hear about future downloads.

</details>

---

<a name="portugues"></a>

## Português (Brasil)

O **Crimtane** é um aplicativo nativo para Windows que estou desenvolvendo em Rust. Nele, você pode conversar com um agente de IA, revisar alterações e trabalhar com Git e PowerShell na mesma janela.

**O protótipo já funciona.** Pretendo lançar o aplicativo gratuitamente para Windows. Ainda não há versão para download.

### Do pedido ao commit

Imagine que você quer mudar o tamanho padrão da tabulação de um editor. Busque a configuração no projeto, envie ao agente só as linhas relevantes e peça um plano. Quando quiser editar, mude para **Build** e confira as diferenças antes de aplicar a proposta.

<img src="./assets/icons/list-checks.svg" width="18" alt=""> **Planeje sem alterar arquivos.** No modo **Plan**, o agente não grava arquivos nem executa comandos. As conversas gerais ficam separadas dos projetos.

<img src="./assets/icons/square-terminal.svg" width="18" alt=""> **Confira o resultado.** Ao rodar um teste no PowerShell, o agente recebe o resultado e o código de saída. Você decide quais linhas do terminal compartilhar.

<img src="./assets/icons/git-branch.svg" width="18" alt=""> **Revise no Git.** Veja as diferenças, selecione os arquivos e faça o commit na mesma janela.

### E se o aplicativo fechar no meio da tarefa?

Ao reabrir, você volta à última conversa ativa. Se uma tarefa de **Build** foi interrompida, a fila fica pausada. **Review** mostra as ações com resultado registrado e o que ainda precisa de conferência. Em **Prepare draft**, você pode acrescentar notas e editar o próximo pedido antes de enviá-lo.

Use <kbd>Ctrl</kbd> + <kbd>K</kbd> para pesquisar o histórico local, inclusive em abas fechadas, e ir direto à mensagem encontrada.

<details>
<summary><strong>Permissões, contas e avisos de lançamento</strong></summary>

Por padrão, as ferramentas pedem autorização. Você pode ajustar as permissões por conversa. O PowerShell usa as suas permissões do Windows. Os provedores de IA podem cobrar assinaturas ou uso da API à parte.

Este repositório reúne a apresentação e o [histórico de desenvolvimento](./CHANGELOG.md). O código-fonte do aplicativo é privado. Para receber avisos de lançamento, escolha **Watch → Custom → Releases**.

</details>

---

<p align="center">
  <a href="https://github.com/ygorxwzs-ui/Crimtane-Preview/stargazers"><img src="./assets/icons/star.svg" width="17" alt=""> Star Crimtane</a>
  &nbsp; · &nbsp;
  <img src="./assets/icons/heart.svg" width="17" alt=""> Apoie pelo <a href="https://github.com/sponsors/ygorxwzs-ui">GitHub Sponsors</a> ou pelo <a href="https://buymeacoffee.com/ygorxwzs0">Buy Me a Coffee</a>
  &nbsp; · &nbsp;
  <a href="#crimtane">Back to top</a>
</p>

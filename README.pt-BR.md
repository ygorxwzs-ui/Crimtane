<p align="center">
  <img src="./assets/crimtane-cover.png" width="100%" alt="Crimtane">
</p>

<p align="center">
  <img src="./assets/icons/languages.svg" width="16" alt="">
  <a href="./README.md">English</a> &nbsp; / &nbsp; <strong>Português (Brasil)</strong>
</p>

<p align="center">
  <strong>Programe com um agente de IA e revise as mudanças na mesma janela do Windows.</strong><br>
  Você escolhe o que o agente pode ver, confere as alterações e decide o que entra no Git.
</p>

<p align="center">
  <a href="https://github.com/ygorxwzs-ui/Crimtane-Preview/stargazers"><img src="https://img.shields.io/github/stars/ygorxwzs-ui/Crimtane-Preview?style=flat&amp;label=Stars&amp;color=b7133d" alt="Estrelas no GitHub"></a>
  <a href="https://github.com/ygorxwzs-ui/Crimtane-Preview/watchers"><img src="https://img.shields.io/github/watchers/ygorxwzs-ui/Crimtane-Preview?style=flat&amp;label=Watchers&amp;color=b7133d" alt="Pessoas que acompanham o repositório"></a>
  <a href="#visualizacoes"><img src="https://komarev.com/ghpvc/?username=ygorxwzs-ui-crimtane-preview&amp;label=README+views&amp;color=b7133d&amp;style=flat" alt="Visualizações aproximadas do README"></a>
</p>

<p align="center">
  <a href="./assets/crimtane-windows.png"><img src="./assets/crimtane-preview.png" width="100%" alt="Crimtane no Windows com a barra lateral de projetos, uma nova conversa e os controles Build e Plan"></a>
  <br><sub><a href="https://github.com/ygorxwzs-ui/Crimtane-Preview/releases/tag/v0.5.0-beta">v0.5.0-beta · Prévia pública</a> · Desenvolvido em Rust por <a href="https://github.com/ygorxwzs-ui">Ygor Barbosa</a> · <a href="./assets/crimtane-windows.png">Ver captura original</a></sub>
</p>

## Da falha no teste ao commit

Imagine que um teste falhou e o terminal ficou cheio de mensagens. Selecione as linhas que explicam a falha, anexe o trecho à conversa do projeto e pergunte ao agente por onde começar.

| Etapa | O que acontece no Crimtane |
| :--- | :--- |
| <img src="./assets/icons/list-checks.svg" width="18" alt="">&nbsp; **Plan** | Discuta a causa e uma possível correção. Nesse modo, o agente não altera arquivos nem executa comandos. |
| <img src="./assets/icons/file-diff.svg" width="18" alt="">&nbsp; **Build** | Compare a proposta com o código atual, um arquivo por vez. Por padrão, cada ação aguarda sua aprovação. |
| <img src="./assets/icons/square-terminal.svg" width="18" alt="">&nbsp; **Teste** | Rode o teste de novo no PowerShell. Se o agente pediu o comando, ele recebe apenas o resultado (sucesso ou falha) e o código de saída. Você decide quais trechos do terminal compartilhar. |
| <img src="./assets/icons/git-branch.svg" width="18" alt="">&nbsp; **Git** | Confira as mudanças finais, selecione os arquivos e faça o commit na mesma janela. |

## Continue de onde parou

**Encontre uma decisão.** Use <kbd>Ctrl</kbd> + <kbd>K</kbd> para pesquisar as conversas locais por projeto. Vá direto à mensagem, mesmo que você já tenha fechado a aba.

**Revise uma tarefa interrompida.** O Crimtane reabre a última conversa ativa com a fila pausada. Em **Review**, você vê quais ações têm resultado registrado e quais ainda precisa conferir. Acrescente suas notas e use **Prepare draft** para editar o próximo pedido antes de enviar.

<details>
<summary><strong>Conexões e permissões</strong></summary>

Conecte sua conta do ChatGPT, use uma chave da API da OpenAI ou configure um provedor compatível. Cada conversa lembra a conta e o modelo escolhidos. Os provedores podem cobrar pelo uso.

Você pode usar Git e PowerShell manualmente sem uma conta de IA. O PowerShell usa suas permissões do Windows. As permissões do agente podem ser ajustadas por conversa.

</details>

## Lançamento e desenvolvimento

**A v0.5.0-beta é uma prévia do protótipo.** O aplicativo para Windows ainda está em testes. Os arquivos ZIP e TAR do GitHub contêm apenas a apresentação e o [histórico de desenvolvimento](./CHANGELOG.md), sem o aplicativo ou seu código-fonte.

O lançamento para Windows será gratuito. Para receber avisos, selecione **Watch → Custom → Releases**.

<a name="visualizacoes"></a>
<sub>O contador estima as visualizações pela quantidade de vezes que a imagem do selo é carregada nos dois idiomas. Isso inclui recargas e pode incluir acessos do autor.</sub>

---

<p align="center">
  <img src="./assets/icons/heart.svg" width="18" alt=""> <strong>Apoie o Crimtane</strong><br>
  <a href="https://github.com/sponsors/ygorxwzs-ui">GitHub Sponsors</a> &nbsp; · &nbsp;
  <a href="https://buymeacoffee.com/ygorxwzs0">Buy Me a Coffee</a>
</p>

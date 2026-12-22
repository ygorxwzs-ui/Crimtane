<p align="center">
  <img src="./assets/crimtane-cover.png" width="100%" alt="Crimtane">
</p>

<p align="center">
  <img src="./assets/icons/languages.svg" width="16" alt="">
  <a href="./README.md">English</a> &nbsp; / &nbsp; <strong>Português (Brasil)</strong>
</p>

<p align="center">
  <img src="./assets/icons/heart.svg" width="18" align="middle" alt=""> <strong>Apoie o Crimtane</strong>
</p>

<p align="center">
  <a href="https://github.com/sponsors/ygorxwzs-ui"><img src="./assets/support/github-sponsors.svg" width="156" height="44" alt="GitHub Sponsors"></a> &nbsp;
  <a href="https://buymeacoffee.com/ygorxwzs0"><img src="./assets/support/buy-me-a-coffee.svg" width="156" height="44" alt="Buy Me a Coffee"></a>
</p>

<p align="center">
  <a href="https://github.com/ygorxwzs-ui/Crimtane/stargazers"><img src="https://img.shields.io/github/stars/ygorxwzs-ui/Crimtane?style=flat&amp;label=Stars&amp;color=b7133d" alt="Estrelas no GitHub"></a>
  <a href="https://github.com/ygorxwzs-ui/Crimtane/watchers"><img src="https://img.shields.io/github/watchers/ygorxwzs-ui/Crimtane?style=flat&amp;label=Watchers&amp;color=b7133d" alt="Pessoas que acompanham o repositório"></a>
  <a href="#visualizacoes"><img src="https://komarev.com/ghpvc/?username=ygorxwzs-ui-crimtane-preview&amp;label=README+views&amp;color=b7133d&amp;style=flat" alt="Visualizações aproximadas do README"></a>
</p>

<p align="center">
  <strong>Do teste que falhou ao commit, na mesma janela do Windows.</strong><br>
  O Crimtane reúne um agente de IA, o PowerShell e o Git. Você escolhe o que enviar ao agente e revisa as mudanças antes de aplicá-las.
</p>

> **O Crimtane será gratuito para Windows.** O aplicativo está em testes e ainda não há instalador disponível.<br>
> Para receber o aviso de lançamento, abra o [repositório no GitHub](https://github.com/ygorxwzs-ui/Crimtane) e selecione **Watch → Custom → Releases**.

<p align="center">
  <a href="./assets/checkout-pt-BR.png"><img src="./assets/checkout-pt-BR.png" width="100%" alt="Perfil Ygor no Crimtane com GPT-6.3 Astra selecionado. Ao lado da conversa sobre frete, o PowerShell mostra a falha em US$ 50 e os três testes passando após a correção."></a>
  <br><sub>Conversa e conexão com o ChatGPT ilustrativas. Testes reais no PowerShell. · <a href="./assets/checkout-pt-BR.png">Ampliar captura</a></sub>
</p>

## Por que o pedido de US$ 50 ainda paga frete?

A loja oferece frete grátis **a partir de US<span>$</span> 50**. Os testes passam com US<span>$</span> 49,99 e US<span>$</span> 50,01. No valor exato da oferta, a loja ainda cobra US<span>$</span> 5.

**Investigue em Plan.** Selecione a linha da falha no terminal e clique em **Attach**. Anexe também o trecho da função que calcula o frete. Você pode discutir a causa com o agente sem permitir que ele execute comandos ou altere arquivos.

**Revise em Build.** A proposta troca `-gt` (maior que) por `-ge` (maior ou igual a). Confira o arquivo e a linha do código. Com a permissão padrão, você pode aplicar ou recusar a mudança antes que o agente grave o arquivo.

[![Revisão de shipping.ps1: a comparação passa de -gt para -ge. Os botões Reject e Apply permitem recusar ou aplicar a alteração.](./assets/shipping-diff.png)](./assets/shipping-diff.png)

**Teste de novo e faça o commit.** Agora os três casos passam. No painel **Git**, revise a alteração e prepare apenas `shipping.ps1` para o commit. Escreva a mensagem, clique em **Commit staged** e confira a lista de arquivos antes de confirmar.

![Confirmação do commit local na branch main: somente shipping.ps1 será incluído.](./assets/checkout-git.png)

## Quando você voltar ao projeto

- **Encontre uma decisão.** Pressione <kbd>Ctrl</kbd> + <kbd>K</kbd> e procure por “frete grátis” para voltar à mensagem do exemplo, mesmo com a aba fechada.
- **Retome uma tarefa interrompida.** A fila volta pausada. Em **Review**, veja o que terminou e o que falta conferir. Use **Prepare draft** para editar o próximo pedido antes de enviar.
- **Guarde as regras do projeto.** Em **Context**, defina instruções por projeto e revise as memórias que quer usar nesta conversa ou em todas. Instruções e memórias começam desativadas.
- **Confira o uso de tokens.** Abra **Token usage** para comparar a última chamada com o total da conversa. Os detalhes disponíveis dependem do provedor.

## Antes de usar

**Preciso de uma assinatura?** O uso manual do PowerShell e do Git dispensa uma conta de IA. Para conversar com o agente, o protótipo aceita login pelo ChatGPT, uma chave da API da OpenAI ou uma conexão compatível com a OpenAI. O provedor pode cobrar pelo plano ou pelo uso.

**O que o agente recebe?** O histórico fica salvo localmente, com proteção do Windows. Ao enviar uma mensagem, o provedor recebe o pedido, o histórico aplicável, os anexos e as instruções e memórias ativas. Abrir uma prévia de arquivo não envia seu conteúdo.

<details>
<summary><strong>Quem pode executar comandos e ver a saída do terminal?</strong></summary>

O PowerShell usa suas permissões do Windows. Por padrão, o agente pede aprovação para cada ação em **Build**. Você pode ajustar essa permissão por conversa.

Quando o agente solicita um comando, o Crimtane informa automaticamente se ele teve sucesso ou falhou e, quando disponível, o código de saída. Para compartilhar a saída detalhada, selecione as linhas, revise o anexo e envie a mensagem.

</details>

## Sobre a prévia

O Crimtane é um aplicativo nativo para Windows desenvolvido em Rust por [Ygor Barbosa](https://github.com/ygorxwzs-ui). A interface atual está em inglês.

A [v0.5.0-beta](https://github.com/ygorxwzs-ui/Crimtane/releases/tag/v0.5.0-beta) documenta a primeira prévia pública. As capturas acima mostram uma versão de desenvolvimento mais recente. Os arquivos ZIP e TAR do GitHub contêm apenas a apresentação e o [histórico de desenvolvimento](./CHANGELOG.md). O código-fonte do aplicativo é privado.

<a name="visualizacoes"></a>
<sub>O contador estima as visualizações pela quantidade de vezes que a imagem do selo é carregada nos dois idiomas. Isso inclui recargas e pode incluir acessos do autor.</sub>

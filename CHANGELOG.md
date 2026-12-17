# Development log · Histórico de desenvolvimento

[Crimtane](README.md) · **0.1.0 → 0.5.0-beta** · Windows

Reconstructed from development notes, test results and interface captures from 15–16 December 2026. These are milestones, not original commits or public releases. The project was not under version control during this period.

Reconstrução a partir de notas, testes e capturas de 15 e 16 de dezembro de 2026. São marcos de desenvolvimento, não commits originais ou versões públicas. O projeto ainda não usava controle de versão nesse período.

## 01 · Windows desktop / Aplicativo para Windows

- Defined a native Windows workspace for general chats and programming projects. The product is a desktop agent harness, not a command-line client.
- Introduced the original halftone crystal, a dark workspace and crimson accents.
- Added drive and folder navigation, folder creation without overwriting, and support for projects without Git.
- Kept browsing separate from opening a project. Added ten recent folders, most recent first, with removal that leaves files on disk.
- Handled long paths, Unicode names and missing folders. Added keyboard shortcuts for opening a project, editing drafts and inserting line breaks.
- Added help, version, clear and exit commands. Unknown commands and unavailable models preserve the draft.

<details>
<summary>Português (Brasil)</summary>

- Definição de um ambiente nativo para Windows, com conversas gerais e projetos de programação. O Crimtane é um aplicativo desktop para trabalhar com agentes de IA.
- Criação do cristal em retícula, da área de trabalho escura e dos destaques em carmesim.
- Navegação entre discos e pastas, criação sem sobrescrever e suporte a projetos sem Git.
- Navegar por pastas não troca o projeto aberto. Os dez projetos recentes ficam em ordem de uso e podem sair da lista sem apagar arquivos.
- Tratamento de caminhos longos, nomes com acentos e pastas ausentes. Atalhos para abrir projetos, editar rascunhos e inserir quebras de linha.
- Comandos de ajuda, versão, limpeza e saída. Comandos desconhecidos e modelos indisponíveis preservam o rascunho.

</details>

## 02 · Chat & connections / Conversas e conexões

- Separated general chats from project files, history and drafts.
- Added ChatGPT browser sign-in and manual API keys, with Windows-protected credentials, sign-out and removal.
- Added streaming responses, Stop and recovery after errors. Incomplete replies stay visible without being reused as context.
- Remembered the model and account per conversation. A missing account prompts reconnection instead of silently switching.
- Added OpenAI-compatible endpoints, explicit model IDs, Chat Completions and Responses. Changing the endpoint clears an imported key.
- Added manual settings, a selected environment file, pasted settings and named Windows variables. No automatic credential search.
- Grouped optional legacy Codex browser and device methods with OpenAI. Both require a separate runtime; live validation is pending.
- Added documentation search across OpenAI Docs, Microsoft Learn and public DeepWiki pages. Results can be reviewed before attaching.

<details>
<summary>Português (Brasil)</summary>

- Separação entre chats gerais e arquivos, histórico e rascunhos de projetos.
- Login do ChatGPT pelo navegador e chave de API manual, com proteção do Windows, desconexão e remoção.
- Respostas progressivas, interrupção e recuperação após erro. Respostas incompletas continuam visíveis sem entrar no próximo contexto.
- Modelo e conta por conversa. Uma conta ausente pede reconexão em vez de trocar de provedor em silêncio.
- Conexões compatíveis com OpenAI, escolha do modelo, Chat Completions e Responses. Mudar o endereço limpa a chave importada.
- Configuração manual, arquivo de ambiente escolhido, texto colado e variáveis do Windows indicadas pelo usuário. Sem busca automática de credenciais.
- Métodos legados opcionais do Codex por navegador e código agrupados em OpenAI. Ambos exigem um componente separado e aguardam teste real.
- Busca em OpenAI Docs, Microsoft Learn e páginas públicas do DeepWiki. É possível revisar resultados antes de anexar.

</details>

## 03 · Workspace & composer / Área de trabalho e mensagens

- Added a collapsible sidebar with projects at the top and Connections at the bottom, grouped tabs, scrolling and a fixed new-chat control.
- Added rename, color, icon, pin, close, reopen and confirmed deletion. Removing a group does not delete project files.
- Moving a chat changes its project, retains its history, pauses the queue and clears prior file authorizations.
- Added protected history, automatic saving, draft recovery, write protection for concurrent sessions and paused queues on restart.
- Centered the empty composer with the crystal. After the first message, the composer moves down and the crystal moves to the tab.
- Added Build by default and Plan for planning without file writes or command execution. Model search and effort selection open above their controls.
- Added editable queued messages, pause, resume and removal. Errors, interruptions, changes of account or project, and questions pause the queue.
- Aligned requests to the right and replies to the left. Added collapsible activity, Markdown copying, lists, quotes, tables, links and code blocks.

<details>
<summary>Português (Brasil)</summary>

- Lateral recolhível com projetos no topo e Connections no rodapé, abas agrupadas, rolagem e botão fixo para criar conversa.
- Renomear, escolher cor e ícone, fixar, fechar, reabrir e confirmar exclusão. Desagrupar preserva os arquivos.
- Mover uma conversa muda o vínculo com o projeto, mantém o histórico, pausa a fila e limpa as autorizações de arquivo.
- Histórico protegido, salvamento automático, recuperação de rascunhos, proteção contra gravações simultâneas e filas pausadas na retomada.
- No início, cristal e campo de mensagem ficam juntos no centro. Após o primeiro envio, o campo desce e o cristal vai para a aba.
- Build como padrão e Plan para planejar sem gravar arquivos nem executar comandos. Busca de modelos e esforço ficam acima dos controles.
- Fila com edição, pausa, retomada e remoção. Erros, interrupções, perguntas e mudanças de conta ou projeto pausam a fila.
- Pedidos à direita e respostas à esquerda. Atividade recolhível, cópia de Markdown, listas, citações, tabelas, links e blocos de código.

</details>

## 04 · Context & review / Contexto e revisão

- Added project file previews to Build and Plan. Model requests need individual approval to open a file; previewing it does not send it.
- Added line selection in either direction, context review and removal without losing the message draft.
- Added multi-file selection, drag and drop, image paste, thumbnails, file sizes and a horizontally scrolling attachment strip.
- Added handling for text, images and PDFs where supported. Scripts are attachments, not instructions to run. Unsupported formats preserve the draft.
- Added local filename and content search with file paths, line numbers, excerpts and a jump to preview. Results are checked again when opened.
- Added limits and checks for large files, binary data, sensitive filenames and linked paths. Search does not yet interpret Git ignore rules.
- Added single-file edits and creation in Build. The default review shows the path and diff before Apply or Reject.
- Blocked conflicting changes, ambiguous replacements and occupied destinations. Preserved line endings, byte order marks and missing final newlines.

<details>
<summary>Português (Brasil)</summary>

- Prévia de arquivos em Build e Plan. Pedidos do modelo exigem autorização por arquivo. Abrir a prévia não envia conteúdo.
- Seleção de linhas nos dois sentidos, revisão do contexto e remoção sem perder o rascunho.
- Seleção múltipla, arrastar e soltar, colagem de imagens, miniaturas, tamanhos e faixa de anexos com rolagem horizontal.
- Texto, imagens e PDFs conforme o provedor. Scripts anexados são dados, não ordens de execução. Formatos incompatíveis preservam o rascunho.
- Busca local por nome ou conteúdo, com caminho, linha, trecho e acesso à prévia. O resultado é conferido novamente ao abrir.
- Limites e verificações para arquivos grandes, dados binários, nomes sensíveis e vínculos. A busca ainda não interpreta as regras de exclusão do Git.
- Edição ou criação de um arquivo por vez em Build. No modo padrão, a revisão mostra caminho e diferenças antes de aplicar ou recusar.
- Bloqueio de conflitos, substituições ambíguas e destinos ocupados. Preservação de finais de linha, marca de codificação e ausência de quebra final.

</details>

## 05 · Tools & Git / Ferramentas e Git

- Added a right-hand panel for PowerShell and local Git in project Build mode.
- Introduced per-chat Manual, Ask every time (default) and Unrestricted access. Elevated access expires on restart or project change.
- Added live output, separate errors, exit codes, time and output limits, and Stop for running commands and their child processes.
- Command output stays local until selected lines are attached and explicitly sent. PowerShell runs with the user's Windows permissions.
- Added status, file diffs, stage, unstage, commits, history and local branch management.
- Kept confirmation for discarding work and deleting branches in the Git panel. Fixed successful branch switches being reported as errors.
- Adjusted diff controls at the minimum window size and clarified elevated permissions.

<details>
<summary>Português (Brasil)</summary>

- Painel à direita para PowerShell e Git local em projetos no modo Build.
- Permissões por conversa: Manual, Ask every time (padrão) e Unrestricted. A permissão elevada expira ao reiniciar ou trocar de projeto.
- Saída ao vivo, erros separados, código de saída, limites de tempo e volume e interrupção do comando e de processos filhos.
- A saída fica local até a seleção, o anexo e o envio explícito das linhas. O PowerShell usa as permissões do usuário no Windows.
- Status, diferenças por arquivo, preparação e retirada de arquivos do próximo commit, commits, histórico e branches locais.
- Confirmação para descartar alterações e excluir branches no painel Git. Corrigido o aviso de erro ao trocar de branch com sucesso.
- Ajuste dos controles de revisão na janela mínima e da explicação de permissões elevadas.

</details>

## 06 · GitHub integration / Integração com o GitHub

- Added GitHub as a separate service in Connections, browser device sign-in, cancellation and local disconnect without changing the AI account.
- Added identity verification, protected token storage and renewal, paginated selected repositories, filtering and browser links.
- Verified the GitHub integration with local test responses, including denial, cancellation, renewal and repository selection. Real account validation is pending.
- Latest recorded offline suite: 56 passed, 0 failed, 1 optional network test skipped. A Windows build opened and closed in an isolated test profile.
- Compared compact and spacious layouts with service logos and clearer file actions. The compact layout is preferred; native implementation is pending.
- Open reports: repeated new sessions, closing Connections by clicking outside, mouse navigation buttons and an unexpected window after closing.

<details>
<summary>Português (Brasil)</summary>

- GitHub como serviço separado em Connections, login pelo navegador com código, cancelamento e desconexão local sem mudar a conta de IA.
- Verificação de identidade, armazenamento protegido e renovação de acesso, repositórios selecionados com paginação, filtro e abertura no navegador.
- Integração verificada com respostas locais de teste, incluindo recusa, cancelamento, renovação e seleção de repositórios. A validação com conta real está pendente.
- Última suíte offline registrada: 56 testes passaram, nenhum falhou e um teste de rede opcional foi ignorado. Um build para Windows abriu e fechou em perfil de teste isolado.
- Comparação de prévias compacta e espaçosa com marcas dos serviços e ações de arquivo mais claras. A preferência é pela compacta; a implementação nativa está pendente.
- Relatos em aberto: criação recorrente de sessões, fechar Connections ao clicar fora, botões laterais do mouse e janela inesperada após fechar.

</details>

## 07 · From planning to recovery / Do planejamento à retomada

**17 December 2026 · Development build**

- Implemented the compact workspace. Verified sign-in, repository listing and cloning with a GitHub account.
- Added multi-step Build tasks with per-action controls. Automatic feedback is limited to status and exit codes. Detailed command output stays local unless you attach it.
- Added local chat search, project filters and navigation to matched messages, including closed tabs. Interrupted tasks return with a paused queue and an editable continuation draft on request.
- Verified the interface at 1120 × 720 and 650 × 540. Offline suite: 77 passed, 0 failed, 1 optional network test skipped.

<details>
<summary>Português (Brasil)</summary>

- Implementação da interface compacta. Login, listagem de repositórios e clonagem verificados com uma conta do GitHub.
- Tarefas de Build em etapas, com controle por ação. Só o estado e o código de saída retornam automaticamente ao agente. A saída detalhada fica local até você decidir anexá-la.
- Busca local de conversas com filtros por projeto e salto até a mensagem, inclusive em abas fechadas. Tarefas interrompidas voltam com a fila pausada e a opção de preparar um rascunho de continuação.
- Interface verificada em 1120 × 720 e 650 × 540. Suíte offline: 77 testes passaram, nenhum falhou e uma consulta opcional de rede foi ignorada.

</details>

## 08 · [v0.5.0-beta](https://github.com/ygorxwzs-ui/Crimtane-Preview/releases/tag/v0.5.0-beta) · Public Preview / Prévia pública

The current prototype now carries the version **0.5.0-beta**. This first public preview documents the features above. The tag points to the presentation repository only. No Windows build or application source is included.

O protótipo atual passa a usar a versão **0.5.0-beta**. Esta primeira prévia pública apresenta os recursos descritos acima. A tag aponta apenas para o repositório de apresentação, sem o executável para Windows nem o código-fonte do aplicativo.

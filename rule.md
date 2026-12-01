# Regras de Implementacao das Skills (`rule.md`)

> Este arquivo define o contrato obrigatorio para qualquer agente Antigravity (`agy` CLI ou Antigravity App) configurar e sincronizar as skills deste repositorio (`agy_skill`) e os plugins oficiais necessarios em um novo computador (Ubuntu 26.04, Linux, macOS ou Windows).

Quando o usuario pedir: **"implemente as skills seguindo as regras q tem no arquivo rule.md"**, execute integralmente os passos abaixo.

---

## 1. Principio da Fonte Unica (Sem Copias Manuais)

1. **Nunca copie** as pastas de `skills/` manualmente para dentro de `~/.gemini/config/skills/` ou `~/.agents/skills/`.
2. A integracao global deve ser feita **exclusivamente via referencia** no arquivo `~/.gemini/config/skills.json`, para que um simples `git pull` neste repositorio atualize todas as skills automaticamente na maquina.

---

## 2. Configuracao de `~/.gemini/config/skills.json`

1. Identifique o caminho real onde o repositorio `agy_skill` foi clonado na maquina atual (ex.: `~/Projetos/agy_skill` no Ubuntu 26.04 ou `C:\Users\<usuario>\Projetos\agy_skill` no Windows) e valide que a pasta `<repo_root>/skills` existe.
2. Defina o caminho do diretorio de skills para o `skills.json`:
   - Se o clone estiver dentro da pasta do usuario (`$HOME` ou `%USERPROFILE%`), use caminho relativo ao home com barra normal `/` (ex.: `~/Projetos/agy_skill/skills`).
   - Caso esteja fora do diretorio do usuario, use o caminho absoluto normalizado com barras `/`.
3. Verifique se `~/.gemini/config/skills.json` ja existe:
   - **Se existir:** leia o JSON atual e **preserve** todas as chaves e listas ja configuradas (`inherits`, outras `entries`, `include_only`, `exclude`). Adicione `{ "path": "<caminho_skills>" }` em `entries` apenas se ainda nao existir uma entrada equivalente.
   - **Se nao existir:** crie `~/.gemini/config/skills.json` (criando a pasta pai se necessario) contendo `"entries": [{ "path": "<caminho_skills>" }]`.
4. Valide que `~/.gemini/config/skills.json` e um JSON valido e aponta para uma pasta existente.

---

## 3. Prevencao de Conflitos e Duplicatas Locais

1. Verifique se ja existem skills locais com os mesmos nomes das skills deste repositorio (ex.: `orientador`, `agentes`, `jarvis`) em:
   - `~/.gemini/config/skills/`
   - `~/.agents/skills/`
2. Como skills colocadas diretamente nessas pastas locais podem sombrear ou duplicar o carregamento via `skills.json`:
   - Remova as copias locais duplicadas cujo conteudo ja pertence ao `agy_skill` (ou, se houver alteracoes locais nao salvas no repo, avise o usuario antes de substituir).
   - Nunca apague outras skills pessoais do usuario que nao facam parte deste repositorio.

---

## 4. Instalacao Automatica dos Plugins (Suite Google, Pesquisa e Desenvolvimento)

Como plugins instalados pelo Marketplace ficam armazenados localmente em `~/.gemini/config/plugins/` (nao sincronizam via `skills.json`), instale-os automaticamente no PC novo:

1. Liste os plugins ja instalados com:
   ```bash
   agy plugin list --json
   ```
2. Para cada plugin abaixo que ainda **nao** estiver instalado, execute a instalacao de forma idempotente:
   ```bash
   # Suite Google e Produtividade
   agy plugin install gmail@antigravity-plugins-official
   agy plugin install gcalendar@antigravity-plugins-official
   agy plugin install gdrive@antigravity-plugins-official
   agy plugin install gdocs@antigravity-plugins-official
   agy plugin install gsheets@antigravity-plugins-official
   agy plugin install gslides@antigravity-plugins-official
   agy plugin install scientific-literature@antigravity-plugins-official
   agy plugin install canva@antigravity-plugins-partners
   agy plugin install parallel@antigravity-plugins-partners

   # Desenvolvimento, APIs, Web e IA (apoio ao orientador e jarvis)
   agy plugin install context7@antigravity-plugins-partners
   agy plugin install postman@antigravity-plugins-partners
   agy plugin install chrome-devtools-plugin@antigravity-plugins-official
   agy plugin install modern-web-guidance-plugin@antigravity-plugins-official
   agy plugin install gemini-api@antigravity-plugins-official
   agy plugin install google-antigravity-sdk@antigravity-plugins-official
   ```
3. Valide ao final com `agy plugin list --json` que todos os **15 plugins** estao presentes e habilitados (`"enabled": true`). *(Se algum falhar por cache ainda nao inicializado no PC novo, abra `/plugin` uma vez para sincronizar o catalogo ou verifique a rede e tente novamente.)*
4. **Plugins opcionais adicionais (oferecer somente se o usuario pedir):**
   - `keenable@antigravity-plugins-partners` (alternativa ao `parallel` para busca web keyless)
5. **Autenticacao OAuth (somente nos que exigem conta):**
   - **Login necessario via `/plugin`:** `gmail`, `gcalendar`, `gdrive`, `gdocs`, `gsheets`, `gslides` (contas Google — podendo autenticar com outro email diferente do `agy`) e `canva`.
   - **Opcional no `/plugin`:** `postman` (para recursos ligados a sua conta Postman) e `context7` (funciona gratis sem conta para uso basico, ou com conta/chave para maior limite).
   - **Nao exigem login no `/plugin`:** `parallel` (gratuito sem conta), `gemini-api` (MCP de docs publico; apenas chamadas diretas da Gemini API usam `GEMINI_API_KEY`), `scientific-literature`, `chrome-devtools-plugin`, `modern-web-guidance-plugin` e `google-antigravity-sdk`.

---

## 5. Portabilidade, Integracoes Extras e Adaptacao para Ubuntu 26.04 / Windows

1. **Zero caminhos fixos de usuario:** nunca grave caminhos especificos de outro usuario ou maquina (ex.: `/home/outro/...` ou `C:\Users\outro\...`) nas configuracoes ou dentro das skills.
2. **Checagem passiva de ambiente para o `jarvis` (especialmente no Ubuntu 26.04):**
   - **Obsidian Vault:** procure um vault Obsidian existente na maquina (diretorio contendo `.obsidian/`, como `~/Projetos/Caderno_2026-202x` ou pastas em `~/Documentos` / `~/Projetos`). Apenas informe o caminho detectado no resumo final (ou pergunte onde fica o vault caso nao encontre).
   - **Obsidian CLI:** verifique se o comando `obsidian` esta disponivel (`command -v obsidian` no Linux / `Get-Command obsidian` no Windows), sem instalar nada sem autorizacao.
   - **Runtimes auxiliares (`uv` e `node`):** verifique passivamente se `uv` (usado por scripts do `scientific-literature`) e `node` (usado por sidecars do `scientific-literature` e pelo `chrome-devtools-plugin`) estao no `PATH`.
   - **GitHub (`gh` / MCP):** verifique se `gh` esta instalado e autenticado (`gh auth status`), ou se ha MCP do GitHub em `~/.gemini/config/mcp_config.json` (ex.: `https://api.githubcopilot.com/mcp/`).
   - **Google Tasks e Contatos (`gws` CLI):** verifique se o `@googleworkspace/cli` (`gws`) esta instalado e autenticado (`gws auth whoami`). Se faltar, informe os passos para instalar (`npm install -g @googleworkspace/cli` + `gws auth setup` / `gws auth login`).
   - **Integracoes sem plugin no Marketplace (orientar somente se faltarem):**
     - **Google Colab:** `googlecolab/colab-mcp` ou endpoint `https://colaboratory.googleapis.com/mcp` via `agy mcp add`.
     - **NotebookLM / Gemini Notebook:** endpoint preview `https://notebook.googleapis.com/mcp` (requer projeto/credenciais Google Cloud).
     - **YouTube:** `yt-dlp` ou servidor MCP de YouTube/transcricao via `agy mcp add`.
     - **MCPs atuais:** inspecione `agy mcp list` e `~/.gemini/config/mcp_config.json` (somente leitura).
3. **Regra de seguranca:** nunca modifique tokens, credenciais, arquivos `.env` ou segredos dentro de `mcp_config.json` sem pedido explicito do usuario.

---

## 6. Validacao Final e Relatorio ao Usuario

Antes de concluir, verifique e informe ao usuario:

1. O caminho de `~/.gemini/config/skills.json` criado/atualizado e a entrada apontando para `<repo_root>/skills`.
2. A lista de todas as skills descobertas em `<repo_root>/skills/*/SKILL.md`, confirmando que cada `SKILL.md` possui frontmatter YAML valido com `name` e `description`.
3. Eventuais duplicatas locais removidas ou preservadas.
4. A confirmacao dos 15 plugins instalados (`gmail`, `gcalendar`, `gdrive`, `gdocs`, `gsheets`, `gslides`, `scientific-literature`, `canva`, `parallel`, `context7`, `postman`, `chrome-devtools-plugin`, `modern-web-guidance-plugin`, `gemini-api`, `google-antigravity-sdk`) via `agy plugin list --json` e o lembrete para rodar `/plugin` e concluir o Sign in OAuth onde aplicavel.
5. O diagnostico do ambiente atual (SO detectado, vault Obsidian encontrado, status de `obsidian` CLI, `gh`, `gws` e MCPs).
6. A instrucao final de que futuras atualizacoes das skills exigem apenas `git pull` dentro de `agy_skill`.

# Regras de Implementacao das Skills (`rule.md`)

> Este arquivo define o contrato obrigatorio para qualquer agente Antigravity (`agy` CLI ou Antigravity App) configurar e sincronizar as skills deste repositorio (`agy_skill`) em um novo computador (Ubuntu 26.04, Linux, macOS ou Windows).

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

## 4. Portabilidade e Adaptacao por Sistema Operacional (Ubuntu 26.04 e Windows)

1. **Zero caminhos fixos de usuario:** nunca grave caminhos especificos de outro usuario ou maquina (ex.: `/home/outro/...` ou `C:\Users\outro\...`) nas configuracoes ou dentro das skills.
2. **Checagem especifica para a skill `jarvis` (especialmente no Ubuntu 26.04):**
   - **Obsidian Vault:** procure um vault Obsidian existente na maquina (diretorio contendo `.obsidian/`, como `~/Projetos/Caderno_2026-202x` ou pastas em `~/Documentos` / `~/Projetos`). Apenas informe o caminho detectado no resumo final (ou pergunte ao usuario onde fica o vault caso nao encontre nenhum).
   - **Obsidian CLI:** verifique de forma passiva se o comando `obsidian` responde no terminal (`command -v obsidian` no Linux / `Get-Command obsidian` no Windows), sem instalar nada sem autorizacao.
   - **GitHub CLI (`gh`):** verifique `gh auth status` para confirmar acesso a repositorios no ambiente atual.
   - **Servidores MCP (`~/.gemini/config/mcp_config.json` / `agy mcp list`):** apenas inspecione quais integracoes externas (Google Workspace, YouTube, GitHub, Canva, etc.) ja estao conectadas no PC atual e liste no relatorio final o que eventualmente ainda precise ser autenticado pelo usuario.
3. **Regra de seguranca:** nunca modifique tokens, credenciais, arquivos `.env` ou segredos dentro de `mcp_config.json` por conta propria.

---

## 5. Validacao Final e Relatorio ao Usuario

Antes de concluir, verifique e informe ao usuario:

1. O caminho de `~/.gemini/config/skills.json` criado/atualizado e a entrada apontando para `<repo_root>/skills`.
2. A lista de todas as skills descobertas em `<repo_root>/skills/*/SKILL.md`, confirmando que cada `SKILL.md` possui frontmatter YAML valido com `name` e `description`.
3. Eventuais duplicatas locais removidas ou preservadas.
4. O diagnostico do ambiente atual (SO detectado, vault Obsidian encontrado, status do `obsidian` CLI, `gh` CLI e MCPs disponiveis para o `jarvis`).
5. A instrucao final de que, a partir de agora, basta executar `git pull` dentro de `agy_skill` para manter as skills atualizadas nesse computador.

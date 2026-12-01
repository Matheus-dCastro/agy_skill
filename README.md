# agy_skill

Repositorio pessoal de skills sincronizadas para o **Antigravity** (`agy` CLI e Antigravity App), preparado para funcionar de forma padronizada entre **Ubuntu 26.04** e **Windows**.

## Estrutura do Repositorio

```text
agy_skill/
├── README.md
├── rule.md                  # Regras de instalacao automatica (skills + 15 plugins) em PCs novos
└── skills/
    ├── agentes/SKILL.md     # Tabela atualizada de modelos Google e niveis de raciocinio
    ├── jarvis/SKILL.md      # Secretario pessoal + Roteador central (`jarvis:<comando>`)
    └── orientador/SKILL.md  # Analise de projeto, revisao e plano detalhado em .md sem codigo
```

## Skills Disponiveis

| Skill | Gatilhos | Descricao |
| :--- | :--- | :--- |
| **`jarvis`** | `Jarvis`, `/jarvis`, `jarvis:<comando>` | Secretario pessoal (Obsidian-first + Suite Google + Pesquisa + Canva + GitHub) e **roteador unificado** (`jarvis:ajuda`, `jarvis:orientacao`, `jarvis:revisao`, `jarvis:debug`, `jarvis:api`, `jarvis:modelos`, `jarvis:hoje`, `jarvis:nota`, `jarvis:artigos`, etc.). |
| **`orientador`** | `orientador`, `orientacao`, `/orientador`, `jarvis:orientacao`, `jarvis:revisao`, `jarvis:debug` | Analisa o codigo completo do projeto, consulta docs via `context7`/`gemini-api`/`modern-web-guidance`, faz revisao/debug guiado e gera plano detalhado em `.md` sem implementar nem mostrar codigo (salvo pedido explicito). |
| **`agentes`** | `agentes`, `listar agentes`, `tabela de modelos`, `/agentes`, `jarvis:modelos` | Exibe a tabela de referencia atualizada dos modelos Google no Antigravity CLI (`agy`) e no Gemini Web/App com niveis de raciocinio (`low`, `medium`, `high`, `xhigh`). |

## Atalhos Rapidos do Roteador (`jarvis:<comando>`)

- **Engenharia:** `jarvis:orientacao`, `jarvis:revisao`, `jarvis:debug`, `jarvis:api`, `jarvis:modelos`, `jarvis:git`
- **Produtividade e Pesquisa:** `jarvis:hoje`, `jarvis:agenda`, `jarvis:email`, `jarvis:drive`, `jarvis:nota`, `jarvis:tasks`, `jarvis:pesquisa`, `jarvis:artigos`, `jarvis:design`, `jarvis:midia`
- **Menu:** `jarvis:ajuda`

## Como Implementar em um Novo PC

1. Clone este repositorio em uma pasta fixa (exemplo recomendado: `~/Projetos/agy_skill`):
   ```bash
   git clone https://github.com/Matheus-dCastro/agy_skill.git ~/Projetos/agy_skill
   ```
2. Abra o Antigravity dentro do repositorio clonado (ou aponte para ele) e envie o comando:
   ```text
   implemente as skills seguindo as regras q tem no arquivo rule.md
   ```
3. O agente ira registrar `<repo>/skills` em `~/.gemini/config/skills.json`, limpar duplicatas locais, instalar automaticamente os **15 plugins** padrao (`gmail`, `gcalendar`, `gdrive`, `gdocs`, `gsheets`, `gslides`, `scientific-literature`, `canva`, `parallel`, `context7`, `postman`, `chrome-devtools-plugin`, `modern-web-guidance-plugin`, `gemini-api`, `google-antigravity-sdk`) e validar o ambiente (Obsidian vault, `obsidian` CLI, `gh`, `gws` e MCPs no Ubuntu 26.04).
4. Por fim, digite `/plugin` no Antigravity CLI para concluir o login OAuth nos plugins que exigem conta (voce pode escolher a conta Google que desejar).

## Como Atualizar as Skills

Como o `~/.gemini/config/skills.json` aponta diretamente para a pasta `skills/` deste repositorio, basta atualizar com Git em qualquer PC:

```bash
git pull
```

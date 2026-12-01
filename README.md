# agy_skill

Repositorio pessoal de skills sincronizadas para o **Antigravity** (`agy` CLI e Antigravity App), preparado para funcionar de forma padronizada entre **Ubuntu 26.04** e **Windows**.

## Estrutura do Repositorio

```text
agy_skill/
├── README.md
├── rule.md                  # Regras de instalacao automatica para agentes em PCs novos
└── skills/
    ├── agentes/SKILL.md     # Tabela atualizada de modelos Google e niveis de raciocinio
    ├── jarvis/SKILL.md      # Secretario pessoal (Obsidian-first + Suite Google completa + Ubuntu 26.04)
    └── orientador/SKILL.md  # Analise de projeto, plano detalhado em .md e mentoria sem gerar codigo
```

## Skills Disponiveis

| Skill | Gatilhos | Descricao |
| :--- | :--- | :--- |
| **`orientador`** | `orientador`, `orientacao`, `/orientador` | Analisa o codigo completo do projeto, guia passo a passo nas tasks e gera um plano detalhado em `.md`, sem implementar nem mostrar codigo (salvo pedido explicito). |
| **`agentes`** | `agentes`, `listar agentes`, `tabela de modelos`, `/agentes` | Exibe a tabela de referencia atualizada dos modelos Google no Antigravity CLI (`agy`) e no Gemini Web/App com niveis de raciocinio (`low`, `medium`, `high`, `xhigh`). |
| **`jarvis`** | `Jarvis`, `/jarvis` | Secretario pessoal integrado a **Suite Google completa** (Workspace: Agenda, Tasks, Keep, Gmail, Drive, Docs, Sheets, Slides; Contatos; Google Fotos; Servicos de busca; YouTube; YouTube Music; Gemini Notebook; Verify AI) alem de Canva e GitHub, adaptado ao **Ubuntu 26.04** e priorizando o **Obsidian** para notas (sempre perguntando a pasta do vault). |

## Como Implementar em um Novo PC

1. Clone este repositorio em uma pasta fixa (exemplo recomendado: `~/Projetos/agy_skill`):
   ```bash
   git clone https://github.com/Matheus-dCastro/agy_skill.git ~/Projetos/agy_skill
   ```
2. Abra o Antigravity dentro do repositorio clonado (ou aponte para ele) e envie o comando:
   ```text
   implemente as skills seguindo as regras q tem no arquivo rule.md
   ```
3. O agente ira registrar `<repo>/skills` em `~/.gemini/config/skills.json`, limpar eventuais duplicatas locais, instalar automaticamente os plugins padrao (`gmail`, `gcalendar`, `gdrive`, `gdocs`, `gsheets`, `gslides`, `scientific-literature`, `canva`, `parallel`) e validar o ambiente (Obsidian vault, `obsidian` CLI, `gh`, `gws` e MCPs no Ubuntu 26.04).
4. Por fim, digite `/plugin` no Antigravity CLI para concluir o login OAuth nos plugins instalados que exigem conta (voce pode escolher a conta Google que desejar).

## Como Atualizar as Skills

Como o `~/.gemini/config/skills.json` aponta diretamente para a pasta `skills/` deste repositorio, basta atualizar com Git em qualquer PC:

```bash
git pull
```

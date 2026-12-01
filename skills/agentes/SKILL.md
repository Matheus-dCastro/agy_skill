---
name: agentes
description: >-
  Exibe a tabela fixa de referencia dos modelos Google atualizados disponiveis no Antigravity CLI (agy)
  e na interface Web/App do Gemini (Gemini 4 Hydrogen, Neon, Carbon, Orchestrator e legado), detalhando
  o melhor uso e o comportamento em cada nivel de raciocinio (low, medium, high, xhigh). Use sempre
  que o usuario digitar "agentes", "listar agentes", "tabela de modelos", "qual modelo usar",
  "jarvis:modelos", "jarvis:agentes" ou pedir ajuda para escolher o modelo e o nivel de pensamento ideal no CLI ou na Web.
---

# Agentes - Guia de Modelos Google e Niveis de Raciocinio

Esta skill fornece sempre a mesma tabela padronizada e atualizada de referencia para escolher o modelo Google e o nivel de pensamento (`Effort` no Antigravity CLI ou `Nivel de raciocinio` no Gemini Web/App).

## Quando Usar

- O usuario digitar **"agentes"**, **"listar agentes"**, **"tabela de modelos"**, **"qual modelo usar"**, **"jarvis:modelos"** ou **"jarvis:agentes"**.
- O usuario perguntar para que serve cada modelo do Google no Antigravity CLI (`agy`) ou no Gemini Web/App.
- O usuario pedir ajuda para escolher qual modelo e qual nivel de raciocinio ativar para uma tarefa.

## Instrucoes de Execucao

1. Sempre reproduza exatamente a tabela abaixo na integra, mantendo todas as colunas, modelos e descricoes sem resumir ou alterar a estrutura.
2. Caso o usuario apenas digite `"agentes"` ou peca a tabela, entregue apenas a tabela e a legenda rapida abaixo, sem textos longos adicionais.
3. Caso o usuario tambem descreva uma tarefa especifica no mesmo comando (exemplo: `"agentes - quero refatorar minha API"`), exiba a tabela fixa primeiro e adicione ao final uma recomendacao curta de 1 a 2 linhas apontando o modelo e o nivel ideal para aquele caso.

## Tabela Padrao de Referencia

| Ambiente | Modelo | Melhor Uso | Pensamento Baixo (`low`) | Pensamento Medio (`medium`) | Pensamento Alto (`high` / `xhigh` / Max) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CLI (`agy`)** | **Gemini 4 Hydrogen** | Modelo rapido do dia a dia (substituto do antigo `3.8 Flash`): edicoes pontuais, scripts, testes unitarios, prototipagem e debugging iterativo (janela de 1M tokens). | Resposta quase instantanea para comandos triviais, boilerplate e ajustes simples economizando cota. | Equilibrio agil para implementar funcionalidades rotineiras e correcoes cotidianas no codigo. | Em `high` entrega analise consistente; em `xhigh` alcanca profundidade proxima aos modelos frontier gastando menos tempo. |
| **CLI (`agy`)** | **Gemini 4 Neon** | "Fast frontier" equilibrado (entre Hydrogen e Carbon): engenharia complexa, refatoracao multi-arquivo, revisao tecnica e fluxos agenticos em producao. | Pouco indicado para tarefas simples (prefira `4 Hydrogen` em `low`/`medium` para poupar cota). | Ritmo solido para codigo exigente, mapeamento de repositorio e analise estruturada sem lentidao excessiva. | Em `high` e `xhigh` une planejamento arquitetural rigoroso e verificacao de edge cases com ciclos mais rapidos que o Carbon. |
| **CLI (`agy`)** | **Gemini 4 Carbon** *(Ultra / Flagship)* | Raciocinio de fronteira maximo: sessoes agenticas longas, redesenho arquitetural completo, seguranca critica, `/swarm` e bugs dificeis. | Nao recomendado: consome cota alta sem aproveitar a profundidade analitica do modelo. | Raciocina mais fundo e com menos falhas tecnicas em problemas criticos gastando menos tempo que `high`. | Teto no CLI (`high`): verificacao exaustiva de fronteiras e dependencias antes de editar codigo critico. |
| **CLI (`agy`)** | **Orchestrator** *(Neon / Carbon / Argon)* | Demandas grandes de ponta a ponta (features completas, modulos inteiros e projetos do zero) com planejamento + execucao separados. | Reduz a profundidade da fase de planejamento antes de delegar a execucao ao `4 Hydrogen`. | Permite equilibrar custo e controle; no `/model` e possivel ajustar separadamente o `Effort` de `Planner` e `Executor`. | Padrao recomendado (`high`): `Neon` ou `Carbon` (ou preset legado `Argon`) planeja a arquitetura e `4 Hydrogen` executa e testa rapido. |
| **Web / App** | **Gemini 4 Hydrogen** *(Rapido / Uso diario)* | Uso geral versatil (substituiu o `3.8 Flash`): estudos, escrita, brainstorming, leitura de PDFs/imagens, tarefas e codigo rapido. | Conversa fluida e direta para duvidas rapidas, traducoes, formatacao e rascunhos iniciais. | Melhor equilibrio diario para explicar conceitos, resumir materiais extensos e prototipar. | Ativa raciocinio profundo mantendo otima velocidade para questoes exigentes sem lentidao. |
| **Web / App** | **Gemini 4 Neon** *(Pro / Equilibrado)* | Programacao avancada, sintese de documentos densos, ciencia de dados e analises tecnicas/juridicas estruturadas (planos Pro/Ultra). | Respostas tecnicas diretas quando voce ja conhece o caminho e quer validar rapido. | Analisa problemas estruturados, cruza fontes e escreve codigo limpo com boa verificacao. | Testa hipoteses passo a passo antes de responder, entregando rigor proximo ao Carbon em menos tempo. |
| **Web / App** | **Gemini 4 Carbon** *(Raciocinio profundo - Ultra)* | Pesquisa cientifica avancada, provas matematicas complexas, arquitetura de sistemas criticos e tarefas de longo horizonte (plano Ultra). | Pouco vantajoso: desperdicio de capacidade analitica e limite de uso para pedidos simples. | Alta precisao em modelagem complexa, revisao profunda e problemas multidisciplinares. | Teto maximo de raciocinio e autoverificacao antes de entregar a resposta final. |
| **Web / App** | **Auto & Legado** *(3.5 Flash-Lite / 3.1 Pro)* | `Auto` roteia dinamicamente entre `Hydrogen`, `Neon` e `Carbon`; `3.5 Flash-Lite` e `3.1 Pro` ficam para compatibilidade de baixo custo/API. | `3.5 Flash-Lite` entrega latencia minima para lotes repetitivos e extracao simples. | `Auto` ajusta o esforco automaticamente conforme o prompt para preservar sua cota diaria. | Para raciocinio maximo na Web atual, selecione manualmente `4 Neon` ou `4 Carbon` no seletor de modelos. |

### Regra de Ouro de Escolha

- **Velocidade e economia de cota:** `Gemini 4 Hydrogen` (`low` ou `medium`) no CLI ou Web (e `3.5 Flash-Lite` via API para alto volume).
- **Melhor custo-beneficio geral no dia a dia:** `Gemini 4 Hydrogen` (`medium`, `high` ou `xhigh`).
- **Codigo complexo e analise avancada sem lentidao:** `Gemini 4 Neon` (`medium`, `high` ou `xhigh`).
- **Demandas grandes multi-arquivo no CLI:** `Orchestrator (Neon)` ou `Orchestrator (Carbon)`.
- **Precisao maxima em arquitetura e problemas criticos:** `Gemini 4 Carbon` (`high`).
- **Nota do CLI (`agy models`):** no terminal tambem estao disponiveis `Claude Opus 5.5` e `Claude Sonnet 5.5` (`low`, `medium`, `high`), e `Gemini 4 Argon` permanece apenas dentro do preset `Orchestrator (Argon)` (nao mais como modelo avulso).

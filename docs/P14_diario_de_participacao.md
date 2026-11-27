---
title: "P14 – Diário de participação"
subtitle: "Simulador de Empréstimo – Projeto Integrado P2 – TQS 2026"
---

# 1. Diário (Apêndice L)

> **Preenchimento pelo grupo.** O manual pede que o diário seja mantido ao longo do semestre e que cada linha corresponda a uma atividade real com evidência. **Não invente entradas.** As linhas abaixo já trazem apenas o que tem evidência verificável (commits e arquivos). Complete o responsável e os colaboradores e acrescente as atividades reais do semestre.

| Data | Atividade | Responsável principal | Colaboradores | Tempo | Evidência |
|---|---|---|---|---|---|
| «PREENCHER» | Versão 1.0 do sistema, primeiro relatório de QA e 15 casos (CT01–CT15) | «PREENCHER» | | | `v1.0/` (commit `1aa6f8d`) |
| 19/11/2026 | Evolução v2.0 (API REST, persistência, histórico, logout) | Jonathans David da Silva P Jr | Assistente de IA (apoio) | | commit `8e64f72` |
| 19/11/2026 | Suítes unitária, API, Postman, Selenium, não funcionais e pipeline CI | Pedro Henrique Teixeira Moroni | Guilherme de Oliveira Lazari (não funcionais e pipeline); Assistente de IA (apoio) | | commit `1977789` |
| 19/11/2026 | Catálogo de 33 casos; execuções C0 (v1.0) e C1 (v2.0) com capturas; linha de base de qualidade | Lucas Soares de Almeida | Guilherme de Oliveira Lazari (linha de base de qualidade); Assistente de IA (apoio) | | commit `8331ee9`; `resultados/execucoes/` |
| 19/11/2026 | Correções BUG-001, 002, 003 e 005 com reteste | Lucas Soares de Almeida | Pedro Henrique Teixeira Moroni; Assistente de IA (apoio) | | commits `59502b6`, `f69ffc3`, `9e18b69`, `71040c7` |
| 19/11/2026 | TDD RF-11 (RED/GREEN/REFACTOR) e versão 2.1.0 | Pedro Henrique Teixeira Moroni | Assistente de IA (apoio) | | commits `a44e590`, `263e841`, `ab1b0f7`, `b99bb99` |
| 19/11/2026 | Ciclo C2 (reteste/regressão), CT-34, sessão exploratória, métricas e documentos | Lucas Soares de Almeida | Guilherme de Oliveira Lazari (métricas); Jonathans David da Silva P Jr (documentos); Assistente de IA (apoio) | | commit `3c50ab2` e seguintes; `docs/` |
| «PREENCHER» | Execução da aceitação com representante (AC-01 a AC-04) | «PREENCHER» | «representante» | | P09, seção 1.1 |
| 19/11/2026 | Repositório publicado, pipeline executado no GitHub (falha de ambiente Node 20 corrigida, falha controlada e execução aprovada) e 5 issues registradas | Guilherme de Oliveira Lazari | Jonathans David da Silva P Jr |  | https://github.com/tathans-js/simulador-emprestimo – links no P11 |
| «PREENCHER» | Revisão final, gravação do vídeo e montagem do Drive | «PREENCHER» | | | pasta 14 e 16 |

# 2. Contribuição de cada integrante

Divisão do trabalho conforme confirmada pelo grupo.

| Integrante (RA) | Papel | Contribuição |
|---|---|---|
| Jonathans David da Silva P Jr (23110246) | Coordenação e planejamento | Plano de testes (P03): estratégia em pirâmide, níveis, critérios de entrada, saída e suspensão, cronograma. Requisitos e riscos (P02): 15 requisitos e 12 riscos priorizados. Ficha do sistema (P01) e evolução da v1.0 para a v2.0 (interface + API + arquivo JSON). Integração do relatório final (P12), README e montagem da pasta do Drive. |
| Lucas Soares de Almeida (23210133) | Análise e execução manual | Catálogo de 34 casos (CT-01 a CT-34) com partição de equivalência, valor limite, tabela de decisão e estados. Execução dos ciclos C0, C1 e C2 (96 execuções com capturas). Registro dos defeitos BUG-001 a BUG-005 (P07) e das observações exploratórias OBS-01 a OBS-03. Matriz de rastreabilidade e cenários de aceitação AC-01 a AC-04 (P09). |
| Pedro Henrique Teixeira Moroni (23110956) | Automação de testes | 18 testes unitários das regras, 12 testes de integração da API, coleção Postman (12 requisições, 24 asserções) com Newman e 9 testes Selenium ponta a ponta. Ciclo TDD do RF-11: RED `a44e590`, GREEN `263e841`, REFACTOR `ab1b0f7`. |
| Guilherme de Oliveira Lazari (23110982) | Qualidade, métricas e CI/CD | Pipeline do GitHub Actions (`ci.yml`) e script local equivalente (falha em `1977789`, aprovação em `b99bb99`). 9 testes não funcionais. Análise de qualidade com ESLint e cobertura (31 → 10 avisos; 92,6% → 93,8% de linhas). Métricas, gráficos e planilhas (P10) e plano de melhoria M-01 a M-07 (P11). |
| João Vitor Honório («PREENCHER: RA») | «PREENCHER: papel» | «PREENCHER: contribuição» |

# 3. Divisão das pendências até a entrega

Distribuição planejada das tarefas que ainda precisam ser feitas (item 4.2). Ao concluir cada uma, registre-a no diário acima com data e evidência.

| Tarefa pendente | Responsável | Apoio |
|---|---|---|
| Pedir autorização ao professor: grupo de 5 integrantes, mudança v1.0 → v2.0 e ESLint no lugar do SonarQube | Jonathans David da Silva P Jr | todos |
| ~~Criar o repositório no GitHub e executar o pipeline (falha + correção)~~ – concluído em 19/11/2026 | Guilherme de Oliveira Lazari | Pedro Henrique Teixeira Moroni |
| ~~Abrir as 5 issues no GitHub com o conteúdo do P07~~ – concluído em 19/11/2026 | Lucas Soares de Almeida | Jonathans David da Silva P Jr |
| Conduzir a aceitação AC-01 a AC-04 com representante de outro grupo e registrar no P09 | Lucas Soares de Almeida | Guilherme de Oliveira Lazari |
| Gravar o vídeo de contingência (Demos A, B e C do roteiro) | Pedro Henrique Teixeira Moroni | Guilherme de Oliveira Lazari |
| Revisar os documentos, atualizar o sumário no Word, preencher o comprovante e subir no Drive | Jonathans David da Silva P Jr | todos |
| Ensaiar a apresentação (cada integrante precisa saber explicar todos os produtos) | todos | — |

# 4. Declaração final do grupo (Apêndice M)

Declaramos que os arquivos entregues representam o trabalho efetivamente realizado pelo grupo, que as execuções e métricas são reais, que os dados utilizados são fictícios e que respeitamos as autorizações, licenças e orientações da disciplina.

Integrante 1: Jonathans David da Silva P Jr (RA 23110246) ______________________ Data: ____/____/________

Integrante 2: Lucas Soares de Almeida (RA 23210133) ______________________ Data: ____/____/________

Integrante 3: Pedro Henrique Teixeira Moroni (RA 23110956) ______________________ Data: ____/____/________

Integrante 4: Guilherme de Oliveira Lazari (RA 23110982) ______________________ Data: ____/____/________

Integrante 5: João Vitor Honório (RA «PREENCHER: RA») ______________________ Data: ____/____/________

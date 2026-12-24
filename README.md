# Scripts para Teoria de Linguagens

Repositório voltado à mineração, curadoria, auditoria e análise de um corpus de letras musicais em português (1.150 faixas distribuídas em listas por gênero), integrando scripts em TypeScript, motores multilíngues de identificação e mascaramento de palavrões por expressões regulares (TypeScript, Julia, Java e C#) e pipeline analítico em Python.

---

## Visão Geral da Estrutura

| Diretório / Arquivo | Descrição |
| :--- | :--- |
| `lyrics-list/` | Catálogos JSON por gênero musical (`funk-list.json`, `rap-list.json`, `rock-list.json`, `sertanejo-list.json`, `trap-list.json`, `trap-extra-list.json`). |
| `lyrics-data/` | Dados minerados do corpus: letras em texto puro (`lyrics/{id}.txt`) e metadados técnicos (`metadata/{id}.json`). |
| `scripts/` | Serviços e CLIs em TypeScript para extração, sanitização, auditoria, busca por regex, análise de incidência lexical e detecção de duplicatas. |
| `lib/` | Módulos compartilhados (`lyrics-corpus.ts`, `spotify-api-client.ts`, `word-filters.ts`) e catálogos estáticos (`ignore-words.json` e `swear-words.json`). |
| `util/` | Utilitários auxiliares de manutenção (atribuição de IDs, preenchimento de artistas e consultas à API do Spotify). |
| `analysis/` | Implementações de mascaramento de palavrões e benchmark de linearidade $O(n)$ com fatoração por Trie em `typescript/`, `julia/`, `java/` e `csharp/`. |
| `data-analysis/` | Orquestrador do pipeline (`runAnalysisPipeline.py`), construtor de datasets (`buildDatasets.py`), datasets consolidados (`datasets/`) e notebooks Jupyter (`swearWordsDataAnalysis.ipynb`, `jupyterTests.ipynb`). |
| `docs/` | Documentação técnica, diretrizes de código, diagramas (`docs/diagrams/`), planejamentos (`docs/planning/`) e relatórios (`docs/reports/`). |
| `index.html` | Interface web estática (Vue 3 + Bootstrap 5) para inspeção de métricas de completude e consulta do catálogo em `lyrics-list/`. |

---

## Documentação Técnica

As especificações de arquitetura, esquemas de dados, regras de negócio e diretrizes por linguagem estão centralizadas em `docs/`:

- [Instalação, Ambiente e Testes (`docs/SETUP.md`)](docs/SETUP.md): requisitos de ambiente, instalação de dependências e procedimentos de validação.
- [Arquitetura e Diretórios (`docs/ARCHITECTURE.md`)](docs/ARCHITECTURE.md): organização detalhada dos diretórios, scripts e fluxo de vida dos metadados.
- [Esquema de Dados e Atributos (`docs/DATA-SCHEMA.md`)](docs/DATA-SCHEMA.md): contrato dos arquivos de `lyrics-list/`, `lyrics-data/` e datasets analíticos.
- [Regras de Negócio (`docs/BUSINESS-RULES.md`)](docs/BUSINESS-RULES.md): critérios de integridade, cascata de provedores, sanitização e regras de detecção/mascaramento.
- [Regras de Commit (`docs/COMMIT-RULES.md`)](docs/COMMIT-RULES.md): padrão Conventional Commits adotado no projeto.
- [Changelog (`docs/CHANGELOG.md`)](docs/CHANGELOG.md): histórico de alterações e entregas.

### Diretrizes de Codificação por Linguagem

- [TypeScript / JavaScript (`docs/CODING-GUIDELINES-JS.md`)](docs/CODING-GUIDELINES-JS.md)
- [Julia (`docs/CODING-GUIDELINES-JULIA.md`)](docs/CODING-GUIDELINES-JULIA.md)
- [Python (`docs/CODING-GUIDELINES-PY.md`)](docs/CODING-GUIDELINES-PY.md)
- [Java (`docs/CODING-GUIDELINES-JAVA.md`)](docs/CODING-GUIDELINES-JAVA.md)
- [C# (`docs/CODING-GUIDELINES-CSHARP.md`)](docs/CODING-GUIDELINES-CSHARP.md)

---

## Pré-requisitos

- **Node.js 20 LTS+** e **npm 10+** (para scripts TypeScript executados via `tsx`).
- **Python 3.10+** com as dependências de [`requirements.txt`](requirements.txt) (`numpy`, `pandas`, `matplotlib`) para a camada de análise de dados.
- Para executar o pipeline completo multilíngue (`npm run analyze:all`): **Julia 1.10+**, **Java JDK 21+** e **.NET SDK 8.0+**.

Consulte [`docs/SETUP.md`](docs/SETUP.md) para o passo a passo completo de instalação.

---

## Instalação e Início Rápido

```bash
# Dependências Node.js / TypeScript
npm install

# Dependências Python (camada data-analysis)
pip install -r requirements.txt
```

### Comandos Disponíveis (`package.json`)

| Comando | Descrição |
| :--- | :--- |
| `npm run extract` | Executa o pipeline mestre de extração de metadados e letras (`scripts/pipeline-extractor.ts`). |
| `npm run audit` | Gera relatório de completude entre `lyrics-list/` e `lyrics-data/`. |
| `npm run audit:sync` | Executa a auditoria e sincroniza a flag `complete` nos JSONs de `lyrics-list/`. |
| `npm run duplicates` | Identifica colisões de ID e faixas duplicadas no corpus. |
| `npm run duplicates:replace` | Substitui ocorrências duplicadas por placeholders pendentes, preservando backup. |
| `npm run fill:slots` | Assistente interativo para preenchimento de vagas pendentes a partir de URLs do Spotify. |
| `npm run search:lyrics` | Busca termos e expressões regulares (inclusive em modo elástico) no corpus de letras. |
| `npm run incidence:words` | Analisa a incidência lexical do corpus (`--limit=600` por padrão). |
| `npm run verify:lyrics -- <N> [genero]` | Testa a extração de letras por amostragem aleatória. |
| `npm run lookup:lyrics -- "<musica>" "<artista>"` | Consulta pontual de letra nos provedores configurados. |
| `npm run lookup:metadata -- "<musica>" "<artista>"` | Consulta pontual de metadados musicais. |
| `npm run sanitize:lyrics` | Remove marcadores temporais LRC residuais das letras salvas (suporta `--dry-run`). |
| `npm run analyze:all` | Executa as 4 engines (`Julia`, `TypeScript`, `Java`, `C#`), valida paridade MD5 e reconstrói os datasets em `data-analysis/datasets/`. |

Para mascaramento pontual de uma faixa no terminal em Julia:

```bash
julia analysis/julia/terminalLyricsCensor.jl 98001
```

# R5 - AG - Teoria de Linguagens

> Relatório técnico e metodológico da Frente de Trabalho 2 (Implementação do Código e Engenharia de Dados) para o artigo de pesquisa "Da Teoria dos Autômatos à Prática: Mascaramento de Obscenidades em Letras Musicais com Expressões Regulares e Análise Comparativa de Desempenho".

---

## 1. Revisão dos Critérios de Completude e Primazia do Objeto Textual

A regra original de controle de estado do pipeline condicionava a atribuição de `complete: true` ao preenchimento cumulativo dos metadados fonográficos e do corpo lírico. Essa modelagem gerou uma distorção analítica: faixas com letras validadas e gravadas em disco permaneciam classificadas com o estado `complete: false` quando serviços de catálogo (MusicBrainz ou iTunes) não retornavam metadados técnicos secundários (como ISRC ou selo fonográfico).

Para a pesquisa em teoria de autômatos e processamento de linguagem natural, o texto da letra é o objeto de estudo primário. Os metadados técnicos atuam como identificadores contextuais de suporte.

O critério de integridade foi invertido em `scripts/pipeline-extractor.ts`, `docs/BUSINESS-RULES.md` e `docs/DATA-SCHEMA.md`:
- Registros com arquivo textual presente em `/lyrics-data/lyrics/{id}.txt` e validados pelo sanitizador passam a receber `complete: true`, independentemente da completude do arquivo JSON de metadados.
- O estado numérico `complete: 1` passou a indicar faixas com metadados persistidos, mas com ausência estrita da lírica (seja por inexistência nos provedores ou descarte pelo filtro de idioma).

Com o ajuste, o auditor `scripts/dataset-audit.ts` executou a sincronização atômica (`--sync`), promovendo 15 faixas com lírica íntegra e metadados parciais para o estado concluído, elevando o total de faixas ativas e utilizáveis da base de dados para 999 registros.

---

## 2. Auditoria, Detecção e Isolamento de Redundâncias no Corpus

Com a expansão do catálogo para além de 1.100 registros em seis listas de gênero (`funk`, `rap`, `rock`, `sertanejo`, `trap` e `trap-extra`), a ingestão acumulou duplicidades cadastrais decorrentes de regravações, faixas homônimas compartilhadas entre coletâneas e lançamentos simultâneos categorizados em mais de uma lista.

Para mapear e sanar o problema sem comprometer a integridade referencial dos arquivos físicos, desenvolveu-se o script auditor `scripts/duplicate-verifier.ts`.

### 2.1 Critérios de Detecção e Classificação

O algoritmo opera em três níveis de verificação sobre o conjunto completo de listas:

1. **Colisões de Identificador Único**: detecção de anomalias em que o mesmo identificador numérico foi atribuído a músicas distintas em listas diferentes.
2. **Duplicidades Intra-gênero**: faixas repetidas dentro do mesmo arquivo de lista (`same-genre`), agrupadas a partir do título limpo (`sanitizeTitle`) e do artista primário normalizado (`primaryArtist`).
3. **Duplicidades Inter-gênero**: faixas idênticas distribuídas entre arquivos de gêneros distintos (`cross-genre`), como uma obra presente concomitantemente em `trap-list.json` e `rap-list.json`.

O script incorpora comparação por similaridade (*fuzzy matching* via `--fuzzy`), identificando pares cuja divergência decorria apenas de pontuações, menções a participações no título ou grafias secundárias.

### 2.2 Política de Substituição e Quarentena de Arquivos Físicos

A execução do auditor localizou 40 ocorrências redundantes distribuídas entre duplicatas diretas e cruzadas. A eliminação desordenada desses registros causaria falhas de integridade nos scripts de análise que esperavam índices contínuos.

Para solucionar o entrave, instituiu-se o procedimento automatizado de substituição (`--replace`):
- A primeira ocorrência cronológica de cada obra foi preservada como registro canônico do corpus.
- As 40 ocorrências secundárias e terciárias tiveram seus dados cadastrais em `/lyrics-list` resetados para o formato de vaga reservada:
  - `name`: `"Substituir faixa #{ID}"`
  - `artists`: `"Adicionar artista"`
  - `complete`: `false`
- Para impedir que arquivos físicos órfãos gerassem falsos positivos em auditorias de disco, os 40 arquivos de metadados (`/lyrics-data/metadata/{id}.json`) e os 38 arquivos de texto lírico (`/lyrics-data/lyrics/{id}.txt`) atrelados às redundâncias foram movidos para o diretório de quarentena `/lyrics-data/backup-duplicates/`.

---

## 3. Contingência contra Limitações de Cota e Erro HTTP 429 na API do Genius

Durante a execução em lote da extração de letras, o serviço Genius passou a rejeitar requisições com o código de erro HTTP 429 (Too Many Requests), decorrente da exaustão de cotas da chave de API e do limite de requisições concorrentes por IP. A indisponibilidade paralisava o pipeline sempre que o LRCLIB não localizava a obra, impedindo a coleta em faixas de rap e trap nacional onde o Genius possui maior cobertura.

Em `scripts/lyrics-service.ts`, implementou-se um mecanismo de contingência em dois estágios:

```
Requisição Inicial (API Oficial Genius com Bearer Token)
                       |
               [HTTP 429 / Erro]
                       v
Fallback Público: https://genius.com/api/search/multi?q={termo}
                       |
            [Localização da URL Canônica]
                       v
Raspagem Direta da Árvore DOM (Parser com Profundidade Balanceada)
```

1. O cliente monitora a resposta da API oficial (`https://api.genius.com/search`). Caso ocorra falha de autenticação, resposta nula ou bloqueio por limite de requisições (429), o módulo aciona o endpoint público de busca interna do Genius (`https://genius.com/api/search/multi`).
2. A consulta pública é executada sequencialmente utilizando duas variações de termo: a concatenação `artista primário + título limpo` e o `título limpo` isolado.
3. Ao identificar o resultado correto na seção de canções (`song` ou `top_hit`), o extrator recupera a URL canônica da página e executa a raspagem do corpo lírico diretamente no documento HTML, contornando o bloqueio de tokens de aplicação.

A contingência garantiu a continuidade das extrações mesmo em momentos de esgotamento total da cota de desenvolvedor.

---

## 4. Ingestão Automatizada e Substituição Atômica de Vagas (`track-slot-filler.ts`)

O preenchimento das 40 vagas decorrentes da remoção de duplicatas exigia inicialmente a edição manual dos arquivos JSON ou a digitação de títulos e artistas via terminal. Esse fluxo manual gerava três gargalos: lentidão operacional, erros de digitação nos nomes de faixas e risco de reinserir músicas já existentes em outros pontos da base.

Para sanar o problema, desenvolveu-se o assistente interativo `scripts/track-slot-filler.ts`, que integra o consumo da API do Spotify (`lib/spotify-api-client.ts`) à cascata de extração do projeto.

### 4.1 Consumo por URLs de Listas de Reprodução e Álbuns

O operador fornece o gênero de destino e a URL pública de um álbum ou lista de reprodução do Spotify. O script executa as seguintes etapas:
1. Faz a leitura remota das faixas via API e descarta automaticamente qualquer faixa cujo título limpo e artista primário já constem no índice global do corpus, prevenindo novas duplicidades.
2. Identifica os registros elegíveis para preenchimento. O escopo contempla as vagas reservadas (`"Substituir faixa #{ID}"`), faixas totalmente incompletas (`complete: false`) e faixas parciais sem lírica (`complete: 1`).
3. Para cada faixa candidata da fila, executa consultas em memória aos serviços de metadados (MusicBrainz, iTunes, Deezer) e de lírica (LRCLIB, Genius, lyrics.ovh), apresentando ao operador um resumo cadastral prévio antes de qualquer gravação física.

### 4.2 Persistência e Limpeza de Arquivos Obsoletos

Ao receber a confirmação do operador (`S`), o script executa uma transação atômica em disco:
- Quando a substituição incide sobre faixas incompletas ou parciais pré-existentes, os arquivos físicos anteriores (`/lyrics-data/metadata/{id}.json` e `/lyrics-data/lyrics/{id}.txt`) são removidos do disco.
- Os novos arquivos definitivos de metadados e de texto lírico são gravados de imediato com a chave do registro (`{id}`).
- O registro correspondente no arquivo JSON de `/lyrics-list/` é atualizado a quente, gravando o título oficial, a relação completa de artistas, a URL de origem no vetor `source` e o estado final de completude (`true` quando há letra, `1` para metadados exclusivos ou `false` em caso de pendência).

O processo eliminou a entrada manual de texto e garantiu que todas as novas faixas inseridas no corpus passem pelos filtros de similaridade, idioma e desambiguação antes da persistência.

---

## 5. Aprimoramento da Interface de Exploração e Métricas (`index.html`)

A interface monólita em Bootstrap 5.3 e Vue 3, utilizada para o acompanhamento visual do corpus de 1.150 faixas, recebeu melhorias de usabilidade e navegação:

### 5.1 Ordenação Bidirecional de Tabelas

A ordenação estática limitava a localização rápida de gargalos na base. Implementou-se um mecanismo de ordenação bidirecional (ascendente e descendente) acionado por cabeçalho em todas as tabelas:
- Na tabela "Detalhamento por Gênero": ordenação por nome do gênero (alfabética) e pelas colunas quantitativas de faixas (Total, Completo, Só Metadados, Só Letra, Nenhum e percentual de Concluído).
- Na tabela "Consulta Global de Músicas": ordenação por ID numérico, título, lista de artistas, gênero musical e estado textual de completude.
- O componente reutilizável `SortButton` foi unificado na interface, exibindo o ícone neutro `bi-arrows-expand` quando inativo e setas direcionais (`bi-arrow-up` / `bi-arrow-down`) quando ativo, reiniciando a paginação para a página 1 a cada mudança de critério.

### 5.2 Navegação Contextual entre Métricas e Consulta Global

Na tabela de resumo estatístico por gênero, o link presente sobre o nome de cada gênero musical continha um marcador de desenvolvimento pendente (`TODO`). A ação foi conectada ao método `setTabAndGenre('search', genre.key)`.

Ao clicar sobre um gênero na tabela de métricas:
1. A interface alterna a visualização para a aba de Consulta Global.
2. O filtro suspenso de gêneros é atualizado para o item selecionado.
3. Os filtros residuais de status de completude e o campo textual de busca (`searchQuery`) são limpos.
4. O índice de paginação é reiniciado para a primeira página, permitindo inspeção direta das faixas pertencentes àquela categoria taxonômica.

---

>[!CAUTION]
>Atualizar!

## 6. Mecanismo de Busca por Expressões Regulares (`lyrics-regex-search.ts`) e Compatibilização de Ambientes

Como preparação para a etapa empírica do artigo científico, referente ao reconhecimento e mascaramento de termos e padrões obscenos nas canções, desenvolveu-se o serviço de busca textual `scripts/lyrics-regex-search.ts`.

O utilitário carrega os 1.079 arquivos de texto lírico presentes em `/lyrics-data/lyrics/`, cruza os identificadores com o catálogo estruturado de `/lyrics-list/` e executa a varredura a partir de expressões regulares ou palavras-chave literais. O relatório emitido calcula a taxa de difusão percentual (fração de canções do gênero que contêm ao menos uma ocorrência do padrão), a densidade média de aparições e os trechos contextuais com indicação do número da linha.

Durante a implantação e homologação do script, identificou-se um conjunto de conflitos relacionados aos interpretadores de linha de comando no ambiente Windows.

### 6.1 Tratamento do Separador de Parâmetros no PowerShell

No Windows PowerShell, o delimitador duplo traço (`--`) é uma palavra-chave reservada do interpretador que demarca o término de parâmetros de *cmdlets*. 

Ao executar chamadas através do gerenciador de pacotes:
```powershell
npm run search:lyrics -- "/\bpadrao\b/" --genre=rap --all
```
O PowerShell descartava silenciosamente o token `--`. O comando repassado ao executável do npm continha diretamente as opções `--genre=rap` e `--all`. Como o npm não encontrava o separador, interpretava esses argumentos como configurações internas do próprio utilitário e abortava a execução com o código de erro `EUNKNOWNCONFIG` (*Unknown cli flag: --genre*).

### 6.2 Prevenção contra Conversão de Caminhos POSIX no Git Bash (MSYS2)

No Git Bash, a camada de emulação MSYS intercepta qualquer argumento iniciado por barra (`/`) e o converte automaticamente para um caminho de arquivo absoluto do sistema operacional Windows. Adicionalmente, o interpretador Bash processa a contrabarra (`\`) dentro de aspas duplas como caractere de escape, descartando-a antes de repassar o argumento ao processo filho.

Quando a busca era disparada no Git Bash com a sintaxe:
```bash
npm run search:lyrics -- "/\btermo\b/" --genre=trap-extra --all
```
O interpretador convertia a barra inicial no diretório de instalação do Git (`C:/Program Files/Git/`) e suprimia a contrabarra de escape (`\b` tornando-se `b`). O processo Node.js recebia a cadeia `C:/Program Files/Git/btermob/` e buscava essa sequência literal dentro das letras, resultando em zero correspondências.

### 6.3 Soluções Implementadas no Script

Para imunizar a ferramenta contra as particularidades e inconsistências de cada interpretador de terminal, aplicaram-se três correções em `scripts/lyrics-regex-search.ts`:

1. **Suporte a Argumentos Posicionais Diretos**:
   O analisador de linha de comando passou a aceitar parâmetros ordenados sem necessidade de prefixos de flag (`--`):
   ```bash
   npm run search:lyrics "<padrao>" [genero] [all] [summary] [word]
   ```
   Exemplo funcional em qualquer terminal:
   ```bash
   npm run search:lyrics "puta" trap-extra word all
   ```
   Como nenhum elemento inicia com `--`, o PowerShell não descarta termos e o npm não intercepta as opções.

2. **Normalização contra Mutilação de Expressões pelo Git Bash**:
   O método `parsePattern` incorporou rotinas de sanitização que detectam os formatos derivados da conversão de caminhos do MSYS (como prefixos `//b` e sufixos `/b/`), reconstruindo os limites de palavra originais (`\b(?:termo)\b`) antes de instanciar a expressão regular em memória.

3. **Desambiguação Estrita no Filtro de Gênero**:
   O filtro de gênero anterior operava com verificação de inclusão de substring (`track.genre.includes(filter)`). Ao buscar pelo gênero `rap`, a condição retornava verdadeiro para faixas de `trap` e `trap-extra` (pois ambas contêm a cadeia `rap`). A rotina foi reescrita para validar a correspondência exata contra o vocabulário de gêneros catalogados (`knownGenres.has(filter)`), garantindo que consultas por `rap` processem estritamente as 200 faixas do gênero correspondente.

---

## 7. Informações do Ambiente de Execução

Todos as execuções realizadas até então foram feitas no ambiente com as seguintes configurações:

- Sistema operacional: Windows 11
- Hardware: Ryzen 5 5600G 6 núcleos L3 de 3.9GHz + 12 threads - Cache de 16MB e Cache L3 com Radeon Graphics
- Memória: Lexar DDR4 32GB 3200MHz CL22
- Armazenamento: Lexar NM620 NVME M.2 - 256GB
- Ambiente de execução: Node.js
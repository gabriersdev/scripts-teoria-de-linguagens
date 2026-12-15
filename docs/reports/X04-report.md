
# R4 - AG - Teoria de Linguagens

> Relatório técnico e metodológico da Frente de Trabalho 2 (Implementação do Código e Engenharia de Dados) para o artigo de pesquisa "Da Teoria dos Autômatos à Prática: Mascaramento de Obscenidades em Letras Musicais com Expressões Regulares e Análise Comparativa de Desempenho".

---

## 1. Estruturação do Corpus e Identificação Unívoca de Registros

A etapa inicial de coleta operava com arquivos de texto puro (`.txt`) agrupados por gênero musical. Esse formato gerava três entraves metodológicos:

1. Ausência de identificadores unívocos por registro, inviabilizando a distinção entre faixas homônimas (como faixas intituladas "Intro").
2. Aglutinação de títulos e colaborações na mesma linha de texto, sem distinção formal entre a obra principal e os intérpretes colaboradores.
3. Inexistência de controle transacional de progresso, impossibilitando determinar a completude dos dados ou retomar execuções interrompidas de forma determinística.

Para solucionar essas limitações, a base de dados foi reestruturada no formato JSON sob o diretório `/lyrics-list/` (`funk-list.json`, `trap-list.json`, `rock-list.json`), em conformidade com o esquema formal do projeto.

Por intermédio do utilitário `util/update-lyrics-list-ids.ts`, atribuiu-se um identificador numérico sequencial unívoco a cada registro (bloco `98000+`). Essa chave primária viabilizou o acoplamento direto entre os metadados estruturados (`/lyrics-data/{id}.json`) e o respectivo conteúdo textual lírico (`/lyrics-data/lyrics/{id}.txt`).

Instituiu-se também o atributo de controle de estado `complete`, fundamentado em três estados discretos:
- `false`: registro pendente de consulta.
- `1`: sucesso parcial, indicando que os metadados técnicos foram persistidos, mas a letra correspondente não foi localizada ou foi rejeitada na validação de idioma.
- `true`: sucesso estrito, com metadados e lírica validados e gravados integralmente.

---

## 2. Enriquecimento e Desambiguação de Autoria

A ausência de preenchimento no atributo de artistas (`"artists": ""`) representava uma fonte severa de ruído e indeterminação em consultas a interfaces de programação de aplicações (APIs). Para sanar essa lacuna, implementou-se um protocolo de enriquecimento dividido em duas etapas:

![[IMG-20261022090500.png]]

- Resolução automatizada via Spotify (`scripts/populate-artists.ts`): a partir dos identificadores uniformes de recursos (URLs) de listas de reprodução e álbuns oficiais catalogados no vetor `source`, o script consumiu os metadados da API do Spotify e executou o cruzamento determinístico das faixas por similaridade textual. O procedimento solucionou aproximadamente 80% das ausências, aplicando como regra de integridade a não sobrescrita de atributos previamente validados.
- Curadoria assistida com persistência atômica (`scripts/manual-artist-fill.ts`): para os 20% residuais (obras sem link de origem ou com títulos altamente ambíguos), desenvolveu-se uma interface interativa de terminal. O sistema efetua consultas à Apple Search API (iTunes), apresenta as correspondências mais prováveis e aguarda a seleção manual do operador. Cada confirmação é persistida de imediato em disco, prevenindo perdas de estado em casos de interrupção.

---

## 3. Arquitetura do Pipeline e Serviços de Coleta

O pipeline de ingestão opera em modelo de cascata com redundância e contingência (*fallback cascading*), distribuindo sete serviços externos entre preparação cadastral, recuperação de metadados fonográficos e extração lírica:

- Spotify (via endpoint XWolf): empregado no estágio preliminar de indexação (`populate-artists.ts`) para extração das relações faixa-artista a partir de álbuns e listas de reprodução referenciados em `source`.
- MusicBrainz: autoridade primária na cascata de metadados técnicos (`track-metadata-service.ts`), atuando como repositório aberto para recuperação do código ISRC (*International Standard Recording Code*) e categorização taxonômica de gêneros.
- Apple Search API (iTunes): autoridade secundária de metadados técnicos e principal mecanismo de consulta da curadoria assistida, fornecendo metadados comerciais padronizados, arte de capa em alta resolução (`artworkUrl100`), ano de lançamento e duração da faixa em milissegundos.
- Deezer: camada terciária de metadados, oferecendo ampla cobertura de produções fonográficas brasileiras contemporâneas (funk e sertanejo), servindo como recurso final para obtenção de ISRC e duração.
- LRCLIB: interface primária de recuperação lírica (`lyrics-service.ts`), fornecendo textos integrais sem sincronização (`plainLyrics`) e parâmetros temporais para validação cruzada, com baixa latência e ausência de restrições de autenticação.
- Genius: interface secundária de recuperação lírica, destacando-se pela densidade em gêneros como rap, trap e funk nacional. A API oficial atua na localização da URL canônica, seguida da extração do corpo textual diretamente da árvore DOM.
- lyrics.ovh: terceiro nível de contingência lírica, acionado exclusivamente mediante a indisponibilidade ou falha nos provedores precedentes.

---

## 4. Mitigação de Falsos Positivos e Sanitização Textual

A execução preliminar de testes em lote revelou distorções sistemáticas que comprometeriam a integridade do corpus. Para assegurar a acurácia das análises posteriores, a arquitetura incorporou o módulo de sanitização `text-sanitizer.ts` e um conjunto de regras estritas de inferência e validação:

![[IMG-20261022205821.png]]

### 4.1 Desambiguação de Homônimos e Seleção Determinística

A seleção cega do primeiro registro retornado (`results[0]`) atribuía incorretamente letras estrangeiras ou regravações a títulos comuns em língua portuguesa (como "Aquário", "Coração" ou "Venom"). O critério foi substituído por uma busca ampla de até cinco candidatos (`limit=5`), com aceitação condicionada ao cumprimento cumulativo de dois requisitos:
- Similaridade textual mínima de 75% entre o título cadastrado e o candidato retornado pela API.
- Relação de pertinência N-para-1 entre o artista retornado pela API e a lista de coautores da base de dados, admitindo correspondências com qualquer colaborador cadastrado e rejeitando artistas externos não relacionados.

### 4.2 Filtragem Linguística e Validação do Idioma

O emprego recorrente de títulos em língua inglesa em faixas nacionais de gêneros como o trap induzia a recuperação indevida de textos internacionais. Implementou-se um classificador heurístico baseado na contagem de palavras vazias (*stopwords*) da língua portuguesa (`que`, `não`, `com`, `para`, `você`, `um`, `se`) em contraste com vocábulos frequentes da língua inglesa (`the`, `you`, `and`, `to`, `is`). Para acomodar termos de empréstimo linguístico e expressões estrangeiras usuais no trap contemporâneo sem descartar faixas legítimas, o limiar de rejeição foi calibrado empiricamente em `foreignScore > 30`.

### 4.3 Normalização Sintática de Consultas com Múltiplas Participações

Cadeias de caracteres extensas contendo múltiplos colaboradores excediam a capacidade analítica de motores baseados na sintaxe Lucene (como o MusicBrainz), resultando em falhas de correspondência e retornos vazios. A normalização passou a isolar o primeiro colaborador como artista primário (`primaryArtist`) na formulação das consultas principais, delegando os demais colaboradores a critérios de desempate.

### 4.4 Preservação de Integridade Nominal por Mascaramento de Tokens

A divisão ingênua de cadeias de caracteres por vírgula fragmentava nomes artísticos contendo pontuação intrínseca (como "Ryu, the Runner" ou "Tyler, the Creator"). Aplicou-se a técnica de mascaramento de tokens (*token masking*): antes da divisão, as vírgulas internas de nomes previamente catalogados são substituídas por um marcador determinístico (`__COMMA__`), restaurando-se a grafia correta após a tokenização dos registros.

### 4.5 Validação Temporal Cruzada na Fusão de Metadados

A fusão de atributos de diferentes fontes (`mergeMetadata`) ocasionava associações anacrônicas, como a atribuição do código ISRC de uma versão original à duração e capa de uma mixagem posterior. Estabeleceu-se uma tolerância temporal estrita: caso a duração informada pelo provedor secundário divirja em mais de 15 segundos da referência primária, o registro adicional é sumariamente descartado.

### 4.6 Análise Estrutural e Preservação de Profundidade de Tags no Genius

A presença de blocos internos de créditos (`<div data-exclude-from-selection="true">`) dentro da estrutura HTML do Genius causava o encerramento precoce da extração lírica quando baseada em expressões regulares convencionais, suprimindo estrofes iniciais. Desenvolveu-se um analisador baseado em controle de profundidade de tags (*depth parser*), cuja contagem inicia em 1 na abertura do contêiner principal e se encerra unicamente no retorno ao nível zero. O módulo efetua ainda a normalização de espaços Unicode especiais (`\u2000` a `\u200B`) e a decodificação de entidades HTML.

---

## 5. Auditoria Amostral e Avaliação Experimental

Para validar o pipeline sem disparar gravações destrutivas na base de dados, concebeu-se a ferramenta de auditoria `sample-lyrics-verifier.ts`. O utilitário seleciona amostras aleatórias estratificadas por gênero musical, submete os registros ao fluxo completo de consultas exclusivamente em memória com controle de vazão (intervalos de 1,5 segundo entre chamadas para respeitar os limites operacionais das APIs) e emite relatórios analíticos contendo as taxas de assertividade e a distribuição de cobertura por provedor.
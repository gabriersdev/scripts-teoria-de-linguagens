# R6 - AG - Teoria de Linguagens
## Regex final para correspondência (exemplo com `puta`)

No script em TypeScript (`analysis/typescript/mask-swear-words.ts`), nenhuma expressão regular fica fixa no código. O script lê a lista de 159 termos em `lib/swear-words.json` e monta o padrão em tempo de execução. Para a palavra `puta` isolada, o padrão gerado tem esta forma:

```ts
const putaRegex = /(?<![\p{L}\p{N}_])(?:p+(?:u+|[*#]+)t+a+s*)(?![\p{L}\p{N}_])/giu;
```

Na execução real sobre o corpus, o script agrupa os 159 termos em uma árvore de prefixos (trie) dentro dos mesmos delimitadores de palavra. Essa fatoração reduz a quantidade de ramos testados na raiz da expressão regular e gera o mesmo conjunto de correspondências que uma lista simples separada por `|`.

---
## Estrutura e flags das expressões regulares

Cada parte do padrão acima cumpre uma função específica:

- Normalização: `(?<![\p{L}\p{N}_])` e `(?![\p{L}\p{N}_])`: são fronteiras de palavra baseadas em propriedades Unicode (`\p{L}` para letras, `\p{N}` para números e `_`). Elas substituem o `\b` padrão do JavaScript, que só reconhece caracteres ASCII e falha em palavras com acento (como `cú` e `bucetão`) ou terminadas em símbolos de censura (como `c*`). Com essas fronteiras, `cu` não casa dentro de `curtir` nem `cúpula`, mas continua casando quando aparece isolado ou censurado.
- `p+`, `t+`, `a+`: o quantificador `+` exige uma ou mais repetições da mesma letra. Em letras de música, vogais e consoantes são alongadas para acompanhar a métrica ou a pronúncia cantada, como em `puuuuta` ou `putaaaa`.
- `(?:u+|[*#]+)`: aplicado sempre na segunda letra da palavra (exceto quando ela é um hífen), esse grupo sem captura aceita tanto a letra original quanto sequências de `*` ou `#`. Assim, o padrão captura versões parcialmente censuradas como `p*ta`, `p#ta` e `c*`.
- `s*`: adicionado ao final de todo termo que não termina em `s`, aceita zero ou mais ocorrências da letra para cobrir formas no plural (`putas`) e alongamentos no final (`putasss`).
- Recursos extras para outros termos do catálogo: letras acentuadas viram classes que aceitam a grafia com e sem acento (em `xerecão`, o `ã` vira `[aã]+`), e o marcador `[X]` usado na lista expande para `[ao]+` para cobrir flexões de gênero (em `arrombad[X]`, casa tanto `arrombado` quanto `arrombada`).

As três flags no final (`/giu`) definem o comportamento do motor:

- `g` (global): percorre a letra inteira e encontra todas as ocorrências, em vez de parar na primeira.
- `i` (ignore case): ignora a diferença entre maiúsculas e minúsculas, tratando `puta`, `Puta` e `PUTA` da mesma forma.
- `u` (unicode): ativa o modo Unicode na engine, necessário para que `\p{L}` e `\p{N}` reconheçam letras acentuadas e `ç`.

---
## Variabilidade e versões de uma mesma obscenidade

Um dos principais obstáculos na detecção por expressão regular é que uma mesma obscenidade aparece escrita de dezenas de maneiras diferentes nas letras. A variação acontece em vários níveis ao mesmo tempo:

- Ortografia informal e gírias: `karalho` e `caralho`, `piroka`, `pirok` e `piroca`, `pepeka` e `pepeca`, `xupa` e `chupa`, `bct` e `buceta`, `ppk` e `pepeca`.
- Flexões verbais, de gênero, aumentativos e diminutivos: `foda`, `fode`, `fuder`, `fudeu`, `fudeo`, `fudendo`, `fudeno`, `fudid[X]`, `fodid[X]`; ou `buceta`, `bucetinha`, `bucetão`, `bucetuda`.
- Alongamento fonético, ausência de acento e censura manual: `puuuuta`, `cu` e `cú`, `p*ta`, `c*`.

A regex resolve a parte mecânica (repetição de letras, plural em `s`, acento opcional, flexão simples com suporte a variação de gênero da palavra, através da substituição de `[X]` e censura na segunda letra), mas não consegue prever sozinha reduções de gerúndio (`fudendo` vs `fudeno`), siglas (como `bct`) ou trocas consonantais (`k` no lugar de `c`, `x` no lugar de `ch`). Por isso, muitas variações precisaram entrar explicitamente como entradas próprias em `lib/swear-words.json`.

---
## Fontes usadas na construção da lista de obscenidades

O arquivo `lib/swear-words.json` reúne atualmente 159 termos e foi construído de forma iterativa a partir de duas frentes combinadas:

- Curadoria inicial e referências externas de vocabulário chulo em português brasileiro, aliado das listas de palavrões:  [fonte primária](https://gist.github.com/gabriersdev/ff9dc7668fd90cee2df32cffa6ef45a7 ) e [fonte secundária](https://raw.githubusercontent.com/kyriosdata/palavrao/refs/heads/main/fontes/palavroes.json).
- Inspeção direta do próprio corpus de 1.150 letras usando o script `scripts/incidence-words.ts`, que listou as palavras mais frequentes por gênero musical e revelou gírias, grafias alternativas e abreviações reais presentes no funk, trap e rap que não aparecem em dicionários tradicionais.

Ao longo das revisões, a lista passou por limpezas para manter o recorte voltado a termos sexuais, promíscuos e anatômicos. Foram removidas 7 entradas duplicadas e 13 termos fora desse escopo (como escatológicos do tipo `merda` e `bosta`, e ofensas ligadas a orientação sexual como `viado` e `bicha`), enquanto variantes frequentes no corpus foram incorporadas.

---
## Falta de análise de contexto e impacto na pesquisa

Expressões regulares operam apenas sobre padrões de caracteres, sem nenhuma compreensão sintática ou semântica da frase. Quando um termo do catálogo aparece na letra, o motor contabiliza e mascara a ocorrência automaticamente, mesmo que o sentido naquele verso não seja obsceno.

No catálogo atual existem palavras polissêmicas comuns no português cotidiano e em letras românticas ou metafóricas, como `senta`, `saco`, `pau`, `rola`, `cavala`, `corno` e `desgraça`. Em um verso como "senta aqui do meu lado", "o tempo rola" ou "pau pra toda obra", o termo recebe o mesmo tratamento que em um verso sexualmente explícito.

Isso compromete parcialmente a precisão da pesquisa por gerar falsos positivos. A contagem total de ocorrências (5.280 correspondências em 638 faixas) tende a ficar superestimada, principalmente em gêneros mais antigos ou menos explícitos como rock e sertanejo, onde palavras como `saco`, `rola` e `senta` aparecem com mais frequência em sentido literal ou figurado. Como o objetivo do projeto em Teoria de Linguagens é avaliar o alcance e o desempenho de autômatos e expressões regulares, essa limitação precisa ficar registrada nos resultados, pois resolver ambiguidade semântica exigiria modelos de processamento de linguagem natural com análise de contexto, fora do escopo de linguagens regulares.

```shell
arromba, arrombad[X], bacanal, bacurinha, bct, bilau, biscate, boceta, boquete, brioco, bronha, broxa, buceta, bucetão, bucetinha, bucetuda, bunda, bundão, cacete, caralhão, caralhinho, caralho, cavala, cavalgada, cavalgar, chavasca, chochota, chumbolinar, chupa, chupada, chupar, cu, cú, cusão, cusinho, cuzão, cuzinho, dedada, engasga, engasgar, engasgando, engasgano, engasgou, enrabad[X], enrabar, esperma, esporra, esporrada, esporrar, fdp, fdpa, fds, foda, fode, fodelança, fodid[X], fudendo, fudeno, fudeo, fuder, fuderam, fudeu, fudid[X], gozad[X], gozando, gozano, gozar, gozei, gozo, grelinho, grelo, greluda, karalho, mam[X], mamada, mamando, mamar, orgia, pau, pepeca, pepeka, perereca, pica, picão, pika, pintão, pinto, piranhagem, piroca, pirok, piroka, pirú, porra, ppk, pqp, punheta, punheteiro, punhetinha, puta, putaria, putedo, puteiro, putero, putinh[X], puto, quicada, quicando, quicar, rab[X], rabão, rabuda, rapariga, raxa, rola, rôla, rolão, rolas, rolinha, saco, sarrada, sarrando, sarrar, senta, siririca, suruba, surubão, tabaca, tarad[X], tcheca, tesud[X], tezud[X], tmc, tmnc, transa, transando, transar, trepa, trepada, trepando, trepar, vadia, vadiazinha, vagaba, vagabunda, vsf, vsfd, vtnc, xana, xavasca, xeca, xereca, xerecão, xerequinha, xibiu, xota, xoxota, xoxotinha, xumbolinar, xupa, xupeta
```

---
## Subjetividade na definição do que é obscenidade

Não existe um critério objetivo e universal que separe o que é palavrão do que é gíria, coloquialismo ou expressão aceitável. A percepção de obscenidade varia conforme a época, a região, a faixa etária e o próprio gênero musical.

Uma palavra considerada pesada em uma música dos anos 1970 pode ser tratada como expressão corriqueira em uma faixa de trap ou funk dos anos 2020. Da mesma forma, termos como `bunda`, `sarrada`, `transar` ou `desgraça` dividem opiniões: parte dos leitores classifica essas palavras como conteúdo explícito ou impróprio, enquanto outra parte as considera vocabulário comum. A decisão de incluir ou remover cada item de `lib/swear-words.json` envolve um recorte editorial dos autores da pesquisa, e qualquer mudança nessa lista altera diretamente os rankings e percentuais finais.

---
## Métricas da análise de dados: difusão, participação e densidade

Para evitar conclusões distorcidas pela contagem bruta de palavras, a análise em `data-analysis/` trabalha com três métricas complementares:

- Difusão: mede em qual percentual das faixas um termo aparece ao menos uma vez, calculado como `(faixas com o termo / total de faixas do grupo) * 100`. Ela mostra o alcance real da palavra no corpus ou dentro de um gênero. Um palavrão repetido 40 vezes no refrão de uma única música tem alta frequência absoluta, mas difusão mínima; já um termo que aparece uma vez em 150 músicas diferentes tem difusão alta.
- Participação: mede a fatia que um termo, gênero ou década representa dentro do total de ocorrências de obscenidades, calculado como `(ocorrências do item / total de ocorrências do grupo) * 100`. Serve para medir concentração, como verificar quanto os 10 termos mais usados representam de todas as 5.280 ocorrências encontradas.
- Densidade: mede a quantidade de obscenidades a cada 1.000 caracteres de letra, calculado como `(total de obscenidades / total de caracteres) * 1000`. Essa normalização permite comparar gêneros com tamanhos de letra muito diferentes. Uma faixa de rap costuma ter letras bem mais longas do que uma faixa de funk; comparar apenas o número bruto de palavrões por música favoreceria artificialmente letras extensas, enquanto a densidade coloca todos os gêneros na mesma escala.

---
## Token bruto e token sanitizado

Na etapa de análise lexical (`scripts/incidence-words.ts` e `lib/word-filters.ts`), cada letra passa por um processo de divisão em unidades individuais chamadas tokens:

- Token bruto (`rawTokenCount`): é cada palavra extraída diretamente do texto da letra após a limpeza estrutural básica. Antes de contar, o tokenizador remove marcações editoriais entre colchetes (como `[Refrão]`, `[Verso 1]` e `[Intro]`), converte o texto para minúsculas, descarta pontuação isolada e filtra sequências sem letras ou com menos de 2 caracteres. No corpus completo de 1.150 faixas, essa etapa gera 388.087 tokens brutos.
- Token sanitizado ou pós-tratamento (`filteredTokenCount`): é o conjunto de tokens que sobra depois de remover as stop words listadas em `lib/ignore-words.json` e eventuais filtros extras aplicados na execução. No mesmo corpus, a filtragem reduz os 388.087 tokens brutos para 204.814 tokens úteis (com 20.592 palavras únicas). É sobre essa base filtrada que se calculam os rankings de vocabulário e a participação percentual das palavras.

Antes mesmo dessa tokenização, as letras também passam por uma sanitização de arquivo (`scripts/sanitize-lyrics.ts`) para apagar ruídos técnicos trazidos pelas APIs, como marcadores de tempo de letras sincronizadas LRC (`[01:23.450]`, `<01:23.450>`) e cabeçalhos (`[ar:...]`).

---
## Stop words e por que foram usadas no projeto

Stop words são palavras funcionais de altíssima frequência na língua que servem para conectar ideias na frase, mas carregam pouco conteúdo temático quando analisadas isoladamente. Entram nessa categoria artigos (`o`, `a`, `os`, `um`), preposições (`de`, `em`, `para`, `com`), contrações (`do`, `da`, `no`, `na`, `pra`), conjunções (`e`, `mas`, `que`, `porque`), pronomes (`eu`, `tu`, `ela`, `meu`, `isso`) e verbos auxiliares ou de ligação muito comuns.

No projeto, essas palavras ficam catalogadas em `lib/ignore-words.json`, com 377 entradas em português. Sem esse filtro, o ranking de palavras mais frequentes do corpus seria dominado quase inteiro por termos como `que`, `de`, `eu`, `não` e `na`, escondendo o vocabulário característico de cada gênero musical. Remover quase metade dos tokens (de 388.087 para 204.814) permitiu enxergar quais termos realmente definem o léxico de funk, trap, rap, rock e sertanejo, além de ajudar na própria descoberta de obscenidades e gírias que precisavam entrar em `lib/swear-words.json`.

```shell
a, à, aí, ainda, algo, alguem, alguém, algum, alguma, algumas, alguns, ali, alias, aliás, ante, antes, ao, aonde, aos, apenas, apos, após, aquela, aquelas, aquele, aqueles, aqui, aquilo, as, às, assim, ate, até, bem, ca, cá, cada, caso, ce, cê, certa, certo, com, comigo, como, conforme, conosco, consigo, contigo, contra, contudo, convosco, cuja, cujas, cujo, cujos, da, dai, daí, dali, daquela, daquelas, daquele, daqueles, daqui, daquilo, das, de, dela, delas, dele, deles, demais, depois, desde, dessa, dessas, desse, desses, desta, destas, deste, destes, disso, disto, do, donde, dos, dum, duma, dumas, duns, e, é, ela, elas, ele, eles, em, embora, enquanto, entao, então, entre, entretanto, era, eram, éramos, eras, es, és, essa, essas, esse, esses, esta, está, estado, estamos, estando, estao, estão, estar, estas, estás, estava, estavam, este, esteja, estes, esteve, estive, estiver, estiveram, estou, eu, foi, fomos, for, foram, fosse, fossem, fui, ha, há, haja, haver, havia, haviam, houve, houver, houveram, ia, iam, ido, indo, ir, isso, isto, ja, já, la, lá, lhe, lhes, logo, mais, mal, mas, me, menos, mesma, mesmas, mesmo, mesmos, meu, meus, mim, minha, minhas, muita, muitas, muito, muitos, na, nada, nao, não, naquela, naquelas, naquele, naqueles, naquilo, nas, nem, nenhum, nenhuma, nessa, nessas, nesse, nesses, nesta, nestas, neste, nestes, ninguem, ninguém, nisso, nisto, no, nois, nóis, nos, nós, nossa, nossas, nosso, nossos, num, numa, numas, nuns, o, oce, ocê, onde, ora, os, ou, outra, outras, outro, outros, para, pela, pelas, pelo, pelos, per, perante, pois, por, porem, porém, porque, porquê, portanto, pouca, poucas, pouco, poucos, pq, pra, pras, pro, propria, própria, proprio, próprio, pros, prum, pruma, quais, qual, quando, quanta, quantas, quanto, quantos, quase, que, quem, sao, são, se, seja, sejam, sem, senao, senão, sendo, ser, sera, será, serao, serão, seria, seriam, seu, seus, si, sido, sim, so, só, sob, sobre, somos, sou, sua, suas, ta, tá, tais, tal, talvez, tambem, também, tamo, tanta, tantas, tanto, tantos, tao, tão, tava, tavam, te, tem, têm, temos, tendo, tenha, tenho, tens, ter, tera, terá, teria, teu, teus, teve, ti, tido, tinha, tinham, tive, tiver, tiveram, tivesse, to, tô, toda, todas, todavia, todo, todos, tras, trás, tu, tua, tuas, tudo, um, uma, umas, uns, vai, vamo, vamos, vao, vão, varias, várias, varios, vários, voce, você, voces, vocês, vos, vós, vossa, vossas, vosso, vossos, vou
```

---
## Exclusão de termos em inglês como `bitch`

O corpus da pesquisa foi definido para analisar obscenidades em língua portuguesa nas músicas brasileiras. Por conta desse recorte idiomático, termos em inglês ficaram fora de `lib/swear-words.json`, mesmo quando aparecem com frequência relevante nas letras.

O caso mais evidente é a palavra `bitch`, que ocorre 233 vezes distribuídas em 104 faixas diferentes, o que representa cerca de 9% de todo o corpus de 1.150 músicas, concentradas sobretudo no trap e no rap contemporâneo. A exclusão foi uma escolha metodológica para manter a coerência da lista com o português e evitar abrir uma frente paralela de curadoria em língua estrangeira (que exigiria catalogar também `fuck`, `shit`, `hoe`, `dick`, `ass` e suas variações). Ainda assim, esse dado fica registrado como uma limitação do recorte, já que o uso de empréstimos e xingamentos em inglês faz parte do vocabulário explícito atual da música brasileira e, fora do catálogo, deixa de aparecer nas taxas finais de explicitude desses gêneros.

```shell
(.venv) PS C:\projects\scripts-teoria-de-linguagens> npm run search:lyrics "\bbitch\b"  
npm notice run scripts-teoria-de-linguagens@1.0.0 search:lyrics  
npm notice run tsx scripts/lyrics-regex-search.ts \bbitch\b  
  
Busca Textual por Expressao Regular no Corpus de Letras  
Padrao: /\bbitch\b/gi  
  
Resumo Geral:  
  Total de Faixas Analisadas:       1150  
  Faixas com Ocorrencias:            104 (9.0%)  
  Total de Ocorrencias do Termo:     233  
  
Detalhamento por Genero:  
  Genero   Total  Com Ocorr.  Ocorrencias  Difusao (%) Densidade  
  ---------------------------------------------------------------
  trap-e  150     52          113          34.7%       2.2  
  trap    200     25          68           12.5%       2.7  
  rap     200     23          45           11.5%       2.0  
  funk    200     4           7            2.0%        1.8  
  rock    200     0           0            0.0%        0.0  
  sertane 200     0           0            0.0%        0.0  
  ---------------------------------------------------------------
  
Listagem de Faixas (20 de 104 exibidas):  
  
  [trap-extra] #98934 "LV" - Sidoka, SHOTBYBZK (11 ocorrencias)  
    L.12  Eu não ligo pra essas puta, a minha bitch é nova (A  minha bitch é nova)  
    L.14  O meu kit é nova, a minha bitch é nova  
    L.20  Eu não ligo pra essas puta, a minha bitch é nova (A  minha bitch é nova)  
    ... (+4 linhas com correspondencia)  
  
  [trap] #99125 "Chanel" - Jovem Dex, JayA Luuck (10 ocorrencias)  
    L.21  Não te atendo, bitch, vê se não enche meu saco, bitch  
    L.22  De fato, bitch, não paro quieto num estado, bitch  
    L.23  É que eu trampo, bitch, vibe dentro do estúdio, bitch  
    ... (+3 linhas com correspondencia)  
  
  [rap] #98264 "Mitsubishi" - Orochi, Kizzy (7 ocorrencias)  
    L.6   Pego o dinheiro, jogo na bitch  
    L.11  Pego o dinheiro, jogo na bitch  
    L.24  A brinca mais mídia no grupo das bitch  
    ... (+4 linhas com correspondencia)  
  
  [trap-extra] #98906 "PRESENÇA VIP 2" - Derek, Raffa Moreira, MC Igu, Jay Kay, TTF (7 ocorrencias)  
    L.1   Don\'t play with my gang, bitch  
    L.63  Olha essa bitch, tá dando mó nojo  
    L.65  Bitch eu passo na Trap Lab (da Trap Lab)  
    ... (+4 linhas com correspondencia)  
  
  [trap] #99118 "For Real" - Derek (7 ocorrencias)  
    L.3   For real, pica nessa bitch, for real (for real)  
    L.4   For real, pica nessa bitch, for real (for real)  
    L.5   For real, pica nessa bitch, for real (for real)  
    ... (+4 linhas com correspondencia)
```

---
## Fluxogramas 

1. Fluxograma de busca de dados das faixas - metadados e letras das músicas:

	![[IMG-20261122011002.png]]

2. Fluxograma de obtenção de metadados 

	![[IMG-20261122011141.png]]

3. Fluxograma de obtenção das letras das músicas

	![[IMG-20261122011309.png]]

4. Fluxograma de mascaramento e construção de expressões regulares para cada obscenidade e obtenção de métricas

	![[IMG-20261122011503.png]]

> Trie - ou árvore de prefixos - é uma estrutura de dados em árvore onde palavras que compartilham o mesmo início (prefixo) compartilham o mesmo caminho de nós, em vez de serem repetidas do zero. Ex: `bucet(?:a|ão|inha|uda)`. 
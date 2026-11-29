# Planejamento: Expansão de Métricas e Insights Analíticos

Este documento especifica a inclusão de novas dimensões estatísticas, linguísticas e computacionais no notebook `data-analysis/swearWordsDataAnalysis.ipynb` e nos relatórios de análise, aproveitando dados consolidados já disponíveis em `/data-analysis/datasets/` e `/lyrics-data/metadata/` que não foram incorporados na versão inicial.

---

## 1. Diagnóstico: Cobertura Atual vs. Potencial dos Dados

| Dimensão Analítica                   | Estado Atual no Notebook                                       | Dados Disponíveis Não Utilizados                                                        | Ganho com a Expansão                                                                       |
|:-------------------------------------| :------------------------------------------------------------- | :---------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------ |
| **Colaborações (Feats vs. Solo)**    | Omitido. Artistas analisados isoladamente em ranking simples.  | Lista de colaboradores por faixa via`split_artists` em `tracksDataset.csv`.               | Demonstração do impacto de parcerias e cyphers no aumento da taxa de explicitude.         |
| **Riqueza Vocabular (TTR)**          | Tabelas desconectadas de top palavras do vocabulário.         | `genreSummary.csv` com `raw_tokens`, `filtered_tokens` e `unique_words`.                  | Cálculo do*Type-Token Ratio* (TTR) cruzado com a proporção de termos obscenos.           |
| **Efeito Época vs. Efeito Estilo**   | Gráficos temporais agregados que distorcem a evolução real. | `decadeByGenreSummary.csv` cruzando década e gênero musical.                            | Desacoplamento analítico: comprovar se o aumento temporal decorre do gênero ou da época. |

### Faixas Solo vs. Colaborações

#### Origem dos Dados

- Arquivo: `data-analysis/datasets/tracksDataset.csv`
- Variável derivada: `is_feat = artists.str.contains(",")` (com aplicação de máscara para exceções como `"Ryu, the Runner"`).

#### Métricas de Comparação no Corpus Atual (1.150 faixas)

| Categoria                 | Faixas | Prevalência (% com palavrão) | Média de Palavrões/Faixa | Densidade Média (/1k chars) |
|:--------------------------| :----: | :----------------------------: | :------------------------: | :--------------------------: |
| **Música Solo**           |  610  |           **37,21%**           |          **2,89**          |             1,52             |
| **Colaboração (Feat)**    |  540  |           **75,74%**           |          **6,45**          |             2,97             |

#### Entregáveis Visuais

- Gráfico de barras duplas comparando Prevalência (%) e Média de Ocorrências entre Solo vs. Feat.
- Boxplot comparativo da distribuição de densidade em escala logarítmica.

---

### Riqueza Lexical (TTR) vs. Explicitude

#### Origem dos Dados

- Arquivo: `data-analysis/datasets/genreSummary.csv`
- Colunas: `genre`, `raw_tokens`, `filtered_tokens`, `unique_words`, `total_swears`.

#### Métricas

1. **Type-Token Ratio (TTR):**
   $$
   \text{TTR} = \left( \frac{\text{unique\_words}}{\text{filtered\_tokens}} \right) \times 100
   $$
2. **Fração Obscena do Vocabulário:**
   $$
   \text{swear\_token\_share} = \left( \frac{\text{total\_swears}}{\text{raw\_tokens}} \right) \times 100
   $$

#### Matriz de Comportamento Lexical por Gênero

| Gênero          |  TTR (%)  | Swear Token Share (%) | Palavras Únicas | Classificação Lexical                                     |
|:----------------| :--------: | :-------------------: | :--------------: |:----------------------------------------------------------|
| **Rock**        | **22,68%** |         0,44%         |      4.368      | Alta diversidade lexical / Baixa explicitude              |
| **Rap**         | **20,91%** |         0,69%         |      11.301      | Alta diversidade lexical / Baixa explicitude              |
| **Trap**        | **20,25%** |         1,61%         |      7.701      | Média diversidade / Média explicitude                     |
| **Trap Extra**  | **20,19%** |         1,48%         |      6.366      | Média diversidade / Média explicitude                     |
| **Sertanejo**   | **14,68%** |         0,30%         |      3.382      | Baixa diversidade / Mínima explicitude                    |
| **Funk**        | **13,96%** |       **3,20%**       |      5.433      | Baixa diversidade (alta repetição) / Máxima explicitude   |

#### Entregáveis Visuais

- Gráfico de quadrantes (Scatter plot): TTR (%) no eixo X vs. Swear Token Share (%) no eixo Y, demarcando os quatro perfis de estilo musical.

---

### Decomposição Temporal Controlada (Época vs. Gênero)

#### Origem dos Dados

- Arquivo: `data-analysis/datasets/decadeByGenreSummary.csv`
- Colunas: `decade`, `genre`, `total_tracks`, `tracks_with_swear`, `tracks_with_swear_pct`, `total_swears`, `avg_swears_per_track`.

#### Hipótese e Diagnóstico

A análise agregada por década sugere erroneamente que toda a produção musical brasileira se tornou mais explícita a partir de 2010. A matriz controlada por gênero isola os fatores:

- O Rock manteve média histórica estável entre 2000s (0,53), 2010s (0,56) e 2020s (0,57).
- O Sertanejo permaneceu praticamente isento até a década de 2010 (0,11), com discreta elevação nos anos 2020 (1,09).
- A elevação acentuada no corpus pós-2010 decorre da consolidação de dois novos gêneros ausentes nas décadas anteriores da amostragem: Funk (saltando de 5,95 para 12,57) e Trap (5,55 a 8,08).

#### Entregáveis Visuais

- Mapa de calor (*heatmap*): Linhas = Décadas, Colunas = Gêneros, Valores = `avg_swears_per_track`.
- Gráfico de linhas multifacetado mostrando a trajetória individual de cada gênero ao longo das décadas.

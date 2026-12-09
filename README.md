# Case de Análise de Acidentes no Trânsito em 2026

## 1. Contexto da base de dados

A base reúne os acidentes registrados pela Polícia Rodoviária Federal (PRF) nas rodovias federais brasileiras (as BRs, como a BR-116 e a BR-101), a partir dos Boletins de Acidente de Trânsito publicados no portal de Dados Abertos.

| Item | Descrição |
|---|---|
| Fonte | [Portal de Dados Abertos da PRF](https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dados-abertos-da-prf) |
| Data de acesso | 02/11/2026 |
| Período | Janeiro a setembro de 2026 |
| Unidade de observação | Cada linha representa uma ocorrência de acidente de trânsito |
| Dicionário de dados | [Dicionário de Dados da PRF](https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dicionario-acidentes) |
| Base de dados | [Acessar arquivo](https://drive.google.com/file/d/1A3IirNm0AzRaSosA1IS94DOVmvKsn0Ol/view) |

---

## 2. Problema de negócio

Nas rodovias federais, parte dos acidentes resulta em mortes, e os recursos de fiscalização e prevenção são limitados.

Saber em quais momentos e condições os acidentes tendem a ser mais graves ajuda a priorizar onde atuar, em vez de distribuir os esforços de forma uniforme.

### 2.1. Perguntas analíticas

- **Pergunta 1:** Em 2026, os acidentes que ocorrem aos finais de semana (sábado e domingo) possuem uma letalidade proporcionalmente maior do que os acidentes registrados nos dias úteis (segunda a sexta-feira)?

- **Pergunta 2:** Nos finais de semana, a letalidade dos acidentes é maior sob clima adverso (chuva, garoa, neblina, granizo e neve) do que sob clima normal?

---

## 3. Limpeza e pré-processamento

### 3.1. Valores nulos e linhas duplicadas

Foram verificados valores ausentes e linhas duplicadas, mas não foi encontrado nenhum caso.

### 3.2. Tratamento dos dados

**Consistência dos dados: acidentes com vítimas**

Uma linha com mortos registrados não estava classificada como `Com Vítimas Fatais` na coluna `classificacao_acidente` e foi corrigida.

### 3.3. Criação de colunas

#### Coluna `tipo_dia`

Classifica cada acidente de acordo com o dia da ocorrência, em três categorias:

| Categoria | Critério |
|---|---|
| Dias úteis | Segunda a sexta-feira, exceto feriados |
| Fim de semana | Sábados e domingos |
| Feriado | Feriados considerados no período |

#### Coluna `Classificação do acidente`

Com o objetivo de identificar a proporção de acidentes associados à imprudência do condutor, foi criada uma coluna que classifica a causa do acidente com base na coluna `causa_acidente`.

Os acidentes marcados como `Fator humano` foram considerados, para fins desta análise, como associados à imprudência humana.

---

## 4. Regras de negócio

### 4.1. Feriados

As seguintes datas, que ocorreram entre segunda e sexta-feira, foram retiradas do cálculo de dias úteis:

| Data | Evento |
|---|---|
| 01/01/2026 | Confraternização Universal |
| 17/02/2026 | Carnaval |
| 03/04/2026 | Sexta-feira Santa |
| 21/04/2026 | Tiradentes |
| 01/05/2026 | Dia do Trabalhador |
| 04/06/2026 | Corpus Christi |
| 07/09/2026 | Independência do Brasil |

Em feriados durante a semana, o padrão de deslocamento pode se aproximar ao de um dia não útil, com menos trajetos de trabalho e mais viagens de lazer.

**Referência:** [Calendário divulgado pelo Senado Federal](https://www.instagram.com/p/DS9sSCJgUKn/).

### 4.2. Taxa de letalidade

A taxa de letalidade foi calculada utilizando a seguinte fórmula:

$$
\text{Taxa de letalidade} =
\frac{\text{Acidentes com vítimas fatais}}
{\text{Total de acidentes do grupo}}
\times 100
$$

> [!NOTE]
> A taxa mede a gravidade dos acidentes ocorridos, e não a probabilidade de ocorrência de um acidente, uma vez que a base não apresenta informações sobre o fluxo de veículos.
>
> O indicador contabiliza acidentes com pelo menos uma morte, e não a quantidade total de mortes.

---

## 5. Análise exploratória

## Pergunta 1 — Os acidentes nos finais de semana são mais letais?

### 5.1. Indicadores gerais

![Indicadores gerais dos acidentes](images/01-indicadores-gerais.png)

Entre janeiro e setembro de 2026, as rodovias federais registraram **54.895 acidentes**, dos quais **3.928 tiveram vítimas fatais**, resultando em uma taxa de letalidade de aproximadamente **7%**.

<details>
<summary>Justificativa da visualização</summary>

Os cartões numéricos funcionam como uma âncora de contexto, destacando o tamanho do problema de negócio.

</details>

### 5.2. Menos acidentes, maior letalidade

![Quantidade de acidentes e taxa de letalidade](images/02-volume-letalidade.png)

Ao segmentar esse volume por perfil de dia, observa-se uma inversão entre frequência e gravidade.

Enquanto os dias úteis apresentam um maior volume de ocorrências, os acidentes registrados aos sábados e domingos apresentam uma taxa de letalidade superior.

| Período | Quantidade de acidentes |
|---|---:|
| Dias úteis | 36.098 |
| Finais de semana | 17.447 |

> [!NOTE]
> O documento original apresenta uma divergência na taxa de letalidade dos dias úteis: 6% no texto e 7% no gráfico. O percentual deve ser conferido na base original.

<details>
<summary>Justificativa da visualização</summary>

A utilização de gráficos de colunas lado a lado, um representando o volume absoluto e outro a taxa proporcional, evidencia visualmente a inversão entre dias úteis e finais de semana.

As cores distintas ajudam a destacar o grupo de maior severidade.

</details>

### 5.3. Fatores comportamentais e ambientais

![Causas dos acidentes e fase do dia](images/03-causas-luminosidade.png)

#### Fatores comportamentais

Nos finais de semana, a participação de cinco causas comportamentais consideradas críticas sobe de **15% para 25%**.

As causas selecionadas foram:

- Ingestão de álcool;
- Velocidade incompatível;
- Condutor dormindo;
- Trânsito na contramão;
- Ultrapassagem indevida.

A base da PRF apresenta outras causas relacionadas ao fator humano. Entretanto, essas cinco foram destacadas para esta análise.

#### Fatores ambientais

Os acidentes registrados em plena noite passam de **31% para 42%** do total, embora o pleno dia continue sendo a fase mais frequente nos finais de semana.

| Indicador | Dias úteis | Finais de semana |
|---|---:|---:|
| Cinco causas comportamentais críticas | 15% | 25% |
| Acidentes em pleno dia | 58% | 48% |
| Acidentes em plena noite | 31% | 42% |

<details>
<summary>Justificativa da visualização</summary>

O gráfico de colunas isola o peso percentual das cinco causas comportamentais críticas, enquanto a barra empilhada compara a distribuição relativa entre pleno dia e plena noite.

Juntos, esses formatos facilitam a compreensão das mudanças relacionadas ao comportamento e à luminosidade.

</details>

<details>
<summary>Notas metodológicas</summary>

- A fase do dia, segundo a metodologia da PRF, não é definida exclusivamente pelo relógio, mas pela condição de luminosidade registrada pelo policial no boletim.
- As barras de fase do dia não somam 100%, pois as demais fases não foram exibidas.
- Os gráficos de causas e fase do dia utilizam como denominador o total de acidentes de cada grupo, contemplando ocorrências com ou sem vítimas fatais.

</details>

### 5.4. Resultados encontrados

Embora os finais de semana registrem um volume menor de acidentes, apresentam uma taxa de letalidade superior.

Além disso, foram identificadas duas mudanças no perfil das ocorrências:

- **Fator humano:** as cinco causas comportamentais críticas passam a representar aproximadamente um em cada quatro acidentes registrados nos finais de semana.

- **Fator ambiental:** os acidentes registrados em plena noite apresentam maior participação nos finais de semana.

Esses resultados demonstram uma mudança no perfil dos acidentes registrados aos sábados e domingos.

> [!IMPORTANT]
> A hipótese inicial foi confirmada descritivamente: entre os acidentes registrados, os finais de semana apresentaram uma proporção maior de ocorrências fatais em comparação aos dias úteis.

Entretanto, não é possível afirmar que os fatores comportamentais ou ambientais sejam diretamente responsáveis pela maior letalidade observada.

---

## Pergunta 2 — O clima adverso torna os acidentes mais letais nos finais de semana?

Chuva, neblina e baixa visibilidade são condições frequentemente associadas a maiores riscos nas rodovias. Afinal, pistas molhadas, menor aderência dos pneus e dificuldades de visibilidade podem comprometer a segurança dos motoristas.

Nos finais de semana, quando muitas pessoas utilizam as rodovias para lazer e viagens, surge uma questão importante: essas condições meteorológicas também estão associadas a uma maior letalidade dos acidentes?

Para investigar essa hipótese, foram analisados os registros de acidentes nas rodovias federais, comparando a proporção de ocorrências fatais sob clima adverso e clima normal.

**Mas será que os dados confirmam essa percepção?**

### 5.5. Classificação das condições meteorológicas

Para responder à pergunta de pesquisa, inicialmente foram analisadas as condições meteorológicas dos 54.895 acidentes registrados entre janeiro e setembro de 2026.

As dez categorias identificadas foram organizadas em três grupos:

- **Normal:** condições meteorológicas consideradas não adversas, conforme os critérios estabelecidos para o estudo.

- **Adverso:** condições meteorológicas que podem comprometer a segurança da condução.

- **Excluir:** registros classificados como `Ignorado` e `Vento`, por não apresentarem informações suficientes para enquadramento nos demais grupos.

| Condição meteorológica | Quantidade | Classificação |
|---|---:|---|
| Céu Claro | 34.368 | Normal |
| Nublado | 8.823 | Normal |
| Sol | 2.737 | Normal |
| Chuva | 5.484 | Adverso |
| Ignorado | 706 | Excluir |
| Garoa/Chuvisco | 2.067 | Adverso |
| Nevoeiro/Neblina | 633 | Adverso |
| Vento | 74 | Excluir |
| Granizo | 2 | Adverso |
| Neve | 1 | Adverso |
| **Total** | **54.895** | |

Após a curadoria dos dados, foi realizada a separação dos acidentes registrados entre sábados e domingos.

| Condição meteorológica | Sábado | Domingo | Total |
|---|---:|---:|---:|
| Céu Claro | 5.381 | 5.470 | 10.851 |
| Nublado | 1.417 | 1.385 | 2.802 |
| Sol | 407 | 378 | 785 |
| Chuva | 895 | 890 | 1.785 |
| Garoa/Chuvisco | 354 | 345 | 699 |
| Nevoeiro/Neblina | 126 | 121 | 247 |
| Granizo | 1 | 1 | 2 |
| Neve | 0 | 0 | 0 |
| **Total** | **8.581** | **8.590** | **17.171** |

### 5.6. Indicadores gerais — KPIs

Após a classificação climática e a seleção dos acidentes ocorridos aos sábados e domingos, foram identificadas **17.171 ocorrências** com condições meteorológicas comparáveis.

![Indicadores dos acidentes por condição climática](images/04-indicadores-clima.png)

| Indicador | Clima normal | Clima adverso |
|---|---:|---:|
| Quantidade de acidentes | 14.438 | 2.733 |
| Participação no total | 84,08% | 15,92% |
| Acidentes fatais | 1.233 | 184 |

Desse total, **84,08%** dos acidentes analisados ocorreram sob clima normal, enquanto **15,92%** foram registrados sob condições adversas.

### 5.7. Taxa de letalidade — A principal descoberta

A taxa de acidentes fatais sob clima normal foi de **8,54%**, enquanto sob clima adverso foi de **6,73%**.

![Comparação padronizada a cada 100 acidentes](images/05-comparacao-100-acidentes.png)

Para compreender melhor a diferença de letalidade, podemos imaginar dois grupos com 100 acidentes cada, mantendo as proporções identificadas na pesquisa.

- **Clima normal:** aproximadamente 9 de cada 100 acidentes teriam resultado fatal.
- **Clima adverso:** aproximadamente 7 de cada 100 acidentes teriam resultado fatal.

![Quantidade de acidentes e taxa de letalidade por condição climática](images/06-volume-letalidade-clima.png)

| Condição climática | Taxa de letalidade |
|---|---:|
| Normal | **8,54%** |
| Adverso | 6,73% |
| **Diferença** | **1,81 p.p.** |

Essa comparação evidencia que, embora o clima adverso possa dificultar as condições de direção, a proporção de acidentes fatais observada foi maior sob clima normal.

A diferença foi de **1,81 ponto percentual**, considerando as taxas apresentadas, contrariando a hipótese inicial de maior letalidade sob condições meteorológicas adversas.

> [!NOTE]
> Essa comparação considera a gravidade dos acidentes já registrados, e não a probabilidade de um motorista sofrer um acidente em cada condição climática.

### 5.8. Comparação entre sábado e domingo

Para verificar se o resultado era consistente, a análise foi aprofundada com a separação dos acidentes entre sábados e domingos.

![Taxa de letalidade aos sábados e domingos](images/07-clima-sabado-domingo.png)

| Dia da semana | Clima adverso | Clima normal |
|---|---:|---:|
| Sábado | 5,96% | **7,93%** |
| Domingo | 7,52% | **9,15%** |

A comparação revelou duas descobertas importantes:

- A maior taxa sob clima normal se mantém nos dois dias, reforçando a tendência identificada na análise geral.

- Os domingos apresentaram taxas de acidentes fatais superiores às dos sábados, independentemente das condições meteorológicas analisadas.

Portanto, a diferença observada na análise geral não depende exclusivamente de um dos dias do final de semana.

### 5.9. Resultados encontrados

> [!IMPORTANT]
> A hipótese inicial não foi confirmada. Os dados revelaram que, nos finais de semana, a taxa de acidentes fatais foi maior sob clima normal do que sob condições meteorológicas adversas.

Embora essa diferença tenha sido observada tanto aos sábados quanto aos domingos, não é possível estabelecer uma relação de causa e efeito entre as condições climáticas e a gravidade dos acidentes.

A principal descoberta não é que o clima normal seja mais perigoso, mas que, entre os acidentes analisados, a proporção de ocorrências fatais foi maior nessa condição.

---

## 6. Conclusão geral

A análise permitiu responder às duas perguntas inicialmente propostas.

| Hipótese | Resultado |
|---|---|
| Os acidentes nos finais de semana são proporcionalmente mais letais? | Confirmada descritivamente |
| Os acidentes nos finais de semana são mais letais sob clima adverso? | Não confirmada |

Os resultados demonstraram que os finais de semana, apesar de apresentarem um menor volume de acidentes, possuem uma proporção maior de ocorrências fatais.

Além disso, dentro desse período, a maior taxa de letalidade foi observada sob condições meteorológicas normais, contrariando a expectativa inicial.

Uma possível hipótese é que fatores comportamentais desempenhem um papel relevante na gravidade dos acidentes. Entretanto, essa relação precisa ser investigada em análises posteriores.

Para as ações de prevenção, os resultados sugerem que a atenção aos acidentes nos finais de semana não deveria se limitar aos dias de condições meteorológicas adversas.

---

## 7. Limitações da análise

É importante considerar algumas limitações na interpretação dos resultados:

- A análise contempla apenas os acidentes registrados pela Polícia Rodoviária Federal nas rodovias federais brasileiras.
- O período analisado compreende janeiro a setembro de 2026.
- A base não apresenta informações sobre o fluxo de veículos e a exposição dos motoristas às diferentes condições meteorológicas.
- A análise não estabelece relações de causa e efeito.
- Fatores como velocidade, comportamento dos condutores, características das rodovias e volume de tráfego podem influenciar os resultados.
- O estudo não cruza diretamente os fatores comportamentais e de luminosidade com a letalidade dos acidentes.

> [!WARNING]
> Associação não significa causalidade. Os resultados não demonstram que dirigir sob condições meteorológicas adversas seja mais seguro.

---

## 8. Próximos passos

Como continuidade deste estudo, propõe-se:

- Investigar a relação entre fatores comportamentais e a letalidade dos acidentes.
- Analisar a influência da luminosidade na gravidade das ocorrências.
- Realizar uma análise combinada entre comportamento, período da semana e condições meteorológicas.

---

## 9. Referências

- [Polícia Rodoviária Federal — Portal de Dados Abertos](https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dados-abertos-da-prf)
- [Dicionário de Dados de Acidentes da PRF](https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dicionario-acidentes)
- [Calendário divulgado pelo Senado Federal](https://www.instagram.com/p/DS9sSCJgUKn/)
- [Base de dados utilizada no projeto](https://drive.google.com/file/d/1A3IirNm0AzRaSosA1IS94DOVmvKsn0Ol/view)

**Data de acesso à base:** 02/11/2026.
# Acidentes nas rodovias federais brasileiras: quando são mais letais?

**Análise exploratória de dados | PRF | Janeiro a setembro de 2026**

Os finais de semana registram menos acidentes do que os dias úteis, mas será que as ocorrências são proporcionalmente mais graves? E qual é o papel das condições meteorológicas nessa diferença?

Este projeto investiga a proporção de acidentes com vítimas fatais nas rodovias federais brasileiras, considerando o dia da semana, as condições meteorológicas, o comportamento dos condutores e a luminosidade.

## Resumo executivo

![Indicadores gerais: 54.895 acidentes, 3.928 acidentes com vítimas fatais e taxa arredondada de 7%](images/01-indicadores-gerais.png)

- Foram analisados **54.895 acidentes**, dos quais **3.928** tiveram pelo menos uma vítima fatal (taxa geral de aproximadamente **7,16%**).
- Os finais de semana apresentaram menor volume de ocorrências, porém maior proporção de acidentes fatais do que os dias úteis.
- Nos finais de semana, a letalidade observada foi de **8,54% sob clima normal** e **6,73% sob clima adverso**, uma diferença de 1,81 ponto percentual entre as taxas apresentadas.
- Esse padrão foi observado tanto no sábado quanto no domingo.

Os resultados descrevem os acidentes registrados e não demonstram relações de causa e efeito.

## Sumário

- [Problema de negócio](#problema-de-negócio)
- [Perguntas analíticas](#perguntas-analíticas)
- [Base de dados](#base-de-dados)
- [Preparação dos dados](#preparação-dos-dados)
- [Regras de negócio e metodologia](#regras-de-negócio-e-metodologia)
- [Análise 1 — Dias úteis e finais de semana](#análise-1--dias-úteis-e-finais-de-semana)
- [Análise 2 — Condições meteorológicas](#análise-2--condições-meteorológicas)
- [Conclusão geral](#conclusão-geral)
- [Limitações](#limitações)
- [Próximos passos](#próximos-passos)
- [Fontes](#fontes)

## Problema de negócio

Nas rodovias federais brasileiras, parte dos acidentes resulta em mortes, enquanto os recursos de fiscalização e prevenção são limitados. Identificar em quais momentos e condições os acidentes registrados apresentam maior gravidade pode ajudar a orientar a investigação e a priorização das ações preventivas.

## Perguntas analíticas

1. Os acidentes registrados aos finais de semana apresentam uma proporção de ocorrências fatais superior à dos dias úteis?
2. Nos finais de semana, a proporção de acidentes fatais é maior sob clima adverso do que sob clima normal?

## Base de dados

| Item | Descrição |
| --- | --- |
| Fonte | Polícia Rodoviária Federal (PRF) — Dados Abertos |
| Período | Janeiro a setembro de 2026 |
| Data de acesso | 02/11/2026 |
| Abrangência | Rodovias federais brasileiras |
| Unidade de observação | Uma ocorrência de acidente de trânsito por linha |
| Total de registros | 54.895 |

## Preparação dos dados

### Limpeza e consistência

- Verificação de valores ausentes e linhas duplicadas: nenhum caso identificado no trabalho.
- Correção de uma ocorrência que apresentava mortos registrados, mas não estava classificada como `Com Vítimas Fatais` na coluna `classificacao_acidente`.

### Criação de variáveis

| Variável | Finalidade |
| --- | --- |
| `tipo_dia` | Separar dias úteis, finais de semana e feriados conforme as regras do estudo. |
| Classificação do acidente | Agrupar causas a partir da coluna `causa_acidente`, identificando registros classificados como fator humano. |
| Classificação meteorológica | Agrupar condições em Normal, Adverso e Excluir. |

A classificação de fator humano foi utilizada no trabalho como aproximação de imprudência humana; não demonstra por si só a responsabilidade do condutor.

## Regras de negócio e metodologia

### Classificação dos dias

- **Dias úteis:** segunda a sexta-feira, exceto as datas separadas como feriados no estudo.
- **Fim de semana:** sábado e domingo.
- **Feriados:** datas separadas da comparação de dias úteis: 01/01, 17/02, 03/04, 21/04, 01/05, 04/06 e 07/09.

A separação foi motivada pela hipótese de que os deslocamentos nessas datas podem ter características diferentes dos dias úteis regulares.

### Taxa de letalidade

$$
\text{Taxa de letalidade (\%)} = \frac{\text{Acidentes com vítimas fatais}}{\text{Total de acidentes do grupo}} \times 100
$$

O numerador corresponde ao número de ocorrências com pelo menos uma morte, não à quantidade total de pessoas mortas. A métrica avalia a gravidade entre acidentes já registrados, sem medir o risco de sofrer um acidente.

### Classificação das condições meteorológicas

| Condição meteorológica | Ocorrências | Classificação |
| --- | ---: | --- |
| Céu Claro | 34.368 | Normal |
| Nublado | 8.823 | Normal |
| Sol | 2.737 | Normal |
| Chuva | 5.484 | Adverso |
| Garoa/Chuvisco | 2.067 | Adverso |
| Nevoeiro/Neblina | 633 | Adverso |
| Granizo | 2 | Adverso |
| Neve | 1 | Adverso |
| Ignorado | 706 | Excluir |
| Vento | 74 | Excluir |
| **Total** | **54.895** | |

A categoria Normal reúne condições sem os fenômenos adversos selecionados no estudo. Ignorado e Vento foram excluídos da comparação meteorológica por insuficiência de informação para enquadrá-los com segurança em um dos dois grupos.

## Análise 1 — Dias úteis e finais de semana

### Menos ocorrências, maior proporção de acidentes fatais

![Comparação do volume de acidentes e da taxa de letalidade entre dias úteis e finais de semana](images/02-volume-letalidade.png)

Os dias úteis concentraram 36.098 ocorrências, enquanto os finais de semana registraram 17.447. Apesar do menor volume absoluto, os acidentes de sábado e domingo apresentaram uma proporção maior de ocorrências fatais.

> Nota de revisão: o gráfico original informa taxa arredondada de 7% nos dias úteis e 8% nos finais de semana, mas o texto do documento informa 6% e 8%. É necessário conferir o numerador de acidentes fatais dos dias úteis na planilha antes de publicar o valor definitivo.

### Comportamento e luminosidade: o perfil dos acidentes muda

![Participação de cinco causas comportamentais e distribuição parcial das fases do dia](images/03-causas-luminosidade.png)

A participação de cinco causas comportamentais selecionadas — ingestão de álcool, velocidade incompatível, condutor dormindo, trânsito na contramão e ultrapassagem indevida — passou de **15% nos dias úteis para 25% nos finais de semana**.

A participação das ocorrências em plena noite também aumentou, de **31% para 42%**. O pleno dia continuou sendo a fase mais frequente nos finais de semana, com 48% dos registros.

Esses resultados mostram uma mudança no perfil das ocorrências, mas não permitem concluir que esses fatores explicam a maior letalidade. Os percentuais consideram todos os acidentes de cada grupo, fatais ou não.

<details>
<summary>Notas metodológicas sobre a visualização</summary>

A fase do dia corresponde à condição de luminosidade registrada no boletim, não necessariamente a um intervalo fixo de horário. As barras não somam 100% porque as demais fases do dia não foram exibidas. Os gráficos de volume e taxa são apresentados lado a lado para distinguir frequência absoluta de gravidade proporcional.

</details>

**Resultado da análise 1:** a hipótese de maior letalidade observada nos finais de semana foi sustentada pela comparação descritiva.

## Análise 2 — Condições meteorológicas

Chuva, neblina e baixa visibilidade podem dificultar a condução. Entretanto, essas condições também estão associadas a uma maior proporção de acidentes fatais nos finais de semana?

### Seleção dos acidentes comparáveis

Dos 17.447 acidentes registrados aos finais de semana, 276 foram excluídos da comparação meteorológica, resultando em 17.171 ocorrências analisadas.

![Indicadores dos acidentes de fim de semana por condição meteorológica](images/04-indicadores-clima.png)

| Condição meteorológica | Sábado | Domingo | Total |
| --- | ---: | ---: | ---: |
| Céu Claro | 5.381 | 5.470 | 10.851 |
| Nublado | 1.417 | 1.385 | 2.802 |
| Sol | 407 | 378 | 785 |
| Chuva | 895 | 890 | 1.785 |
| Garoa/Chuvisco | 354 | 345 | 699 |
| Nevoeiro/Neblina | 126 | 121 | 247 |
| Granizo | 1 | 1 | 2 |
| Neve | 0 | 0 | 0 |
| **Total** | **8.581** | **8.590** | **17.171** |

### A maior letalidade foi observada sob clima normal

![Quantidade de ocorrências e taxa de letalidade por condição meteorológica](images/06-volume-letalidade-clima.png)

| Indicador | Clima normal | Clima adverso |
| --- | ---: | ---: |
| Acidentes | 14.438 | 2.733 |
| Participação na base comparável | 84,08% | 15,92% |
| Acidentes fatais | 1.233 | 184 |
| Taxa de letalidade | **8,54%** | **6,73%** |

A diferença entre as taxas apresentadas foi de **1,81 ponto percentual**, em sentido contrário à hipótese inicial.

![Comparação padronizada: aproximadamente nove acidentes fatais a cada cem sob clima normal e sete sob clima adverso](images/05-comparacao-100-acidentes.png)

Para facilitar a interpretação, imagine dois grupos de 100 acidentes já ocorridos: seriam aproximadamente nove acidentes fatais sob clima normal e sete sob clima adverso, mantendo as proporções observadas.

### O padrão se mantém no sábado e no domingo

![Taxas de letalidade sob clima normal e adverso no sábado e no domingo](images/07-clima-sabado-domingo.png)

| Dia | Clima normal | Clima adverso |
| --- | ---: | ---: |
| Sábado | 7,93% | 5,96% |
| Domingo | 9,15% | 7,52% |

A maior proporção de acidentes fatais sob clima normal foi observada nos dois dias. Além disso, o domingo apresentou taxas superiores às do sábado nas duas condições meteorológicas.

**Resultado da análise 2:** a hipótese inicial não foi confirmada. Entre os acidentes comparáveis registrados aos finais de semana, a letalidade foi maior sob clima normal. Isso não significa que dirigir sob condições adversas seja mais seguro.

## Conclusão geral

Os resultados evidenciam que o maior volume de acidentes não corresponde necessariamente à maior proporção de ocorrências fatais. Os finais de semana apresentaram maior letalidade observada do que os dias úteis, e, dentro dos finais de semana, essa proporção foi superior sob clima normal.

As diferenças no perfil comportamental e na luminosidade justificam investigações adicionais. Para a prevenção, os resultados sugerem que a atenção às ocorrências graves nos finais de semana não deve se limitar às condições meteorológicas adversas.

## Limitações

- A análise é descritiva: associação não significa causalidade.
- A base não informa o fluxo de veículos nem a exposição dos motoristas a cada condição meteorológica, impedindo estimar o risco de sofrer um acidente.
- Velocidade, comportamento, luminosidade e características das rodovias podem influenciar as diferenças observadas; o estudo não controla esses fatores conjuntamente.
- As comparações de causas e luminosidade não estão restritas a acidentes fatais.
- Os resultados se referem aos registros em rodovias federais de janeiro a setembro de 2026; não representam todo o ano nem todas as vias brasileiras.

## Próximos passos

- Cruzar as causas comportamentais e a fase do dia com a letalidade dos acidentes.
- Investigar a associação entre clima e letalidade considerando simultaneamente as demais características das ocorrências.
- Complementar os dados, se disponíveis, com informações sobre volume de tráfego e exposição para investigar risco de acidentes.

## Fontes

- [PRF — Dados Abertos](https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dados-abertos-da-prf)
- [PRF — Dicionário de dados de acidentes](https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dicionario-acidentes)
- [Calendário utilizado no trabalho — perfil do Senado Federal](https://www.instagram.com/p/DS9sSCJgUKn/)

Data de acesso à base: 02/11/2026.

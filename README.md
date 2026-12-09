# Case de análise de acidentes no trânsito em 2026

<p align="justify"><a href="https://drive.google.com/file/d/1A3IirNm0AzRaSosA1IS94DOVmvKsn0Ol/view">https://drive.google.com/file/d/1A3IirNm0AzRaSosA1IS94DOVmvKsn0Ol/view</a></p>

## Contexto da base de dados

<p align="justify">A base reúne os acidentes registrados pela Polícia Rodoviária Federal (PRF) nas rodovias federais brasileiras (as BRs, como a BR-116 e a BR-101), a partir dos Boletins de Acidente de Trânsito publicados no portal de Dados Abertos.</p>

<div align="center">

| **Item**                  | **Descrição**                                                                                             |
|---------------------------|-----------------------------------------------------------------------------------------------------------|
| **Fonte**                 | PRF, Dados Abertos: <https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dados-abertos-da-prf> |
| **Data de acesso**        | 02/11/2026                                                                                                |
| **Período**               | Janeiro a setembro de 2026 (dados disponíveis na data do acesso)                                          |
| **Unidade de observação** | Cada linha representa uma ocorrência de acidente de trânsito                                              |
| **Dicionário de dados**   | <https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dicionario-acidentes>                     |

</div>

## Problema de negócio

<p align="justify">Nas rodovias federais, parte dos acidentes resulta em mortes, e os recursos de fiscalização e prevenção são limitados. Saber em quais momentos e condições os acidentes tendem a ser mais graves ajuda a priorizar onde atuar, em vez de distribuir os esforços de forma uniforme.</p>

## Perguntas analíticas

- <p align="justify">Em 2026, os acidentes que ocorrem aos finais de semana (sábado e domingo) possuem uma letalidade (em relação a quantidade de ocorrências) proporcionalmente maior do que os acidentes registrados na rotina de tráfego pesado dos dias úteis (segunda a sexta)?</p>

- <p align="justify">Nos finais de semana, a letalidade dos acidentes é maior sob clima adverso (chuva, garoa, neblina, granizo e neve) do que sob clima normal?</p>

## Limpeza e pré-processamento

### Valores nulos e linhas duplicadas:

<p align="justify">Foram verificadas valores ausentes e linhas duplicadas, mas não foi encontrado nenhum caso.</p>

## Tratamento

### Consistência dos dados: acidentes com vítimas

<p align="justify">Uma linha com mortos registrados não estava classificada como "Com Vítimas Fatais" (coluna classificacao_acidente) e foi corrigida.</p>

### Criação de colunas

#### Coluna "tipo_dia":

<p align="justify">Classifica cada acidente de acordo com o dia da ocorrência, em três categorias:</p>

- <p align="justify">Dias úteis: segunda a sexta-feira, exceto feriados</p>

- <p align="justify">Fim de semana: sábados e domingos</p>

- <p align="justify">Feriado: feriados nacionais ocorridos no período</p>

#### Coluna "Classificação do acidente"

<p align="justify">Com o objetivo de identificar a proporção de acidentes causados por imprudência do condutor, foi criada esta coluna, que classifica a causa do acidente com base na coluna "causa_acidente". Os acidentes marcados como "Fator humano" foram considerados como causados por imprudência humana.</p>

## Regras de negócio

### Feriados

<p align="justify">Feriados nacionais que ocorreram entre segunda a sexta, foram retirados do cálculo de dias úteis (01/01, 17/02, 03/04, 21/04, 01/05, 04/06 e 07/09).</p>

<p align="justify">Lista de feriados: <a href="https://www.instagram.com/p/DS9sSCJgUKn/">https://www.instagram.com/p/DS9sSCJgUKn/</a> (perfil do Senado Federal).</p>

<p align="justify">Em feriados de dia de semana, o padrão de deslocamento tende a se aproximar ao de um dia não útil (menos trajetos de trabalho e mais viagens de lazer).</p>

### Taxa de letalidade

<p align="justify">Taxa de letalidade (%) = (acidentes com vítimas fatais do grupo ÷ total de acidentes do grupo) × 100. A taxa mede a gravidade dos acidentes ocorridos, e não a probabilidade de ocorrerem (a base não traz o fluxo de veículos). Ela conta acidentes fatais, não mortes.</p>

## Análises

### Pergunta 1: fins de semana são mais letais?

<p align="center">
  <img src="images/01-indicadores-gerais.png" alt="Indicadores gerais dos acidentes">
</p>

<p align="justify">Entre janeiro e setembro de 2026, as rodovias federais registraram 54.895 acidentes, dos quais 3.928 tiveram vítimas fatais, o que resulta em uma taxa de letalidade de 7%.</p>

<p align="justify"><strong>Justificativa da visualização:</strong> os cartões numéricos no topo funcionam como âncora de contexto, destacando o tamanho do problema de negócio.</p>

<p align="center">
  <img src="images/02-volume-letalidade.png" alt="Quantidade de acidentes e taxa de letalidade">
</p>

<p align="justify">Ao segmentar esse volume por perfil de dia, observa-se uma inversão clara entre frequência e gravidade: enquanto os dias úteis apresentam maior volume de ocorrências, a taxa de letalidade salta de 6% para 8% aos sábados e domingos.</p>

<p align="justify"><strong>Justificativa de visualização:</strong> Colocar barras verticais lado a lado — uma com o volume absoluto e outra com a taxa proporcional — evidência visualmente a inversão entre Dias úteis e Fim de semana, com cores distintas ajudando a destacar o grupo de maior severidade.</p>

<p align="center">
  <img src="images/03-causas-luminosidade.png" alt="Peso das cinco causas e acidentes por fase do dia">
</p>

<p align="justify">Nos fins de semana, o peso de cinco infrações comportamentais (ingestão de álcool, velocidade incompatível, condutor dormindo, trânsito na contramão e ultrapassagem indevida) sobe de 15% para 25%. Na base da PRF possui outras causas ligadas a imprudência humana, ao considerar elas a representatividade aos finais de semana também é maior em comparação aos dias úteis. Apesar disso, essas 5 causas foram destacadas por serem infrações comportamentais mais críticas.</p>

<p align="justify">Já os acidentes em plena noite passam de 31% para 42% do total, embora o pleno dia continue sendo a fase mais frequente (48%).</p>

<p align="justify"><strong>Justificativa de visualização:</strong> O gráfico de colunas isola o peso percentual das cinco infrações comportamentais críticas, enquanto a barra empilhada compara a distribuição relativa entre <em>Pleno dia</em> e <em>Plena noite</em>. Juntos, esses formatos tornam imediata a leitura de como comportamento e luminosidade mudam.</p>

#### Notas metodológicas

- <p align="justify">Fase do dia: na metodologia da PRF, ela não é definida pelo relógio, e sim pela condição real de luminosidade atestada pelo policial no boletim. Por isso há acidentes no mesmo horário (por exemplo, às 17h) com classificações diferentes.</p>

- <p align="justify">As barras de fase do dia não somam 100% porque as demais fases não foram exibidas.</p>

- <p align="justify">Os gráficos de causas de maior risco e fase do dia têm como denominador o total de acidentes de cada grupo (dias úteis ou fins de semana), contemplando todas as ocorrências registradas no período — com ou sem vítimas fatais.</p>

#### Resultados encontrados

<p align="justify">Embora os finais de semana registrem um volume menor de acidentes, eles apresentam uma taxa de letalidade superior. Isso indica que as colisões ocorridas aos sábados e domingos são, na proporção, mais severas e fatais do que as da rotina dos dias úteis.</p>

- <p align="justify"><strong>Fator Humano:</strong> Aos finais de semana, as cinco infrações comportamentais mais críticas (Álcool, Velocidade, Sono, Contramão e Ultrapassagem) sofrem um salto, passando a ser a causa de 1 a cada 4 acidentes.</p>

- <p align="justify"><strong>Fator Ambiente:</strong> Ocorre uma mudança drástica no perfil de horário. A "Plena Noite" aumenta a representatividade das ocorrências. Esse aumento pode estar associado ao deslocamento de lazer e festas, combinando infrações graves com a baixa visibilidade.</p>

<p align="justify">Os dados indicam a tese que o maior risco nas rodovias federais não reside no tráfego pesado dos dias comerciais, mas sim na mudança de dinâmica aos finais de semana, onde a escuridão da via se soma à imprudência do motorista.</p>

### Pergunta 2 — O clima adverso torna os acidentes mais letais nos finais de semana?

<p align="justify">Chuva, neblina e baixa visibilidade são condições frequentemente associadas a maiores riscos nas rodovias. Afinal, pistas molhadas, menor aderência dos pneus e dificuldades de visibilidade podem comprometer a segurança dos motoristas.</p>

<p align="justify">Nos finais de semana, quando muitas pessoas utilizam as rodovias para lazer e viagens, surge uma questão importante: essas condições meteorológicas também estão associadas a uma maior letalidade dos acidentes?</p>

<p align="justify">Para investigar essa hipótese, analisamos os registros de acidentes nas rodovias federais, comparando a proporção de ocorrências fatais sob clima adverso e clima normal.</p>

<p align="justify">Mas será que os dados confirmam essa percepção?</p>

#### 1. Classificação das condições meteorológicas

<p align="justify">Para responder à pergunta de pesquisa, inicialmente foram analisadas as condições meteorológicas dos 54.895 acidentes registrados entre janeiro e setembro de 2026.</p>

<p align="justify">As dez categorias identificadas foram organizadas em três grupos: Normal, Adverso e Excluir.</p>

- <p align="justify"><strong>Normal:</strong> Esta classificação engloba todos os tipos de condições meteorológicas que não apresentam nenhum risco diretamente ao condutor.</p>

- <p align="justify"><strong>Adverso:</strong> Já a classificação Adverso engloba todos os tipos de condições meteorológicas que apresentam um certo nível de risco ao condutor.</p>

- <p align="justify"><strong>Excluir:</strong> Os registros classificados como Ignorado e Vento foram desconsiderados na comparação, por não atenderem aos critérios definidos. A primeira por não definir qual era a condição climática e a segunda por não ser possível presumir se representa um clima normal ou não.</p>

<div align="center">

| **Condições Meteorológicas** | **Quantidade** | **Classificação** |
|------------------------------|----------------|-------------------|
| Céu Claro                    | 34368          | Normal            |
| Nublado                      | 8823           | Normal            |
| Sol                          | 2737           | Normal            |
| Chuva                        | 5484           | Adverso           |
| Ignorado                     | 706            | Excluir           |
| Garoa/Chuvisco               | 2067           | Adverso           |
| Nevoeiro/Neblina             | 633            | Adverso           |
| Vento                        | 74             | Excluir           |
| Granizo                      | 2              | Adverso           |
| Neve                         | 1              | Adverso           |

</div>

<p align="justify">Após a curadoria, foi definido a separação dos acidentes registrados entre sábados e domingos, conforme a tabela abaixo:</p>

<div align="center">

| **Classificação** | **Sábado** | **Domingo** | **Total Fim de Semana** |
|-------------------|------------|-------------|-------------------------|
| Céu Claro         | 5381       | 5470        | 10851                   |
| Nublado           | 1417       | 1385        | 2802                    |
| Sol               | 407        | 378         | 785                     |
| Chuva             | 895        | 890         | 1785                    |
| Garoa/Chuvisco    | 354        | 345         | 699                     |
| Nevoeiro/Neblina  | 126        | 121         | 247                     |
| Granizo           | 1          | 1           | 2                       |
| Neve              | 0          | 0           | 0                       |

</div>

#### 2. Indicadores gerais — KPIs

<p align="justify">Após a classificação climática e a seleção dos acidentes ocorridos aos sábados e domingos, foram identificadas 17.171 ocorrências com condições meteorológicas comparáveis.</p>

<p align="center">
  <img src="images/04-indicadores-clima.png" alt="Indicadores gerais por condição meteorológica">
</p>

<p align="justify">Desse total, 84,08% dos acidentes analisados ocorreram sob clima normal, enquanto 15,92% foram registrados sob condições adversas.</p>

#### 3. Taxa de letalidade — A principal descoberta

<p align="justify">A taxa de acidentes fatais sob clima normal foi de 8,54%, enquanto sob clima adverso foi de 6,73%.</p>

<p align="center">
  <img src="images/05-comparacao-100-acidentes.png" alt="Comparação a cada 100 acidentes">
</p>

<p align="center">
  <img src="images/06-volume-letalidade-clima.png" alt="Quantidade e taxa de letalidade por condição meteorológica">
</p>

<p align="justify">Para compreender melhor a diferença de letalidade, podemos imaginar dois grupos com 100 acidentes cada, mantendo as proporções identificadas na pesquisa.</p>

<p align="justify">Sob clima normal, aproximadamente 9 de cada 100 acidentes teriam resultado fatal. Já sob clima adverso, seriam aproximadamente 7 de cada 100 acidentes.</p>

<p align="justify">Essa comparação evidencia que, embora o clima adverso possa dificultar as condições de direção, a proporção de acidentes fatais observada foi maior sob clima normal.</p>

<p align="justify">A diferença exata entre as taxas foi de 1,81 ponto percentual, contrariando a hipótese inicial de maior letalidade sob condições meteorológicas adversas.</p>

<p align="justify">Importante: essa comparação considera a gravidade dos acidentes já registrados, não a probabilidade de um motorista sofrer um acidente em cada condição climática.</p>

#### 4. Comparação entre sábado e domingo

<p align="justify">Para verificar se o resultado era consistente, a análise foi aprofundada com a separação dos acidentes entre sábados e domingos.</p>

<p align="justify">Aos sábados, a taxa de acidentes fatais foi de 7,93% sob clima normal, contra 5,96% sob clima adverso. Aos domingos, os percentuais foram de 9,15% e 7,52%, respectivamente.</p>

<p align="center">
  <img src="images/07-clima-sabado-domingo.png" alt="Taxa de letalidade no sábado e no domingo">
</p>

<p align="justify">A comparação revelou duas descobertas importantes:</p>

- <p align="justify">A maior taxa sob clima normal se mantém nos dois dias, reforçando a tendência identificada na análise geral.</p>

- <p align="justify">Os domingos apresentaram taxas de acidentes fatais superiores às dos sábados, independentemente das condições meteorológicas.</p>

<p align="justify">Portanto, a diferença observada na análise geral não depende exclusivamente de um dos dias do final de semana.</p>

#### Resultados encontrados

<p align="justify">A hipótese inicial não foi confirmada. Os dados revelaram que, nos finais de semana, a taxa de acidentes fatais foi maior sob clima normal do que sob condições meteorológicas adversas, contrariando a expectativa inicial da pesquisa.</p>

<p align="justify">Embora essa diferença tenha sido observada tanto aos sábados quanto aos domingos, não é possível estabelecer uma relação de causa e efeito entre as condições climáticas e a gravidade dos acidentes.</p>

<p align="justify">Outros fatores, como velocidade, comportamento dos condutores, características das rodovias e volume de tráfego, podem influenciar os resultados. Além disso, a análise considera apenas acidentes registrados, sem avaliar a exposição dos motoristas às diferentes condições meteorológicas.</p>

<p align="justify">Assim, a principal descoberta não é que o clima normal seja mais perigoso, mas que, entre os acidentes analisados, a proporção de ocorrências fatais foi maior nessa condição.</p>

## Conclusão geral

<p align="justify">A pergunta 1 mostrou que os fins de semana são proporcionalmente mais letais, e a Pergunta 2 mostrou que, dentro deles, o clima adverso não aumenta essa letalidade.</p>

<p align="justify">Uma leitura compatível com esse conjunto é que o risco se concentra em situações em que a condução parece mais segura, o que apontaria para um papel maior do comportamento. Trata-se de uma hipótese: o estudo não cruza comportamento ou luminosidade com a letalidade e não controla outros fatores.</p>

<p align="justify">Para a prevenção, isso sugere que a atenção aos fins de semana não deveria se limitar aos dias de mau tempo. O passo seguinte é testar, em uma análise que combine os fatores de comportamento e período em relação a letalidade..</p>

## Desafios e Aprendizados

<p align="justify">
Foi um grande prazer desenvolver este trabalho como parte da disciplina de Data Visualization, do curso de MBA em Engenharia de Dados. A experiência proporcionou a oportunidade de aplicar os conhecimentos adquiridos em sala de aula em um cenário real de análise de dados.
</p>

<p align="justify">
O meu maior desafio ao longo da construção deste trabalho foi a elaboração do Data Storytelling, principalmente em transformar os resultados obtidos em uma narrativa clara, objetiva e de fácil compreensão.
</p>

<p align="justify">
Considero esse aprendizado importante para o meu desenvolvimento acadêmico e profissional, principalmente por compreender que transformar dados em informações relevantes e comunicá-las de forma acessível é uma competência fundamental para os profissionais da área de dados.
</p>

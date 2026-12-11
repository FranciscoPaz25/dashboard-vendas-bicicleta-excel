# Dashboard de Vendas de Bicicletas (Excel)

Dashboard em Excel que explora quais fatores demográficos e financeiros
estão associados à decisão de comprar uma bicicleta.

![Dashboard](imagens/bike-sales-dashboard.png)

> **Observação:** este é um projeto de aprendizado. Segui o tutorial
> [Full Project in Excel](https://www.youtube.com/watch?v=opJgMj1IUrc),
> do Alex The Analyst, e documentei aqui o processo e o meu entendimento.

## Problema de negócio

Uma empresa de bicicletas quer usar melhor o orçamento de marketing: em vez
de anunciar para todos, quer concentrar as campanhas nos clientes com mais
chance de comprar. Para isso, precisa saber **que perfil de cliente compra mais**.

**Perguntas que a análise responde:**

1. Renda faz diferença? Quem compra ganha mais do que quem não compra?
2. A distância até o trabalho muda a chance de comprar?
3. Qual faixa etária concentra os compradores?

**Decisão que a análise apoia:** em qual público focar as próximas campanhas.

*Cenário fictício: a base vem do tutorial citado acima.*

## Principais resultados

1. **Renda:** em ambos os gêneros, quem comprou bicicleta tem renda média maior.
2. **Distância:** as compras tendem a cair conforme a distância de deslocamento aumenta; as menores distâncias (0–1 e 1–2 milhas) concentram mais compradores.
3. **Idade:** o grupo de meia-idade (31 a 54 anos) é o único com mais compradores do que não compradores.

**Perfil com maior tendência de compra:** pessoas de meia-idade, com renda média mais elevada e que moram relativamente perto do trabalho.

## Dados

A base `bike_buyers` tem **1.000 clientes** com dados demográficos
(idade, estado civil, escolaridade, região), financeiros (renda, imóvel, carros)
e se cada um **comprou ou não** uma bicicleta.

<details>
<summary>📋 Ver todas as colunas (inglês → português)</summary>

| Coluna (original) | Tradução |
|---|---|
| `ID` | Identificador do cliente |
| `Marital Status` | Estado civil |
| `Gender` | Gênero |
| `Income` | Renda anual |
| `Children` | Quantidade de filhos |
| `Education` | Escolaridade |
| `Occupation` | Ocupação |
| `Home Owner` | Possui imóvel |
| `Cars` | Quantidade de carros |
| `Commute Distance` | Distância até o trabalho |
| `Region` | Região |
| `Age` | Idade |
| `Purchased Bike` | Comprou bicicleta (Yes/No) |

</details>

## Etapas do projeto

| Etapa | Aba | Tradução | O que acontece |
|---|---|---|---|
| 1️⃣ Preservar | `bike_buyers` | Compradores de bicicleta | Dados originais, intactos, como backup |
| 2️⃣ Limpar | `Working Sheet` | Planilha de trabalho | Cópia dos dados: limpeza e criação de colunas |
| 3️⃣ Resumir | `Pivot Table` | Tabela dinâmica | Tabelas e gráficos dinâmicos que alimentam o dashboard |
| 4️⃣ Apresentar | `Dashboard` | Painel | Visão final, com filtros interativos |

## Limpeza dos dados

- Remoção de registros duplicados (pelo `ID`)
- Padronização de categorias: `M`/`S` → `Married`/`Single` (casado/solteiro) e `M`/`F` → `Male`/`Female` (masculino/feminino)
- Revisão de ortografia e consistência, incluindo a categoria `10+ Miles` (mais de 10 milhas), para que ela ordene corretamente nos gráficos
- Formatação da coluna `Income` (renda) como moeda, sem casas decimais
- Criação da coluna `Age Brackets` (faixas etárias) com `IF` (`SE`) aninhado: `Adolescent` (abaixo de 31 anos), `Middle-age` (31 a 54 anos) e `Old` (55 anos ou mais)

## Análise e dashboard

Três tabelas dinâmicas com seus gráficos, uma para cada pergunta:

1. **Renda média por gênero × compra de bicicleta** (gráfico de colunas)
2. **Distância de deslocamento × compra de bicicleta** (gráfico de linhas)
3. **Faixa etária × compra de bicicleta** (gráfico de linhas com marcadores)

Três segmentações de dados (slicers) conectadas a todas as tabelas
dinâmicas: `Marital Status` (estado civil), `Region` (região) e
`Education` (escolaridade).

## Limitações

- Os dados mostram associações, não causas.
- A análise é descritiva: não foram aplicados testes estatísticos.
- O dashboard é uma entrega da análise; não medi nenhum impacto no negócio.
- O projeto usa a base e a estrutura de um tutorial.

## Como conferir

Baixe o arquivo `dashboard_vendas_bicicletas.xlsx` e abra no Excel. Na aba
`Dashboard`, use as segmentações de dados para filtrar todos os gráficos
ao mesmo tempo.

## Ferramentas

Microsoft Excel: fórmulas condicionais, limpeza de dados, tabelas dinâmicas,
gráficos dinâmicos e segmentações de dados.

## Próximos passos

- Refazer a análise no Power BI
- Responder às mesmas perguntas com SQL
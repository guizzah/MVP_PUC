# Análise exploratória de dados sobre lesões do futebol

MVP da pós-graduação (PUC) — Análise de Dados e Boas Práticas.
Autor: Rodrigo Guizzardi · Versão entregue: 19/12/2026

Análise descritiva e exploratória (sem modelos de machine learning) do **tempo de afastamento** causado por lesões de jogadores de futebol profissional, com dados do Transfermarkt.

**Google Colab:** https://colab.research.google.com/drive/1adViA_NRSXB5Je-a0UY_xqyj-vsxQxVB

## Conteúdo do repositório

| Arquivo | Descrição |
|---|---|
| `MVP_Analise_Dados_Lesoes_Futebol.ipynb` | Notebook com toda a análise, do problema à conclusão |
| `player_injuries.csv` | Lesões (dataset original, sem alteração) |
| `player_profiles.csv` | Perfis dos jogadores (dataset original, sem alteração) |
| `README.md` | Este arquivo |

Os dois CSVs são cópias dos arquivos do Kaggle, sem alteração. Todo o tratamento é feito em cópias dentro do notebook; nenhum arquivo tratado é exportado.

## Perguntas

A unidade de observação é o **episódio de afastamento** (jogador, data de início e data de término).

| | Hipótese |
|---|---|
| H1 | O tempo de afastamento difere entre os tipos de lesão? |
| H2 | Jogadores jovens se recuperam mais rápido, mesmo dentro da mesma família de lesão? |
| H3 | A posição do jogador está associada ao tipo de lesão? |

## Dados

- **Fonte:** dataset [Most Comprehensive Football Dataset](https://www.kaggle.com/datasets/xfkzujqjvx97n/football-datasets), no Kaggle, com dados originários do Transfermarkt. Licença **CC0 1.0**. Baixado em 01/12/2026.
- **`player_injuries.csv`** (143.195 linhas × 7 colunas): `player_id`, `season_name`, `injury_reason` (texto livre, 349 valores distintos), `from_date`, `end_date`, `days_missed` e `games_missed`.
- **`player_profiles.csv`** (92.671 linhas × 34 colunas): foram usadas 3 colunas: `player_id`, `date_of_birth` e `main_position`.
- **Variável principal:** `days_missed`, muito assimétrica à direita (mediana 22 dias, média 51,7), por isso as análises usam mediana e quartis.
- **Base final tratada:** 141.278 lesões (1,34% removidas) de 34.150 jogadores, entre 1973 e 2025 (a maior parte entre 2014 e 2024).

Variáveis criadas no tratamento:

| Variável | Descrição |
|---|---|
| `injury_family` | Tipo de lesão agrupado por palavras-chave de `injury_reason` em 13 famílias |
| `injury_severity` | Gravidade por faixa de dias: Minimal (1-3), Mild (4-7), Moderate (8-28), Severe (29-180) e Very Severe (mais de 180) |
| `age` e `age_group` | Idade na data da lesão e faixas ≤21, 22-26, 27-31 e 32+ |

O dicionário completo está na seção 2.2 do notebook.

## Como executar

1. Abra o notebook pelo link do Colab acima (ou envie o `.ipynb` ao Google Colab).
2. Use *Ambiente de execução → Reiniciar e executar tudo*.
3. É necessária conexão com a internet: o notebook lê os CSVs deste repositório por URLs `raw.githubusercontent.com`, sem login nem token. Por isso o repositório precisa estar público.

## Estrutura do notebook

1. **Problema e perguntas:** contexto, objetivo e hipóteses
2. **Fonte e significado dos dados:** proveniência, licença e dicionário das variáveis
3. **Ambiente e carregamento**
4. **Análise exploratória:** dimensões, tipos e qualidade (4.1), estatísticas descritivas (4.2) e distribuições (4.3, Figuras 1 a 4)
5. **Pré-processamento e decisões:** plano e prevenção de vazamento (5.1), D1 (5.2), D2 (5.3), D3 (5.4) e estado final dos dados (5.5)
6. **Respostas e conclusão:** tabela de respostas a H1, H2 e H3, síntese e próximos passos; evidências com as Figuras 5 a 8 (6.1)
7. **Checklist de entrega**
8. **Referências**

Decisões documentadas, com comparação de alternativas:

- **D1 — duplicatas:** um registro por episódio; quando há mais de um diagnóstico, fica o de maior prioridade clínica (comparado com manter todos e com manter a primeira linha).
- **D2 — agrupamento de `injury_reason`:** regras de palavras-chave em 13 famílias, comparadas com agrupar só os valores mais frequentes (Top-10, Top-20 e Top-30).
- **D3 — lesões sem `end_date`:** excluídas, porque a duração observada é parcial (lesão em curso).

## Visualizações

| Figura | Conteúdo |
|---|---|
| 1 | Distribuição de `days_missed` (histograma e boxplot, escala logarítmica) |
| 2 | Lesões sem data de término por ano de início |
| 3 | Descrições de lesão mais frequentes (top 15 de `injury_reason`) |
| 4 | Duração do afastamento por idade (mediana, Q1-Q3 e % acima de 180 dias) |
| 5 | Boxplot de `days_missed` por família de lesão (H1) |
| 6 | Composição da gravidade por faixa etária (H2) |
| 7 | Mediana por família de lesão e faixa etária (H2, dentro da mesma família) |
| 8 | Mapa de calor posição × família de lesão (H3) |

## Principais resultados

- **H1 — sim.** O tempo de afastamento difere bastante entre os tipos de lesão: a mediana é de 99 dias em ligamento, 62 em tendão de Aquiles, 58,5 em fratura e 43 em joelho, contra 22 em lesões musculares e 8 em doenças.
- **H2 — não há evidência.** Os jovens não ficam afastados por menos tempo: a mediana é de 27 dias em ≤21 anos e 20 em 32+, e os afastamentos acima de 180 dias são 8,8% em ≤21 contra 4,3% em 32+. Em 11 das 13 famílias de lesão, a mediana de ≤21 é maior que a de 32+. Os dados medem tempo afastado, e não velocidade de recuperação.
- **H3 — parcialmente.** Só os goleiros têm perfil de lesões diferente (mais braço e mão, costas, quadril, ombro e fraturas; menos musculares e tornozelo e pé). Defensores, meio-campistas e atacantes têm perfis muito parecidos.

## Limitações

- Resultados descritivos, sem testes estatísticos e sem relação de causa.
- As famílias de lesão vêm de regras de palavras-chave definidas neste trabalho, sem validação de especialista, e "Unspecified" (lesão não especificada) representa 18,9% da base.
- `days_missed` mede o tempo afastado, e não a velocidade de recuperação: os dados não separam lesão mais grave de recuperação mais lenta.
- A base não traz minutos jogados (as análises por posição são proporções, e não taxas de incidência), nível da liga, cirurgia nem grau da lesão.
- Os dados cobrem de 1973 a 2025, e 13,2% das lesões são anteriores a 2014.

## Referências e licença dos dados

- Waldén, M. et al. Football-specific extension of the IOC consensus statement: methods for recording and reporting of epidemiological data on injury and illness in sport 2020. *British Journal of Sports Medicine*, v. 57, n. 21, p. 1341-1350, 2023. DOI: 10.1136/bjsports-2022-106405.
- Kaggle. *Most Comprehensive Football Dataset*. Dados originários do Transfermarkt. Licença CC0 1.0. https://www.kaggle.com/datasets/xfkzujqjvx97n/football-datasets

Os dados são de domínio público (CC0 1.0). O repositório não define licença própria para o código do notebook.

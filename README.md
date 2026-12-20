# MVP – Análise de Dados: Aluguel de Imóveis no Rio de Janeiro

Análise exploratória e pré-processamento de anúncios de imóveis para alugar na cidade do Rio de Janeiro, desenvolvidos como MVP da disciplina de Análise de Dados.

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VANTONIO10/mvp-analise-aluguel-rio/blob/main/MVP_Analise_Alugueis_Rio.ipynb)

## Objetivo

Entender como a área e a mobília se relacionam com o valor do aluguel no Rio de Janeiro. O objetivo é **descritivo**: explorar os dados, tratar os problemas de qualidade e responder a duas hipóteses, sem treinar modelos.

- **H1:** imóveis mobiliados têm aluguel mais alto que imóveis não mobiliados de área semelhante.
- **H2:** o aluguel cresce com a área do imóvel, mas o valor do aluguel por m² diminui nos imóveis maiores.

## Dados

| Item | Descrição |
|---|---|
| Base | Brazilian Houses to Rent, publicada por Rubens Junior no Kaggle |
| Link original | https://www.kaggle.com/datasets/rubenssjr/brasilian-houses-to-rent |
| Arquivo | `houses_to_rent_v2.csv` (versão 2): 10.692 anúncios de 5 cidades e 13 colunas |
| Coleta | 20/03/2020, por web scraping de um site de aluguéis |
| Licença | CC0: domínio público |
| Recorte usado | Apenas a cidade do Rio de Janeiro: 1.501 anúncios |

O notebook lê o arquivo diretamente deste repositório pelo link raw do GitHub, sem depender de arquivos locais.

## Principais resultados

- **H1 – apoiada:** os imóveis mobiliados têm mediana de aluguel maior em todas as faixas de área. A diferença aparece quase toda nos apartamentos, e os dados mostram associação, não causa.
- **H2 – apoiada em parte:** o aluguel cresce com a área (correlação de Spearman de 0,69), e o aluguel por m² é bem menor nos imóveis acima de 200 m² do que nos de até 50 m². Nas faixas intermediárias, porém, ele não cai de forma contínua.

## Pré-processamento

| Decisão | Problema | Escolha |
|---|---|---|
| D1 | Valor "-" em `andar` (107 anúncios) | Substituído por 0 e criada a coluna `tipo_imovel` (casa ou apartamento) |
| D2 | Valores extremos | Comparação entre a regra do IQR e a remoção só dos erros de registro; removidos apenas os 2 erros |
| D3 | 70 linhas duplicadas | Comparação entre manter e remover; duplicatas removidas |

A base tratada tem 1.429 anúncios e 15 colunas.

## Estrutura do repositório

| Arquivo | Conteúdo |
|---|---|
| `MVP_Analise_Alugueis_Rio.ipynb` | Notebook com toda a análise |
| `houses_to_rent_v2.csv` | Base original, sem alterações |
| `README.md` | Este arquivo |

## Como executar

1. Clique no botão **Abrir no Colab**, no início desta página.
2. No Colab, clique em **Ambiente de execução → Executar tudo**.

Não é preciso instalar nada nem baixar arquivos: os dados são lidos deste repositório.

## Ambiente

Python 3.13, pandas 2.2, NumPy 2.4 e Matplotlib 3.10, conforme as versões registradas no notebook.

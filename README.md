
# PIPELINE ETL & ANALYTICS: Netflix Global Content Insights (2023-2025)

## Visão Geral do Projeto
Este projeto implementa um pipeline ETL (Extract, Transform, Load) completo para analisar dados de conteúdo global da Netflix, focando no período de 2023 a 2025. O objetivo é extrair insights valiosos sobre tendências de produção, popularidade de streams e avaliação de conteúdo, utilizando dados de um dataset disponível no Kaggle. Além disso, são geradas visualizações gráficas para facilitar a compreensão dos resultados.

## Ambiente e Ferramentas
- **Ambiente de Execução:** Google Colaboratory
- **Assistência:** Google Gemini (utilizado para assistência no desenvolvimento, explicações e geração de texto)

## Fonte de Dados
- **Dataset:** Netflix Global Content Insights (2016-2025)
- **Proprietário:** AHSAN SAJJAD (via Kaggle)

## Pipeline ETL

### 1. EXTRACT (Extração)
Esta etapa é responsável por:
- Configurar as credenciais do Kaggle de forma segura no ambiente do Google Colab. É necessário fazer o upload do arquivo `kaggle.json` (token de API do Kaggle) para a pasta `/content` antes da execução para que o sistema o mova e configure.
- Baixar o dataset `netflix-global-content-insights-2016-2025` diretamente do Kaggle.
- Ler o arquivo CSV baixado em um DataFrame do Pandas, com tratamento para diferentes codificações (UTF-8 e ISO-8859-1) caso haja erros de leitura.

### 2. TRANSFORM (Transformação)
A etapa de transformação limpa e prepara os dados para análise, realizando as seguintes operações:
- **Remoção de Nulos:** Linhas com valores ausentes em colunas críticas (`Year`, `Country`, `Viewership`) são removidas.
- **Filtragem por Ano:** O DataFrame é filtrado para incluir apenas registros dos anos de 2023, 2024 e 2025.
- **Remoção de Colunas:** Colunas como `Duration` e `Release Date` são descartadas, pois não são relevantes para a análise atual.
- **Limpeza da Coluna 'Viewership':** Valores na coluna `Viewership` (ex: "33.8M Views") são convertidos para números decimais (ex: 33.8), removendo texto e formatando para cálculos.
- **Renomeação de Colunas:** As colunas são renomeadas de inglês para português (`Title` para `Título`, `Year` para `Ano`, `Viewership` para `Visualizações`, etc.) para maior clareza.
- **Conversão de Tipo:** A coluna `IMDb` é convertida para tipo numérico.
- **Ordenação:** O DataFrame resultante é ordenado por 'Ano' em ordem crescente.

### 3. LOAD (Carga)
- O DataFrame transformado é salvo em um novo arquivo CSV nomeado `netflix_analytics_2023_2025.csv` no diretório `/content` do Colab.

## Análise e Insights
Após a fase ETL, a função `gerar_visualizacoes` produz uma série de gráficos para extrair insights dos dados:

1.  **Quantidade de Produção por País e Ano:** Gráfico de barras mostrando a contribuição de cada país em número de produções anuais, ordenado pelo total de produções.
2.  **Países com Maiores Streams Totais:** Ranking dos países com as maiores visualizações acumuladas (streams).
3.  **Produções Brasileiras: Streams vs. Nota IMDb por Ano:** Análise específica de produções do Brasil, comparando visualizações com a nota IMDb ao longo dos anos. (Nota: Pode gerar aviso se não houver produções brasileiras no período filtrado).
4.  **Crescimento de Streams de Produções Asiáticas:** Gráfico de linha mostrando a evolução das visualizações de países asiáticos.
5.  **Top 10 Títulos Mais Bem Avaliados de 2025 (IMDb):** Lista dos 10 filmes ou séries com as maiores notas IMDb para o ano de 2025.
6.  **Top Gêneros Mais Assistidos por Ano:** Comparativo dos gêneros mais populares em termos de visualizações para cada ano.
7.  **Relação entre Gêneros e Países:** Mapa de calor que mostra a distribuição de gêneros entre os top 5 países, indicando a predominância de certos gêneros em diferentes regiões.

## Como Executar
1.  **Credenciais Kaggle:** Faça o upload do seu arquivo `kaggle.json` para a pasta `/content` no Colab.
2.  **Execução do Notebook:** Execute todas as células do notebook em sequência.

## Dependências
- `pandas`
- `matplotlib`
- `seaborn`
- `kagglehub`

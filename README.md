# Evolucao do Interesse por IA e Dados no Brasil (Google Trends)

## 1. Objetivo do projeto
Analisar como evoluiu o interesse por Inteligencia Artificial e Ciencia de Dados no Brasil nos ultimos 5 anos, com foco em crescimento estrutural, mudancas de patamar e picos de interesse.

## 2. Fonte dos dados
Dados do Google Trends, coletados via biblioteca `pytrends` com os parametros:
- Termos: `ChatGPT`, `Data Science`, `Python`
- Regiao: `BR`
- Periodo: `today 5-y`
- Frequencia: semanal (padrao da API)

## 3. Metodologia resumida
1. Coleta da serie temporal de interesse (`interest_over_time`).
2. Tratamento: remocao de `isPartial`, garantia de indice `datetime` e verificacao de nulos.
3. Analise com tres blocos:
- comparacao temporal dos tres termos;
- maximo historico e medias dos ultimos 12 meses;
- crescimento estrutural medido por variacao percentual entre media dos primeiros 12 meses e media dos ultimos 12 meses.
4. Visualizacoes obrigatorias:
- linha comparativa dos tres termos;
- linha isolada de `ChatGPT`;
- barras de crescimento estrutural percentual.

## 4. Principais insights encontrados
Os insights finais sao calculados e exibidos no notebook, com respostas objetivas para:
- termo de maior crescimento estrutural;
- diferenca entre pico isolado e mudanca persistente em `ChatGPT`;
- estabilidade/crescimento de `Python`;
- relevancia relativa de `Data Science`.

## 5. Tecnologias utilizadas
- Python 3.x
- pytrends
- pandas
- matplotlib
- Jupyter Notebook

## 6. Como reproduzir
```bash
python -m venv .venv
source .venv/bin/activate  # Linux/macOS
pip install pytrends pandas matplotlib notebook
jupyter notebook analysis_google_trends_br.ipynb
```

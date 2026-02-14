# ESPECIFICAÇÃO FINAL

## Projeto: Evolução do Interesse por IA e Dados no Brasil (Google Trends)

------------------------------------------------------------------------

## 1. Objetivo

Analisar a evolução do interesse por Inteligência Artificial e Ciência
de Dados no Brasil nos últimos 5 anos, utilizando dados do Google
Trends, com foco em identificar crescimento estrutural, mudanças de
patamar e picos de interesse.

------------------------------------------------------------------------

## 2. Pergunta de Negócio

Como evoluiu o interesse por IA e Ciência de Dados no Brasil nos últimos
5 anos, e qual termo apresenta maior crescimento estrutural?

------------------------------------------------------------------------

## 3. Decisões Definidas

### Região

Brasil

### Período

Últimos 5 anos (timeframe: `today 5-y`)

### Termos analisados

-   ChatGPT
-   Data Science
-   Python

Justificativa: - ChatGPT representa o boom recente de IA generativa. -
Data Science representa o campo consolidado. - Python representa a base
técnica amplamente utilizada.

------------------------------------------------------------------------

## 4. Ferramentas

-   Python 3.x
-   pytrends
-   pandas
-   matplotlib
-   Jupyter Notebook

------------------------------------------------------------------------

## 5. Estrutura do Notebook

### 1. Contextualização

Breve explicação: - Crescimento do interesse por IA nos últimos anos -
Relevância de monitorar tendências de busca - Objetivo da análise

------------------------------------------------------------------------

### 2. Coleta de Dados

Configuração: - Conexão via TrendReq - Região: geo="BR" - Timeframe:
"today 5-y"

Extrair: - Série temporal de interesse ao longo do tempo

------------------------------------------------------------------------

### 3. Tratamento

-   Remover coluna `isPartial`
-   Garantir índice como datetime
-   Verificar valores nulos
-   Manter dados semanais (padrão do Google Trends)

------------------------------------------------------------------------

### 4. Análise

Serão feitas as seguintes análises:

1.  Gráfico temporal comparativo dos três termos
2.  Identificação do valor máximo histórico de cada termo
3.  Cálculo da média dos últimos 12 meses para cada termo
4.  Comparação entre média dos primeiros 12 meses vs últimos 12 meses
    (para medir crescimento estrutural)

Métrica principal de crescimento: Percentual de variação entre média
inicial (ano 1) e média final (ano 5)

------------------------------------------------------------------------

## 6. Visualizações Obrigatórias

1.  Gráfico de linha comparando os três termos ao longo do tempo
2.  Gráfico isolado mostrando apenas "ChatGPT" para evidenciar mudança
    de patamar
3.  Gráfico de barras comparando crescimento percentual dos três termos

------------------------------------------------------------------------

## 7. Critérios Analíticos

Responder objetivamente:

-   Qual termo teve maior crescimento estrutural?
-   O crescimento de ChatGPT representa pico isolado ou mudança
    permanente de nível?
-   Python apresenta estabilidade ou crescimento?
-   Data Science perdeu relevância relativa?

Evitar interpretações especulativas. Basear-se apenas na série temporal
observada.

------------------------------------------------------------------------

## 8. Conclusão Executiva (Obrigatória)

Redigir seção final contendo:

-   Resumo do crescimento relativo
-   Identificação de mudança estrutural
-   Interpretação sobre maturidade vs hype
-   Implicação estratégica (ex: consolidação da IA no Brasil)

Limite: 10 a 15 linhas.

------------------------------------------------------------------------

## 9. Estrutura do README.md

O README deverá conter:

1.  Objetivo do projeto
2.  Fonte dos dados (Google Trends via pytrends)
3.  Metodologia resumida
4.  Principais insights encontrados
5.  Tecnologias utilizadas
6.  Como reproduzir o projeto (pip install + execução)

------------------------------------------------------------------------

## 10. Critério de Encerramento

O projeto está concluído quando:

-   Notebook organizado e limpo
-   Gráficos legíveis
-   Conclusão clara
-   Repositório publicado no GitHub com README completo

Sem otimizações extras. Sem expansão de escopo.

------------------------------------------------------------------------

## 11. Tempo de Execução Planejado

-   Setup e coleta: 15 minutos\
-   Tratamento e análise: 25 minutos\
-   Visualizações finais: 10 minutos\
-   Conclusão e README: 10 minutos

Total: 1 hora

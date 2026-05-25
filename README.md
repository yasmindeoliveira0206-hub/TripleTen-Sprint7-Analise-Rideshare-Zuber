# TripleTen Sprint 7: Análise de Dados de Rideshare em Chicago (Zuber) 🚕📊

Este repositório contém o projeto final da sétima sprint do curso de Análise de Dados da TripleTen. O projeto foca na análise de dados de uma nova empresa de compartilhamento de viagens (rideshare) chamada **Zuber**, que está sendo lançada em Chicago.

## 📋 Contexto do Negócio
O objetivo é encontrar padrões nas informações disponíveis para entender as preferências dos passageiros e o impacto de fatores externos (como o clima) nas viagens. A análise visa apoiar a Zuber na tomada de decisões estratégicas para competir no mercado de Chicago, dominado por grandes empresas de táxi.

## 🛠️ Tecnologias e Ferramentas
*   **Python 3.x**
*   **Pandas:** Manipulação de dados e integração de resultados vindos de consultas SQL.
*   **Matplotlib & Seaborn:** Visualização de dados para identificar as empresas de táxi dominantes e os bairros com maior volume de destinos.
*   **SciPy (stats):** Realização de testes de hipóteses estatísticas para validar o impacto do clima na duração das viagens.

## 🚀 Desafios Técnicos Superados
Este projeto envolveu uma abordagem híbrida de análise, utilizando dados previamente extraídos via SQL:
*   **Análise de Competitividade:** Identificação das 10 principais empresas de táxi em termos de número de corridas, permitindo um benchmarking para a Zuber.
*   **Mapeamento de Demanda Geográfica:** Identificação dos bairros de Chicago que mais recebem passageiros (drop-off locations), como Loop, River North e Streeterville.
*   **Teste de Hipótese Estatística:**
    *   **Hipótese:** "A duração média das viagens do Loop para o Aeroporto Internacional O'Hare muda nos sábados chuvosos."
    *   Utilização do **Teste t para amostras independentes** para comparar as médias de duração de viagens em dias de sol vs. dias de chuva.
*   **Visualização Estratégica:** Criação de gráficos de barras para comunicar de forma clara quais são os mercados e destinos prioritários.

## 📊 Principais Insights
*   Identificação das empresas líderes (como Flash Cab e Taxi Affiliation Services) e a enorme diferença de volume entre elas e as menores.
*   Confirmação estatística de que o clima afeta significativamente a duração das viagens para o aeroporto, o que é crucial para a precificação dinâmica e estimativas de tempo da Zuber.

## 📁 Estrutura do Repositório
*   `notebook.ipynb`: O notebook Jupyter contendo a análise exploratória, visualizações e o teste de hipótese.
*   `README.md`: Este arquivo com a apresentação do projeto.

---
*Este projeto faz parte da minha formação como Analista de Dados na TripleTen Brasil.*

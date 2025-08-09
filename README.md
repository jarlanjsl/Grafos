# Resumo do Projeto de Análise de Redes

Este projeto, desenvolvido para a disciplina de **Mineração com Grafos**, pelo aluno **Jarlan Silva de Lima** (matrícula: **2427608**), tem como objetivo analisar e extrair dados de 10 redes complexas. O trabalho foi dividido em duas partes, cada uma com um notebook específico.

---

### **1. Extração de Dados (`extracao_dados_para_csv.ipynb`)**

Este primeiro notebook é a espinha dorsal do projeto, focado na coleta e processamento inicial dos dados.

**Características principais:**
* **Carregamento Robusto**: Implementa múltiplas abordagens para carregar arquivos de texto (.txt) de diferentes formatos.
* **Amostragem Inteligente**: Para redes com mais de 15.000 nós, o script aplica o LCC (Largest Connected Component) para simplificar a análise e realiza uma amostragem de 15.000 nós para calcular métricas de distância, como a média das distâncias entre pares.
* **Métricas Completas**: O script calcula uma vasta gama de estatísticas descritivas, incluindo tamanho da rede, número de arestas, grau médio (e suas variações de mínimo, máximo, mediana e desvio padrão), diâmetro e média das distâncias.
* **Exportação de Resultados**: Todos os dados processados são exportados para um arquivo CSV chamado `resultados_analise_redes_txt.csv`, que será utilizado na segunda etapa do projeto.

### **2. Análise e Visualização (`analise_redes_final.ipynb`)**

A segunda parte do projeto se dedica a interpretar e visualizar os dados extraídos no primeiro notebook.

**Principais funcionalidades:**
* **Importação de Dados**: O notebook carrega o arquivo `resultados_analise_redes_txt.csv` para iniciar a análise e a visualização.
* **Análise Descritiva**: Apresenta uma tabela resumida com as estatísticas principais de cada rede, facilitando a comparação visual.
* **Visualização Gráfica**: Utiliza gráficos de barras para comparar métricas chave entre as redes, como o número de nós, o número de arestas, o grau médio, o diâmetro e a média das distâncias entre pares.
* **Estatísticas Detalhadas**: Fornece uma seção de saída detalhada, mostrando todas as métricas calculadas para cada uma das 10 redes.

---

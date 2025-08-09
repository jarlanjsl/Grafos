Este projeto, desenvolvido para a disciplina de Mineração com Grafos pelo aluno Jarlan Silva de Lima (matrícula: 2427608), é dividido em dois notebooks para a análise de 10 redes diferentes.

Primeira Etapa: Extração de Dados (extracao_dados_para_csv.ipynb)
O primeiro notebook, extracao_dados_para_csv.ipynb, é responsável pela extração das estatísticas descritivas de redes complexas a partir de arquivos .txt. Suas principais características incluem:

Carregamento robusto: O script tenta múltiplas abordagens para ler os arquivos de rede.

Amostragem inteligente: Para redes muito grandes (acima de 15.000 nós), ele aplica o LCC (Maior Componente Conectado) e uma amostragem de 15.000 nós para calcular métricas como a média das distâncias entre pares.

Cálculo de Métricas: Calcula diversas estatísticas como tamanho da rede, número de links, grau médio, mínimo, máximo, mediana, desvio padrão, diâmetro e média das distâncias entre pares.

Exportação: Os resultados são salvos em um arquivo CSV chamado "resultados_analise_redes_txt.csv" para posterior análise.

Segunda Etapa: Análise e Visualização (analise_redes_final.ipynb)
O segundo notebook, analise_redes_final.ipynb, utiliza o arquivo CSV gerado na primeira etapa para aprofundar a análise e visualização dos dados. Ele realiza as seguintes ações:

Carregamento e Preparação: Carrega o arquivo CSV em um DataFrame do Pandas, preparando os dados para a visualização.

Visualização Gráfica: Gera gráficos de barras para comparar as diferentes redes com base em métricas como número de nós, arestas, grau médio, diâmetro e média das distâncias.

Análise Detalhada: Apresenta uma tabela e estatísticas detalhadas de cada rede, incluindo informações sobre conectividade e o número de componentes conectados

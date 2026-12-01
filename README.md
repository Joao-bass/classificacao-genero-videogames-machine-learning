# Classificação de Gêneros de Videogames com Machine Learning

## Sobre o projeto

Projeto desenvolvido durante o curso de **Inteligência Generativa Aplicada à Programação**, com apoio de ferramentas de Inteligência Artificial.

O objetivo foi desenvolver um modelo de Machine Learning capaz de prever o gênero de videogames utilizando características como plataforma, ano de lançamento, publicadora e dados de vendas.

## Tecnologias utilizadas

- Python
- Pandas
- Scikit-learn
- Google Colab
- Random Forest

## Etapas do projeto

1. Carregamento e exploração dos dados.
2. Tratamento e limpeza de valores ausentes.
3. Separação das características e variável-alvo.
4. Preparação dos dados com `get_dummies()`.
5. Divisão dos dados em treinamento (80%) e teste (20%).
6. Criação e treinamento do modelo Random Forest.
7. Realização das previsões.
8. Avaliação dos resultados.

## Resultados

O modelo apresentou uma acurácia de **33,51%** nos dados de teste.

A avaliação também utilizou as métricas Precision, Recall e F1-score para analisar o desempenho da classificação em cada gênero.

## Arquivos

- `classificacao_generos_videogames.ipynb`: notebook contendo o desenvolvimento, códigos e resultados.
- `vgsales.csv`: conjunto de dados utilizado no projeto.

## Conclusão

O projeto proporcionou uma experiência prática com as etapas de desenvolvimento de um modelo de Machine Learning, desde a preparação dos dados até a avaliação dos resultados.

Os resultados demonstraram oportunidades de melhoria no desempenho do modelo por meio de ajustes nos dados e nos parâmetros do algoritmo.

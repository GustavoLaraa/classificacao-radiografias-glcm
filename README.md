
# Classificação de Radiografias utilizando GLCM e Random Forest

Projeto final da disciplina de Processamento de Imagens da Universidade Tecnológica Federal do Paraná (UTFPR).

## 1. Objetivo

O objetivo deste projeto é desenvolver um sistema de classificação de radiografias de tórax, utilizando técnicas de processamento de imagens, extração de características de textura e aprendizado de máquina.

O sistema realiza a classificação das imagens em duas categorias:

- COVID-19
- Normal

## 2. Tecnologias utilizadas

- Python
- Google Colab
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-image
- Scikit-learn

## 3. Dataset

Foi utilizado o conjunto de radiografias disponibilizado no material da disciplina, contendo 280 imagens distribuídas igualmente entre as duas classes.

| Classe | Treinamento | Teste | Total |
|---|---:|---:|---:|
| COVID-19 | 112 | 28 | 140 |
| Normal | 112 | 28 | 140 |
| Total | 224 | 56 | 280 |

A divisão corresponde a 80% das imagens para treinamento e 20% para teste.

## 4. Metodologia

O desenvolvimento foi dividido nas seguintes etapas:

1. Importação das bibliotecas.
2. Carregamento e extração do dataset.
3. Análise e visualização das imagens.
4. Pré-processamento das radiografias.
5. Extração de características utilizando GLCM.
6. Construção dos conjuntos de treinamento e teste.
7. Treinamento do classificador Random Forest.
8. Avaliação das métricas de desempenho.
9. Construção da matriz de confusão.
10. Demonstração prática da classificação.

## 5. Pré-processamento

As imagens foram submetidas às seguintes operações:

- Leitura em escala de cinza.
- Redimensionamento para 128 x 128 pixels.
- Quantização para 32 níveis de cinza.

Essas operações permitem padronizar as imagens e reduzir o custo computacional da extração de características.

## 6. Extração de características - GLCM

A técnica Gray-Level Co-occurrence Matrix (GLCM) foi utilizada para analisar a textura das radiografias por meio da relação entre os níveis de cinza dos pixels vizinhos.

Foram utilizadas as seguintes configurações:

- Distâncias: 1 e 2 pixels.
- Orientações: 0°, 45°, 90° e 135°.
- Níveis de cinza: 32.
- Matriz simétrica e normalizada.

As propriedades extraídas foram:

- Contraste.
- Dissimilaridade.
- Homogeneidade.
- Energia.
- Correlação.
- ASM (Angular Second Moment).

Cada imagem foi representada por um vetor de 48 características.

## 7. Classificador Random Forest

O algoritmo Random Forest foi utilizado para realizar a classificação das radiografias a partir das características extraídas.

Configurações utilizadas:

- Número de árvores: 200.
- Random state: 42.
- Imagens de treinamento: 224.
- Imagens de teste: 56.

As imagens de teste não foram utilizadas durante o treinamento do modelo.

## 8. Resultados obtidos

O modelo apresentou os seguintes resultados no conjunto de teste:

| Métrica | Resultado |
|---|---:|
| Acurácia | 94,64% |
| Precisão média | 94,70% |
| Recall médio | 94,64% |
| F1-score médio | 94,64% |

Das 56 imagens avaliadas:

- 53 foram classificadas corretamente.
- 3 foram classificadas incorretamente.

## 9. Matriz de confusão

| Classe real / prevista | COVID-19 | Normal |
|---|---:|---:|
| COVID-19 | 26 | 2 |
| Normal | 1 | 27 |

A matriz demonstra que o modelo apresentou bom desempenho nas duas classes dentro do conjunto de teste utilizado.

## 10. Como executar o projeto

1. Faça o download do arquivo Classificacao_Radiografias_GLCM.ipynb.
2. Acesse o Google Colab em https://colab.research.google.com/.
3. Abra o notebook.
4. Execute as células na ordem apresentada.
5. Quando solicitado, envie o arquivo Extracao_Classificacao_Colab.zip disponibilizado no material da disciplina.
6. Aguarde o processamento das imagens e o treinamento do modelo.
7. Visualize os gráficos, métricas e resultados da classificação.

O dataset não está incluído neste repositório.

## 11. Conclusão

A combinação da técnica GLCM com o algoritmo Random Forest apresentou resultados satisfatórios na classificação das radiografias do conjunto utilizado.

O modelo alcançou uma acurácia de 94,64%, classificando corretamente 53 das 56 imagens de teste.

O desenvolvimento permitiu aplicar conceitos de processamento digital de imagens, análise de textura, extração de características e aprendizado de máquina.

Como trabalhos futuros, podem ser avaliados outros descritores de textura, classificadores e conjuntos de imagens maiores e mais diversificados.

Este projeto possui finalidade exclusivamente acadêmica e não foi validado para diagnóstico médico.

## 12. Informações acadêmicas

- Instituição: UTFPR
- Disciplina: Processamento de Imagens
- Projeto final
- Ano: 2026

## Integrantes da Equipe

- Marcos Gustavo Lara — [GitHub](https://github.com/GustavoLaraa)
- José Victor Garcia — [GitHub](https://github.com/JvictorGarcia)
- Lucas Nishimura — [GitHub](https://github.com/nishimura-lucas)

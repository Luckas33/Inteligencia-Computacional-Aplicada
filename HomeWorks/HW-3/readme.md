
# Homework 3 --- Inteligência Computacional Aplicada

Este diretório contém os arquivos referentes ao **Homework 3** da disciplina de **Inteligência Computacional Aplicada (ICA)**.

O trabalho aborda a aplicação de modelos de classificação utilizando **Python** e o **Google Colab**, com o objetivo de classificar indivíduos de acordo com indicadores de saúde relacionados à diabetes.

---

## 📁 Estrutura do projeto

```text
HW-3/
│
├── Códigos/
│   └── HomeWork_3.ipynb
│
├── Relatório/
│   └── HomeWork-3-...
│
├── README.md
│
└── TI0175_HW3_assignment.pdf
```

### Códigos

A pasta `Códigos` contém o notebook utilizado para desenvolver e executar a resolução do trabalho:

```text
Códigos/HomeWork_3.ipynb
```

O notebook apresenta o pré-processamento dos dados e a implementação de modelos de classificação, utilizando indicadores de saúde para identificar indivíduos com e sem diabetes.

Entre os modelos desenvolvidos estão:

- Regressão Logística;
- K-Nearest Neighbors (KNN);
- Support Vector Machine (SVM).

Também são realizadas etapas de validação cruzada, ajuste de hiperparâmetros e avaliação dos classificadores por meio de métricas de desempenho e matrizes de confusão.

### Relatório

A pasta `Relatório` contém o relatório final do Homework 3, elaborado no formato de artigo científico seguindo o modelo IEEE.

O documento apresenta a descrição do conjunto de dados, a fundamentação teórica dos métodos utilizados, a metodologia adotada, os resultados obtidos e a comparação entre os modelos de classificação.

### Enunciado

O arquivo `TI0175_HW3_assignment.pdf` contém o enunciado e as instruções fornecidas para o trabalho.

---

## 🔗 Acesso ao projeto

O código está disponível no GitHub:

[Repositório --- Inteligencia-Computacional-Aplicada](https://github.com/Luckas33/Inteligencia-Computacional-Aplicada/tree/main/HomeWorks/HW-3)

O notebook também pode ser executado diretamente pelo Google Colab:

[HomeWork_3.ipynb --- Google Colab](https://colab.research.google.com/drive/1nliwmM_bG5l5G2IWiZS9BqUx_lTSBnlP?usp=sharing#scrollTo=qMs5R7MK_ca6)

---

## 🚀 Como acessar o código

### Opção 1 --- Pelo Google Colab

Acesse diretamente o notebook:

**Google Colab:**

```text
https://colab.research.google.com/drive/1nliwmM_bG5l5G2IWiZS9BqUx_lTSBnlP?usp=sharing#scrollTo=qMs5R7MK_ca6
```

Após abrir o notebook:

1. Clique em **Conectar**, no canto superior direito;
2. Aguarde a conexão com o ambiente de execução;
3. Execute as células na ordem em que aparecem no notebook.

### Opção 2 --- Pelo GitHub

Acesse a pasta `Códigos` no repositório:

```text
HomeWorks/HW-3/Códigos/
```

e abra o arquivo:

```text
HomeWork_3.ipynb
```

O notebook pode ser baixado ou aberto no Google Colab para execução.

---

## ▶️ Como executar o notebook

Após abrir `HomeWork_3.ipynb` no Google Colab:

1. Clique em **Conectar**;
2. Aguarde o ambiente de execução ser iniciado;
3. Execute as células do notebook na ordem apresentada;
4. Aguarde a conclusão de cada etapa;
5. Os resultados, tabelas e gráficos serão exibidos no próprio notebook.

Para executar todas as células de uma vez, utilize:

**Ambiente de execução → Executar tudo**

> Recomenda-se executar as células na ordem em que aparecem, pois algumas variáveis e resultados são utilizados nas etapas seguintes.

---

## 📦 Bibliotecas utilizadas

O notebook utiliza bibliotecas Python para manipulação de dados, análise estatística, desenvolvimento de modelos de classificação e visualização.

Principais bibliotecas:

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

from sklearn.preprocessing import StandardScaler

from sklearn.linear_model import LogisticRegression
from sklearn.neighbors import KNeighborsClassifier
from sklearn import svm

from sklearn.metrics import (
    confusion_matrix,
    classification_report
)

from sklearn.model_selection import cross_val_score
```

O Google Colab normalmente já possui essas bibliotecas instaladas.

Caso seja necessário instalar alguma dependência, utilize:

```python
!pip install nome-da-biblioteca
```

---

## 👥 Autores

- Lucas de Oliveira Sobral - KNN e SVM
- Gustavo Oliveira Seabra - kNN e SVM
- Filipe Alcântara da Costa - Regressão Logística
- Savlio Carvalho Pontes - Regressão Logistíca

---

## 🔗 Links

**GitHub:**

https://github.com/Luckas33/Inteligencia-Computacional-Aplicada/tree/main/HomeWorks/HW-3

**Google Colab:**

[colab.research.google.com/drive/1nliwmM_bG5l5G2IWiZS9BqUx_lTSBnlP?usp=sharing#scrollTo=qMs5R7MK_ca6](https://colab.research.google.com/drive/1nliwmM_bG5l5G2IWiZS9BqUx_lTSBnlP?usp=sharing#scrollTo=qMs5R7MK_ca6)

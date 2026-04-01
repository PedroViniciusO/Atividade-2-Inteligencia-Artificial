# 🤖 DBSCAN: Agrupamento por Densidade na Base de Dados Iris

Este projeto apresenta a implementação do algoritmo **DBSCAN** (Density-Based Spatial Clustering of Applications with Noise) para a disciplina de **Inteligência Artificial**. O objetivo foi analisar como o agrupamento baseado em densidade se comporta ao separar as espécies de flores da base Iris.

### 🛠️ Implementação Técnica

A lógica foi desenvolvida do zero, focando em eficiência e análise de dados:

* **Busca de Vizinhos:** Implementação das funções `db_scan` e `expand` para identificação de núcleos, fronteiras e ruídos.
* **Otimização de Cálculo:** Utilização do valor de $eps^2$ para evitar o custo computacional do cálculo de raízes quadradas na distância euclidiana.
* **Parâmetros Utilizados:** Definidos através de testes como *Epsilon* = 0.5 e *MinSamples* = 5.

### 📊 Principais Descobertas

Durante o desenvolvimento, observamos comportamentos específicos do algoritmo:

* **Isolamento da Setosa:** A espécie *Iris Setosa* foi perfeitamente isolada devido à sua distinção biológica e espacial.
* **Desafio da Densidade:** O algoritmo teve dificuldade em separar *Versicolor* de *Virginica* devido à transição suave de densidade ("ponte" contínua) entre elas.
* **Análise de Correlação:** Variáveis como `petal_length` e `petal_width` apresentaram forte correlação (0.96), facilitando a separação dos grupos.

### 👥 Autores

* **Pedro Vinícius de Oliveira Monteiro**
* **Cauan Halison Arantes de Oliveira**

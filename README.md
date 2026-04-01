# 🤖 DBSCAN: Agrupamento por Densidade na Base de Dados Iris

[cite_start]Este projeto apresenta a implementação do algoritmo **DBSCAN** (Density-Based Spatial Clustering of Applications with Noise) para a disciplina de **Inteligência Artificial**[cite: 1, 3]. [cite_start]O objetivo foi analisar como o agrupamento baseado em densidade se comporta ao separar as espécies de flores da base Iris[cite: 52, 91].

## 🛠️ Implementação Técnica
A lógica foi desenvolvida do zero, focando em eficiência e análise de dados:
* [cite_start]**Busca de Vizinhos:** Implementação das funções `db_scan` e `expand` para identificação de núcleos, fronteiras e ruídos[cite: 9, 13, 45].
* [cite_start]**Otimização de Cálculo:** Utilização do valor de $eps^2$ para evitar o custo computacional do cálculo de raízes quadradas na distância euclidiana[cite: 15].
* [cite_start]**Parâmetros Utilizados:** Definidos através de testes como $Epsilon = 0.5$ e $MinSamples = 5$[cite: 92, 96].

## 📊 Principais Descobertas
[cite_start]Durante o desenvolvimento, observamos comportamentos específicos do algoritmo[cite: 52, 348]:
* [cite_start]**Isolamento da Setosa:** A espécie *Iris Setosa* foi perfeitamente isolada devido à sua distinção biológica e espacial[cite: 352].
* [cite_start]**Desafio da Densidade:** O algoritmo teve dificuldade em separar *Versicolor* de *Virginica* devido à transição suave de densidade ("ponte" contínua) entre elas[cite: 349, 351].
* [cite_start]**Análise de Correlação:** Variáveis como `petal_length` e `petal_width` apresentaram forte correlação ($0.96$), facilitando a separação dos grupos[cite: 88].

## 👥 Autores
* [cite_start]**Pedro Vinícius de Oliveira Monteiro** [cite: 6]
* [cite_start]**Cauan Halison Arantes de Oliveira** [cite: 5]
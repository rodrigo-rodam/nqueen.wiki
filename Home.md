# ♛ Wiki — Problema N-Queens (`nqueen`)

Bem-vindo à Wiki oficial do projeto **[nqueen](https://github.com/rodrigo-rodam/nqueen)** — uma aplicação web e API REST em Python/Flask criada para resolver, armazenar e visualizar soluções do clássico **Problema das N-Rainhas** (*N-Queens Problem*).

> [!NOTE]
> O **Problema das N-Rainhas** consiste em posicionar **$N$ rainhas** em um tabuleiro de xadrez de dimensão **$N \times N$** de modo que **nenhuma rainha possa atacar outra** — ou seja, sem compartilhar a mesma linha, coluna ou diagonal.

---

## 🧭 Navegação da Wiki

| Página | O que você encontra |
| :--- | :--- |
| **[O Problema N-Queens](O-Problema-N-Queens)** | História, regras de ataque, formulação matemática, representação vetorial, crescimento combinatório ($N = 1 \dots 15$) e aplicações práticas na computação. |
| **[Algoritmos de Resolução](Algoritmos-de-Resolucao)** | Comparativo entre Força Bruta, **Backtracking**, **Branch and Bound**, **Algoritmo Genético** e **SAT/BDD (PyEDA)** — com diagramas, complexidade e vínculo direto com o código do projeto. |
| **[Arquitetura e Uso da Aplicação](Arquitetura-e-Uso-da-Aplicacao)** | Fluxo técnico do projeto (Web UI, API Flask-RESTPlus, solver assíncrono e banco), exemplos `curl`, execução local e deploy em Kubernetes (AKS). |

---

## 🎯 Exemplo Rápido ($N = 4$)

Para um tabuleiro $4 \times 4$, existem exatamente **2 soluções possíveis**. Uma delas é representada neste projeto pelo vetor `[2, 4, 1, 3]` (cada posição do vetor indica a **linha** e o número indica a **coluna** da rainha):

| Linha \ Coluna | 1 | 2 | 3 | 4 |
| :---: | :---: | :---: | :---: | :---: |
| **1** | · | ♛ | · | · |
| **2** | · | · | · | ♛ |
| **3** | ♛ | · | · | · |
| **4** | · | · | ♛ | · |

- Nenhuma linha tem mais de uma rainha.
- Nenhuma coluna tem mais de uma rainha.
- Nenhuma diagonal (principal ou secundária) tem mais de uma rainha.

---

## 🚀 Links Úteis do Repositório

- **Código-fonte:** [github.com/rodrigo-rodam/nqueen](https://github.com/rodrigo-rodam/nqueen)
- **Solver principal:** [`app/services/nqueen_services.py`](https://github.com/rodrigo-rodam/nqueen/blob/master/app/services/nqueen_services.py)
- **Endpoints REST:** [`app/endpoints/nqueen.py`](https://github.com/rodrigo-rodam/nqueen/blob/master/app/endpoints/nqueen.py)
- **README do projeto:** [`README.md`](https://github.com/rodrigo-rodam/nqueen/blob/master/README.md)

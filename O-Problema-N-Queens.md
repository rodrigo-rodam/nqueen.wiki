# ♛ O Problema N-Queens

O **Problema das N-Rainhas** (*N-Queens Problem*) é a generalização do clássico quebra-cabeça das **8 Rainhas** (*Eight Queens Puzzle*), um dos problemas mais célebres da Ciência da Computação para ensinar **busca combinatória**, **backtracking** e **satisfação de restrições (CSP)**.

---

## 📜 Breve História

- **1848:** O enxadrista alemão **Max Bezzel** propôs o desafio original das 8 rainhas na revista *Berliner Schachzeitung*.
- **1850:** **Franz Nauck** publicou as primeiras soluções e generalizou o desafio para um tabuleiro $N \times N$ arbitrário.
- **1850:** O matemático **Carl Friedrich Gauss** estudou o problema e inicialmente contou 72 soluções para $N = 8$, posteriormente corrigido para o valor exato de **92 soluções** (12 soluções fundamentais, descartando rotações e reflexões).
- **1972:** **Edsger W. Dijkstra** popularizou o problema na Ciência da Computação ao utilizá-lo como estudo de caso clássico para ilustrar o conceito de **programação estruturada** e **backtracking** em *Notes on Structured Programming*.

---

## ♟️ Regras do Problema

No xadrez, a **Rainha** é a peça com maior alcance: ela ataca qualquer casa localizada na mesma:

1. **Linha horizontal**
2. **Coluna vertical**
3. **Diagonal principal** (direção $\searrow$, de cima-esquerda para baixo-direita)
4. **Diagonal secundária** (direção $\swarrow$, de cima-direita para baixo-esquerda)

O objetivo é posicionar **$N$ rainhas** em um tabuleiro **$N \times N$** de tal forma que **nenhum par de rainhas se ataque**.

---

## 📐 Formulação Matemática

Como há $N$ rainhas em $N$ linhas e nenhuma duas podem compartilhar a mesma linha nem a mesma coluna, toda solução válida pode ser modelada como uma **permutação** $p = (p_1, p_2, \dots, p_N)$ do conjunto $\{1, 2, \dots, N\}$, onde $p_r$ representa a coluna da rainha na linha $r$.

Essa modelagem já satisfaz automaticamente as restrições de linha e coluna. Restam apenas as duas restrições de diagonal para quaisquer duas linhas distintas $i \neq j$:

$$
p_i - i \neq p_j - j \quad \text{(diagonal principal)}
$$

$$
p_i + i \neq p_j + j \quad \text{(diagonal secundária)}
$$

De forma equivalente e compacta:

$$
|p_i - p_j| \neq |i - j| \quad \forall\, i \neq j \in \{1, \dots, N\}
$$

> [!TIP]
> A invariante $r - c = \text{constante}$ identifica exclusivamente cada **diagonal principal** ($\searrow$), e $r + c = \text{constante}$ identifica exclusivamente cada **diagonal secundária** ($\swarrow$). Em um tabuleiro $N \times N$, existem exatamente $2N - 1$ diagonais de cada tipo.

---

## 🧩 Representação no Projeto `nqueen`

Neste projeto, cada solução armazenada no banco de dados e exibida na interface web usa exatamente a representação vetorial 1-based (`solution_array`), gerada por [`QueenService_BackTracking.reduce_board`](https://github.com/rodrigo-rodam/nqueen/blob/master/app/services/nqueen_services.py):

- Cada **índice** (da esquerda para a direita) corresponde à **linha** ($1$ até $N$).
- Cada **valor** corresponde à **coluna** ($1$ até $N$) onde a rainha está posicionada.

### Exemplo real do banco ($N = 8$): `[1, 7, 5, 8, 2, 4, 6, 3]`

| Linha \ Coluna | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | ♛ | · | · | · | · | · | · | · |
| **2** | · | · | · | · | · | · | ♛ | · |
| **3** | · | · | · | · | ♛ | · | · | · |
| **4** | · | · | · | · | · | · | · | ♛ |
| **5** | · | ♛ | · | · | · | · | · | · |
| **6** | · | · | · | ♛ | · | · | · | · |
| **7** | · | · | · | · | · | ♛ | · | · |
| **8** | · | · | ♛ | · | · | · | · | · |

Verificando as invariantes:
- **Colunas:** `{1, 7, 5, 8, 2, 4, 6, 3}` — todas distintas.
- **Diagonais principais ($r - c$):** `{0, -5, -2, -4, 3, 2, 1, 5}` — todas distintas.
- **Diagonais secundárias ($r + c$):** `{2, 9, 8, 12, 7, 10, 13, 11}` — todas distintas.

---

## 📊 Crescimento Combinatório (Número de Soluções)

O número de soluções cresce de maneira superexponencial conforme $N$ aumenta. A tabela abaixo mostra as **soluções totais** ([OEIS A000170](https://oeis.org/A000170)) e as **soluções fundamentais** ([OEIS A002562](https://oeis.org/A002562), considerando equivalentes rotações e reflexões do tabuleiro):

| $N$ | Soluções Totais | Soluções Fundamentais (sem simetrias) | Observação |
| ---: | ---: | ---: | :--- |
| 1 | 1 | 1 | Caso trivial |
| 2 | 0 | 0 | **Sem solução** |
| 3 | 0 | 0 | **Sem solução** |
| 4 | 2 | 1 | Menor $N > 1$ com solução |
| 5 | 10 | 2 | — |
| 6 | 4 | 1 | Curiosamente tem menos soluções que $N = 5$ |
| 7 | 40 | 6 | — |
| 8 | 92 | 12 | Tabuleiro padrão de xadrez |
| 9 | 352 | 46 | — |
| 10 | 724 | 92 | — |
| 11 | 2.680 | 341 | — |
| 12 | 14.200 | 1.787 | — |
| 13 | 73.712 | 9.233 | — |
| 14 | 365.596 | 45.752 | — |
| 15 | 2.279.184 | 285.053 | Mais de 2,2 milhões de tabuleiros válidos |

> [!IMPORTANT]
> **Por que $N = 2$ e $N = 3$ não têm solução?**
> Em um tabuleiro $2 \times 2$, qualquer rainha posicionada ataca todas as outras 3 casas. Em um tabuleiro $3 \times 3$, a primeira rainha em qualquer canto ou borda deixa no máximo 2 casas livres, que sempre se atacam entre si; se colocada no centro, ataca todas as 8 casas restantes. Para **todo $N \ge 4$**, sempre existe ao menos uma solução.

> [!NOTE]
> **Recorde computacional:** A contagem exata para **$N = 27$** foi concluída em 2016 pelo projeto *Q27* (TU Dresden) usando FPGAs, resultando em **234.907.967.154.122.528** soluções totais. Ainda não existe uma fórmula fechada conhecida para o número exato de soluções em função de $N$.

---

## 🌐 Aplicações Práticas na Computação

Embora seja apresentado como um quebra-cabeça de xadrez, o N-Queens representa uma classe fundamental de problemas reais:

- **Problemas de Satisfação de Restrições (CSP):** modelagem de conflitos mútuos entre variáveis (escalonamento de horários, alocação de salas, exames e turnos).
- **Roteamento e Projeto de Circuitos (VLSI):** posicionamento de componentes evitando interferência em trilhas horizontais, verticais e diagonais.
- **Alocação de Memória Paralela:** distribuição de acessos em bancos de memória sem conflito simultâneo.
- **Benchmarking de Algoritmos e Hardware:** teste padrão de desempenho para solvers SAT, programação por restrições, GPU/FPGA e paralelização de busca em árvore.

---

⬅️ **[Início](Home)** | ➡️ **[Algoritmos de Resolução](Algoritmos-de-Resolucao)**

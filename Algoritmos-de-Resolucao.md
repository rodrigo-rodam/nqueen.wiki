# ⚙️ Algoritmos de Resolução

Existem diversas estratégias para resolver o problema N-Queens, dependendo se o objetivo é **encontrar apenas uma solução rapidamente** (mesmo para $N$ muito grande) ou **enumerar todas as soluções possíveis** (como faz a API deste projeto).

---

## 1. Por que Força Bruta não escala?

- **Ingênua (todas as combinações de $N$ casas em $N^2$):** $\binom{N^2}{N}$ estados. Para $N = 8$, são **4.426.165.368** tabuleiros!
- **Restrita a 1 rainha por coluna ($N^N$):** para $N = 8$, são **16.777.216** configurações.
- **Apenas permutações ($N!$):** para $N = 8$, são **40.320** configurações — mas para $N = 14$, já ultrapassa **87 bilhões** ($14! = 87.178.291.200$).

Por isso, algoritmos práticos **podam ramos inválidos cedo** ou usam heurísticas/modelagem simbólica.

---

## 2. Backtracking (Ativo na API do Projeto)

O **Backtracking** constrói a solução coluna por coluna (ou linha por linha). Ao posicionar uma rainha, verifica se ela entra em conflito com as rainhas já posicionadas; se houver conflito, **poda imediatamente toda aquela subárvore** e tenta a próxima posição. Se nenhuma posição na coluna atual for válida, **retrocede** (*backtrack*) para a coluna anterior.

### Árvore de Decisão e Poda ($N = 4$, iniciando pela coluna 1)

```mermaid
flowchart TD
    Root["Início (Col 1)"] --> R1["Col 1 = Linha 1"]
    Root --> R2["Col 1 = Linha 2"]

    R1 --> R1_C2_3["Col 2 = Linha 3"]
    R1 --> R1_C2_4["Col 2 = Linha 4"]
    R1_C2_3 --> X1["Col 3: sem casa segura (Poda / Backtrack)"]
    R1_C2_4 --> R1_C3_2["Col 3 = Linha 2"]
    R1_C3_2 --> X2["Col 4: sem casa segura (Poda / Backtrack)"]

    R2 --> R2_C2_4["Col 2 = Linha 4"]
    R2_C2_4 --> R2_C3_1["Col 3 = Linha 1"]
    R2_C3_1 --> R2_C4_3["Col 4 = Linha 3 -> Solução [3, 1, 4, 2]"]
```

### Pseudocódigo

```text
funcao resolver(tabuleiro, col):
    se col == N:
        registrar_solucao(tabuleiro)
        retornar

    para linha de 0 ate N - 1:
        se eh_seguro(tabuleiro, linha, col):
            tabuleiro[linha][col] = 1
            resolver(tabuleiro, col + 1)
            tabuleiro[linha][col] = 0   // backtrack
```

### No código do projeto
- Implementado em [`QueenService_BackTracking`](https://github.com/rodrigo-rodam/nqueen/blob/master/app/services/nqueen_services.py) e executado em segundo plano pela thread `QueenService`.
- **Vantagem:** completo e determinístico — encontra **100% das soluções** válidas.
- **Complexidade:** pior caso teórico $O(N!)$, porém a poda precoce reduz drasticamente o número de nós visitados na prática.

---

## 3. Branch and Bound (Lookup $O(1)$)

Uma evolução direta do Backtracking tradicional. Em vez de percorrer a linha e as diagonais em loops ($O(N)$) a cada teste de segurança, mantém **três vetores booleanos auxiliares** para consulta em tempo constante **$O(1)$**:

- `rowLookup[r]` — indica se a linha $r$ já está ocupada;
- `slashCodeLookup[r + c]` — indica se a diagonal secundária ($\swarrow$) está ocupada;
- `backslashCodeLookup[r - c + (N - 1)]` — indica se a diagonal principal ($\searrow$) está ocupada.

### No código do projeto
- Presente como implementação experimental em [`QueenService_BranchBounce`](https://github.com/rodrigo-rodam/nqueen/blob/master/app/services/nqueen_services.py) (retorna a primeira solução encontrada).

> [!TIP]
> Para enumerar soluções em grande escala ($N \ge 14$), técnicas adicionais sobre Backtracking / Branch and Bound incluem:
> - **Bitmasks (operações bit a bit):** substitui os vetores booleanos por inteiros de 64 bits, tornando cada passo de verificação apenas operações `|`, `&`, `<<` e `>>`.
> - **Exploração de simetria:** para $N$ par, basta explorar a primeira metade das linhas na primeira coluna e espelhar cada solução encontrada, cortando o tempo de busca pela metade.

---

## 4. Algoritmo Genético (Meta-heurística)

Modela cada tabuleiro candidato como um **cromossomo** (uma permutação de comprimento $N$) e aplica operadores inspirados na evolução biológica:

1. **População inicial:** gera tabuleiros aleatórios.
2. **Função de aptidão (*fitness*):** conta o número de pares de rainhas em ataque (`utilityFunction`). O objetivo é chegar a **0 conflitos**.
3. **Seleção:** mantém os indivíduos com menos conflitos.
4. **Cruzamento (*crossover*) e Mutação:** combina genes e troca posições aleatoriamente para escapar de mínimos locais.

### No código do projeto
- Presente em [`QueenService_Genetic`](https://github.com/rodrigo-rodam/nqueen/blob/master/app/services/nqueen_services.py).
- **Vantagem:** encontra **uma solução** para valores maiores de $N$ sem percorrer toda a árvore.
- **Limitação:** é probabilístico e **não garante enumerar todas as soluções**.

---

## 5. Modelagem SAT / BDD (PyEDA)

Converte o tabuleiro inteiro em uma **fórmula booleana** com $N^2$ variáveis $x_{r,c} \in \{0, 1\}$ (indicando se há rainha na posição $(r, c)$):

- **Linhas (`OneHot`):** exatamente uma variável verdadeira em cada linha.
- **Colunas (`OneHot`):** exatamente uma variável verdadeira em cada coluna.
- **Diagonais (`OneHot0`):** no máximo uma variável verdadeira em cada diagonal principal e secundária.

A fórmula resultante $F = R \land C \land D_{\text{LR}} \land D_{\text{RL}}$ é resolvida por um **SAT Solver / BDD**.

### No código do projeto
- Referenciada (atualmente comentada por compatibilidade de dependência com `pyeda`) como `QueenService_PyEAD` em [`app/services/nqueen_services.py`](https://github.com/rodrigo-rodam/nqueen/blob/master/app/services/nqueen_services.py).

---

## 📋 Comparativo das Abordagens

| Abordagem | Encontra todas as soluções? | Verificação por passo | Melhor cenário de uso | Status no projeto |
| :--- | :---: | :---: | :--- | :--- |
| **Backtracking** | ✅ Sim | $O(N)$ | Enumeração completa para $N$ pequeno/médio | **Ativo na API** |
| **Branch and Bound** | ✅ Sim *(com ajuste para continuar após a 1ª)* | $O(1)$ | Enumeração completa mais rápida | Experimental no código |
| **Algoritmo Genético** | ❌ Não (apenas 1) | $O(N^2)$ / indivíduo | Encontrar uma solução viável para $N$ alto | Experimental no código |
| **SAT / BDD (PyEDA)** | ✅ Sim | Simbólico | Estudo de lógica proposicional / CSP | Comentado no código |

---

⬅️ **[O Problema N-Queens](O-Problema-N-Queens)** | ➡️ **[Arquitetura e Uso da Aplicação](Arquitetura-e-Uso-da-Aplicacao)**

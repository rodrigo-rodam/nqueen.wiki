# 🏗️ Arquitetura e Uso da Aplicação

Esta página documenta como o projeto **[nqueen](https://github.com/rodrigo-rodam/nqueen)** transforma o problema matemático em uma aplicação web + API REST pronta para execução local, Docker e Kubernetes.

---

## 🧭 Visão Geral da Arquitetura

```mermaid
flowchart LR
    User["Navegador / Cliente HTTP"] --> Web["Blueprint Web (app/web/views.py)"]
    User --> API["API REST + Swagger (/api/)"]
    Web -- "HTTP Basic Auth (Client)" --> API
    API --> Service["Thread QueenService (Backtracking)"]
    Service --> DB[("SQLite / PostgreSQL")]
    API --> DB
```

### Principais Componentes

| Módulo | Responsabilidade |
| :--- | :--- |
| [`app/api.py`](https://github.com/rodrigorodam/nqueen/blob/master/app/api.py) | Inicializa Flask, logging, blueprints (`/api` e web) e schema do banco. |
| [`app/endpoints/nqueen.py`](https://github.com/rodrigorodam/nqueen/blob/master/app/endpoints/nqueen.py) | Endpoints REST autenticados com Flask-RESTPlus e HTTP Basic Auth. |
| [`app/services/nqueen_services.py`](https://github.com/rodrigorodam/nqueen/blob/master/app/services/nqueen_services.py) | Implementação do solver N-Queens e execução assíncrona em thread. |
| [`app/services/challenge_services.py`](https://github.com/rodrigorodam/nqueen/blob/master/app/services/challenge_services.py) | Camada de persistência de desafios (`Challenge`) e soluções (`Solution`). |
| [`app/model/models.py`](https://github.com/rodrigorodam/nqueen/blob/master/app/model/models.py) | Modelos SQLAlchemy (`challenge` e `solution`). |
| [`app/web/`](https://github.com/rodrigorodam/nqueen/tree/master/app/web) e [`app/templates/`](https://github.com/rodrigorodam/nqueen/tree/master/app/templates) | Interface web para criar desafios, listar soluções e desenhar o tabuleiro com as rainhas. |

---

## 🗄️ Modelo de Dados

```mermaid
erDiagram
    CHALLENGE ||--o{ SOLUTION : "possui"
    CHALLENGE {
        int challenge_number PK "Tamanho N do tabuleiro"
        int amount_of_solutions "Total de soluções encontradas"
        bool finished "Indica se o processamento concluiu"
    }
    SOLUTION {
        int solution_id PK "ID sequencial"
        int challenge_number FK "Referência ao desafio N"
        text solution_array "Vetor 1-based, ex.: 2, 4, 1, 3"
    }
```

Por padrão (`DB_DRIVER = False` em [`app/settings.py`](https://github.com/rodrigorodam/nqueen/blob/master/app/settings.py)), a aplicação utiliza **SQLite** em `app/data/nqueen.db`. Alterando `DB_DRIVER = True`, ela se conecta ao **PostgreSQL**.

---

## 🔌 Endpoints da API REST

A documentação interativa Swagger fica disponível em `http://localhost:8080/api/`.

Todos os endpoints da API exigem **HTTP Basic Auth** (credenciais padrão definidas em [`app/settings.py`](https://github.com/rodrigorodam/nqueen/blob/master/app/settings.py)).

| Método | Rota | Descrição |
| :---: | :--- | :--- |
| `GET` | `/api/nqueen/challenges` | Lista todos os desafios cadastrados, total de soluções e status (`finished`). |
| `POST` | `/api/nqueen/challenges` | Cria (ou retoma) o cálculo de um desafio para o `challenge_number` informado. |
| `GET` | `/api/nqueen/challenges/<N>/solutions` | Retorna todas as soluções gravadas para o tabuleiro $N \times N$. |

### Exemplos com `curl`

**Listar desafios:**
```bash
curl -u queen:motherofdragons http://localhost:8080/api/nqueen/challenges
```

**Iniciar um novo desafio (ex.: $N = 6$):**
```bash
curl -X POST -u queen:motherofdragons \
  -H "Content-Type: application/json" \
  -d '{"challenge_number": 6}' \
  http://localhost:8080/api/nqueen/challenges
```

**Consultar as soluções de $N = 4$:**
```bash
curl -u queen:motherofdragons http://localhost:8080/api/nqueen/challenges/4/solutions
```

Resposta esperada:
```json
[
  {
    "challenge_number": 4,
    "solution_id": 1,
    "solution_array": "3, 1, 4, 2"
  },
  {
    "challenge_number": 4,
    "solution_id": 2,
    "solution_array": "2, 4, 1, 3"
  }
]
```

---

## 🖥️ Interface Web

- **`/`** — Lista os desafios já salvos e permite submeter um novo valor de $N$.
- **`/solutions?challenge_number=<N>`** — Exibe os vetores de solução encontrados para o desafio $N$.
- **`/board?challenge_number=<N>&solution=<vetor>`** — Renderiza graficamente o tabuleiro $N \times N$ posicionando o ícone da rainha (`static/queen.png`) nas casas correspondentes.

---

## 🚀 Como Executar

### Localmente com Python 3.9 + Gunicorn
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements-docker.txt
mkdir -p logs
PYTHONPATH=. gunicorn --bind 0.0.0.0:8080 --bind '[::]:8080' --worker-class gthread --workers 2 --threads 8 app.wsgi:application
```

### Com Docker Compose
```bash
docker-compose up -d --build
```

### Deploy em Kubernetes (AKS)
Os manifestos estão disponíveis na pasta [`k8s/`](https://github.com/rodrigorodam/nqueen/tree/master/k8s), com guia completo em [`k8s/README.md`](https://github.com/rodrigorodam/nqueen/blob/master/k8s/README.md).

---

> [!WARNING]
> **Cuidados de desempenho com $N$ grande:** Como o número de soluções cresce superexponencialmente ($N = 12$ tem 14.200 soluções; $N = 13$ tem 73.712; $N = 14$ tem 365.596), executar valores altos de $N$ demanda bastante CPU, tempo de escrita em banco e largura de banda ao listar todas as soluções de uma só vez.

---

⬅️ **[Algoritmos de Resolução](Algoritmos-de-Resolucao)** | 🏠 **[Início](Home)**

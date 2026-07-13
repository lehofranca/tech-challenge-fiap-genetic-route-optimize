# 🧠 Tech Challenge Fase 2

## Otimização Inteligente de Rotas Hospitalares utilizando Algoritmo Genético e FastAPI

![Python](https://img.shields.io/badge/Python-3.11-blue)

![FastAPI](https://img.shields.io/badge/FastAPI-0.118-green)

![Pytest](https://img.shields.io/badge/Pytest-9.0-yellow)

![License](https://img.shields.io/badge/Academic_Project-IA_para_Devs-red)

---

# 📖 Sobre o Projeto

Este projeto foi desenvolvido como parte do **Tech Challenge da Pós-Graduação em IA para Devs**.

O objetivo é aplicar conceitos de **Inteligência Artificial**, principalmente **Computação Evolutiva**, para resolver um problema de otimização de rotas hospitalares.

A aplicação utiliza um **Algoritmo Genético (Genetic Algorithm)** para encontrar uma sequência eficiente de entregas, buscando minimizar a distância percorrida entre diferentes pontos.

Além da otimização da rota, o sistema disponibiliza:

- API REST desenvolvida com FastAPI;
- execução do algoritmo genético através de endpoint;
- cálculo de fitness das soluções;
- gráfico da evolução do algoritmo;
- geração de mapa interativo da melhor rota;
- testes automatizados utilizando Pytest.

---

# 🎯 Problema

A distribuição de medicamentos e recursos hospitalares envolve diversas rotas possíveis.

Encontrar manualmente a melhor sequência de entregas representa um problema de **Otimização Combinatória**, semelhante ao clássico:

**Travelling Salesman Problem (TSP)**.

Conforme a quantidade de pontos aumenta, o número de combinações possíveis cresce exponencialmente, tornando inviável avaliar todas as alternativas.

Para resolver esse cenário foi utilizado um **Algoritmo Genético**, uma técnica de Inteligência Artificial inspirada na evolução natural.

---

# 🏗 Arquitetura

```text
                         FastAPI
                            |
                            |
                    Endpoint /optimize
                            |
                            |
                 GeneticAlgorithm
                            |
        +-------------------+-------------------+
        |                   |                   |
        v                   v                   v
 Tournament Selection  Ordered Crossover  Swap Mutation
        |                   |                   |
        +-------------------+-------------------+
                            |
                            v
                    Fitness Evaluation
                            |
                            v
                    Best Chromosome
                            |
              +-------------+-------------+
              |                           |
              v                           v
        ChartService                MapService
              |                           |
              v                           v
 fitness_evolution.png          route_map.html
```

---

# 🧠 Conceitos de IA Aplicados

| Conceito                | Aplicação                     |
| ----------------------- | ----------------------------- |
| Computação Evolutiva    | Algoritmo Genético            |
| Inteligência Artificial | Busca por soluções otimizadas |
| Otimização Combinatória | Planejamento de rotas         |
| Função Fitness          | Avaliação das soluções        |
| Seleção Natural         | Tournament Selection          |
| Recombinação            | Ordered Crossover             |
| Mutação                 | Swap Mutation                 |
| Preservação             | Elitismo                      |

---

# 🧬 Funcionamento do Algoritmo Genético

Cada indivíduo representa uma possível rota.

Exemplo:

```
[2,4,3,1]
```

Representação:

```
Hospital Norte
        ↓
Hospital 4
        ↓
Hospital Sul
        ↓
Hospital Central
```

Cada solução recebe um valor de **fitness**.

Quanto menor o fitness, melhor a rota encontrada.

## Fluxo de execução

```text
População Inicial

        ↓

Avaliação Fitness

        ↓

Seleção

        ↓

Crossover

        ↓

Mutação

        ↓

Nova População

        ↓

Melhor Solução
```

---

# ⚙️ Parâmetros do Algoritmo

| Parâmetro          |                  Valor |
| ------------------ | ---------------------: |
| População          |          50 indivíduos |
| Número de gerações |                    100 |
| Taxa de mutação    |                    10% |
| Seleção            |   Tournament Selection |
| Crossover          | Ordered Crossover (OX) |
| Mutação            |          Swap Mutation |
| Estratégia         |               Elitismo |

---

# 📂 Estrutura do Projeto

```text
tech-challenge-fase2/

├── app/
│
│   ├── data/
│   │   └── deliveries.py
│
│   ├── genetic/
│   │   ├── genetic_algorithm.py
│   │   ├── chromosome.py
│   │   ├── fitness.py
│   │   ├── crossover.py
│   │   ├── mutation.py
│   │   └── selection.py
│
│   ├── models/
│   │   └── delivery.py
│
│   ├── services/
│   │   ├── chart_service.py
│   │   └── map_service.py
│
│   └── main.py
│
├── reports/
│   ├── fitness_evolution.png
│   └── route_map.html
│
├── tests/
│   ├── test_api.py
│   └── test_genetic.py
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

# 🚀 Como Executar

## Clonar o projeto

```bash
git clone https://github.com/SEU-USUARIO/tech-challenge-fase2.git

cd tech-challenge-fase2
```

---

## Criar ambiente virtual

### Windows

```powershell
python -m venv .venv

.\.venv\Scripts\Activate.ps1
```

### Linux / macOS

```bash
python3 -m venv .venv

source .venv/bin/activate
```

---

## Instalar dependências

```bash
pip install -r requirements.txt
```

---

## Executar API

```bash
uvicorn app.main:app --reload
```

API disponível:

```
http://127.0.0.1:8000
```

Swagger:

```
http://127.0.0.1:8000/docs
```

---

# 📡 Endpoints

## GET /

Verifica o funcionamento da API.

Resposta:

```json
{
  "project": "Tech Challenge - Fase 2",
  "course": "Pós-Graduação IA para Devs",
  "api": "FastAPI",
  "algorithm": "Genetic Algorithm",
  "status": "running"
}
```

---

## GET /deliveries

Retorna todas as entregas cadastradas.

---

## GET /optimize

Executa o Algoritmo Genético.

Exemplo real de resposta:

```json
{
  "best_route": [2, 4, 3, 1],
  "fitness": 4.22,
  "population_size": 50,
  "generations": 100,
  "history_points": 101,
  "chart": "reports/fitness_evolution.png",
  "map": "reports/route_map.html",
  "status": "Optimization completed"
}
```

---

# 📊 Resultados Gerados

Durante a execução são criados automaticamente:

## Evolução do Fitness

Arquivo:

```
reports/fitness_evolution.png
```

Representa a evolução da qualidade das soluções ao longo das gerações.

## Mapa da Melhor Rota

Arquivo:

```
reports/route_map.html
```

Mapa interativo contendo a rota encontrada pelo algoritmo.

---

# 📸 Evidências da Execução

## Swagger API

![Swagger](assets/swagger.png)

---

## Evolução do Fitness

![Fitness](assets/fitness_evolution.png)

---

## Melhor Rota

![Mapa](assets/route_map.png)

---

# 🧪 Testes Automatizados

Executar:

```bash
pytest
```

Resultado atual:

```text
6 passed
```

Os testes validam:

✔ funcionamento da API
✔ endpoint principal
✔ listagem de entregas
✔ execução do algoritmo genético
✔ cálculo da função fitness
✔ geração do mapa da rota

---

# 💡 Possíveis Evoluções

- múltiplos veículos;
- restrições de capacidade;
- janelas de atendimento;
- integração com Google Maps;
- cálculo de combustível;
- dados de trânsito em tempo real;
- ajuste automático dos parâmetros do algoritmo;
- comparação com outras metaheurísticas:
  - Simulated Annealing;
  - Particle Swarm Optimization;
  - Ant Colony Optimization.

---

# 👨‍💻 Autor

## Leonardo Mendes de França

**QA Lead | Especialista em Testes | Automação | Python | Inteligência Artificial**

Pós-Graduação em **IA para Devs**

---

# 📚 Referências

- Holland, J. H._Adaptation in Natural and Artificial Systems._
- Goldberg, D. E._Genetic Algorithms in Search, Optimization and Machine Learning._
- Russell, S.; Norvig, P.
  _Artificial Intelligence: A Modern Approach._

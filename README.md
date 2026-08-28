# 🧠 Tech Challenge – Fase 2

## Otimização Inteligente de Rotas Hospitalares com Algoritmo Genético

![Python](https://img.shields.io/badge/Python-3.11-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-0.118-green)
![Pytest](https://img.shields.io/badge/Pytest-9.x-yellow)
![License](https://img.shields.io/badge/Academic_Project-IA_para_Devs-red)

---

## 📖 Sobre o Projeto

Projeto do **Tech Challenge – Fase 2** da Pós-Graduação **IA para Devs (FIAP)**.

O objetivo é aplicar técnicas de Inteligência Artificial para resolver um problema clássico de otimização de rotas hospitalares utilizando **Algoritmos Genéticos**. A solução simula entregas entre hospitais, buscando a sequência de visitas que minimize o custo total da rota.

Entregáveis previstos:

- API REST em FastAPI com documentação Swagger;
- gráfico da evolução do fitness;
- mapa interativo da melhor rota;
- testes automatizados com Pytest.

---

## 🚧 Status atual

O repositório contém apenas a estrutura de pastas: os módulos em `app/` estão vazios e ainda não há `tests/`, `assets/`, `reports/` nem dependências declaradas em `requirements.txt`. As seções abaixo descrevem o design pretendido da solução; os comandos de execução e de testes só funcionarão após a implementação.

---

## 🎯 Objetivo

Encontrar automaticamente a melhor sequência de entregas usando Computação Evolutiva, com:

- população inicial aleatória;
- avaliação por função de fitness;
- seleção por torneio (Tournament Selection);
- crossover ordenado (Ordered Crossover – OX);
- mutação por troca (Swap Mutation);
- elitismo.

---

## 🧠 Conceitos de IA

| Conceito                | Aplicação                     |
| ----------------------- | ----------------------------- |
| Inteligência Artificial | Busca heurística              |
| Computação Evolutiva    | Algoritmo Genético            |
| Otimização              | Planejamento de rotas         |
| Fitness                 | Avaliação dos indivíduos      |
| Seleção Natural         | Tournament Selection          |
| Recombinação            | Ordered Crossover             |
| Mutação                 | Swap Mutation                 |
| Elitismo                | Preservação da melhor solução |

---

## 🏗 Arquitetura

```text
Cliente
   │
   ▼
FastAPI ──► GET /optimize
                │
                ▼
        Algoritmo Genético
                │
     ┌──────────┼──────────┬──────────┐
     ▼          ▼          ▼          ▼
 Seleção    Crossover   Mutação   Elitismo
     └──────────┴──────────┴──────────┘
                │
                ▼
         Função de Fitness
                │
                ▼
          Melhor Solução
           │          │
           ▼          ▼
     ChartService  MapService
           │          │
           ▼          ▼
 fitness_evolution.png  route_map.html
```

---

## ⚙️ Tecnologias

- Python 3.11
- FastAPI
- Uvicorn
- NumPy
- Matplotlib
- Folium
- Pytest

---

## 📂 Estrutura do Projeto

```text
tech-challenge-fiap-genetic-route-optimize/
│
├── app/
│   ├── api/
│   ├── data/
│   ├── genetic/
│   ├── models/
│   ├── services/
│   └── main.py
│
├── assets/           # imagens usadas na documentação
├── reports/          # artefatos gerados em tempo de execução
├── tests/
├── requirements.txt
├── README.md
└── .gitignore
```

---

## 🚀 Instalação

Clonar o repositório:

```bash
git clone https://github.com/lehofranca/tech-challenge-fiap-genetic-route-optimize.git
cd tech-challenge-fiap-genetic-route-optimize
```

Criar o ambiente virtual:

```bash
# Linux / macOS
python3 -m venv .venv
source .venv/bin/activate

# Windows (PowerShell)
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Instalar as dependências:

```bash
pip install -r requirements.txt
```

---

## ▶️ Executando a aplicação

```bash
uvicorn app.main:app --reload
```

- API: http://127.0.0.1:8000
- Swagger: http://127.0.0.1:8000/docs

---

## 📡 Endpoints

| Método | Endpoint      | Descrição                        |
| ------ | ------------- | -------------------------------- |
| GET    | `/`           | Status e informações da aplicação |
| GET    | `/deliveries` | Lista as entregas cadastradas     |
| GET    | `/optimize`   | Executa o Algoritmo Genético      |

### GET /

```json
{
  "project": "Tech Challenge - Fase 2",
  "course": "Pós-Graduação IA para Devs",
  "author": "Leonardo Mendes de França",
  "api": "FastAPI",
  "algorithm": "Genetic Algorithm",
  "status": "running"
}
```

### GET /deliveries

```json
[
  {
    "id": 1,
    "name": "Hospital Central",
    "latitude": -23.5505,
    "longitude": -46.6333,
    "priority": 1,
    "weight": 50.0
  },
  {
    "id": 2,
    "name": "Hospital Norte",
    "latitude": -23.52,
    "longitude": -46.62,
    "priority": 2,
    "weight": 30.0
  },
  {
    "id": 3,
    "name": "Hospital Sul",
    "latitude": -23.6,
    "longitude": -46.65,
    "priority": 3,
    "weight": 20.0
  }
]
```

### GET /optimize

Etapas executadas: criação da população inicial, cálculo do fitness, seleção dos pais, crossover, mutação, elitismo, evolução das gerações e geração do gráfico e do mapa.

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

## 📊 Resultados Gerados

Ao executar `/optimize`, os artefatos são gravados em `reports/`:

```text
reports/
├── fitness_evolution.png
└── route_map.html
```

---

## 🧪 Testes Automatizados

```bash
pytest
```

Os testes devem cobrir:

- algoritmo genético;
- função de fitness;
- geração do mapa;
- endpoints `/`, `/deliveries` e `/optimize`.

---

## 🔮 Possíveis Evoluções

- múltiplos veículos;
- restrições de capacidade por veículo;
- janelas de tempo para entrega;
- cálculo de custo logístico e consumo de combustível;
- otimização multiobjetivo;
- integração com Google Maps API / OpenStreetMap Routing e trânsito em tempo real;
- ajuste automático dos parâmetros do Algoritmo Genético;
- comparação com outras metaheurísticas (PSO, Simulated Annealing, Ant Colony Optimization).

---

## 👨‍💻 Autor

**Leonardo Mendes de França**

QA Lead • Especialista em Testes • Automação • Python • Inteligência Artificial

Pós-Graduação em IA para Devs (FIAP)

---

## 📚 Referências

- GOLDBERG, David E. _Genetic Algorithms in Search, Optimization and Machine Learning_. Addison-Wesley, 1989.
- HOLLAND, John H. _Adaptation in Natural and Artificial Systems_. University of Michigan Press, 1975.
- RUSSELL, Stuart; NORVIG, Peter. _Artificial Intelligence: A Modern Approach_. 4. ed. Pearson, 2021.
- DEB, Kalyanmoy. _Optimization for Engineering Design_. Prentice Hall, 2012.
- MICHALEWICZ, Zbigniew. _Genetic Algorithms + Data Structures = Evolution Programs_. Springer.

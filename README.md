# 🧠 Tech Challenge – Fase 2

# Otimização Inteligente de Rotas Hospitalares com Algoritmo Genético

![Python](https://img.shields.io/badge/Python-3.11-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-0.118-green)
![Pytest](https://img.shields.io/badge/Pytest-9.x-yellow)
![Status](https://img.shields.io/badge/Tests-6_Passed-brightgreen)
![License](https://img.shields.io/badge/Academic_Project-IA_para_Devs-red)

---

# 📖 Sobre o Projeto

Este projeto foi desenvolvido para o **Tech Challenge - Fase 2** da Pós-Graduação **IA para Devs (FIAP)**.

O objetivo consiste em aplicar técnicas de Inteligência Artificial para resolver um problema clássico de otimização de rotas hospitalares utilizando **Algoritmos Genéticos**.

A solução simula entregas entre hospitais, buscando encontrar a sequência de visitas que minimize o custo total da rota.

Durante a execução são gerados automaticamente:

- gráfico da evolução do fitness;
- mapa interativo da melhor rota;
- API REST utilizando FastAPI;
- documentação Swagger;
- testes automatizados com Pytest.

---

# 🎯 Objetivo

Encontrar automaticamente a melhor sequência de entregas utilizando Computação Evolutiva.

O algoritmo utiliza:

- população inicial aleatória;
- avaliação por função de fitness;
- seleção por torneio;
- crossover Ordered Crossover (OX);
- mutação por troca (Swap Mutation);
- elitismo.

---

# 🧠 Conceitos de IA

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

# 🏗 Arquitetura

```text
                    FastAPI
                       │
                       ▼
                GET /optimize
                       │
                       ▼
            GeneticAlgorithm.py
                       │
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
    Selection     Crossover      Mutation
        │              │              │
        └──────────────┼──────────────┘
                       ▼
               Fitness Function
                       ▼
               Melhor Solução
                │           │
                ▼           ▼
        ChartService   MapService
                │           │
                ▼           ▼
      fitness_evolution.png
          route_map.html
```

---

# ⚙️ Tecnologias

- Python 3.11
- FastAPI
- Uvicorn
- NumPy
- Matplotlib
- Folium
- Pytest

---

# 📂 Estrutura do Projeto

```text
tech-challenge-fase2
│
├── app
│   ├── api
│   ├── data
│   ├── genetic
│   ├── models
│   ├── services
│   └── main.py
│
├── assets
│   ├── swagger.png
│   ├── fitness_evolution.png
│   └── route_map.png
│
├── reports
│   ├── fitness_evolution.png
│   └── route_map.html
│
├── tests
├── requirements.txt
├── README.md
└── .gitignore
```

---

# 🚀 Instalação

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

# ▶️ Executando a aplicação

```bash
uvicorn app.main:app --reload
```

API:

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

Retorna informações da aplicação.

Resposta:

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

---

## GET /deliveries

Lista todas as entregas cadastradas.

---

## GET /optimize

Executa o algoritmo genético.

Resposta:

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

Após executar o endpoint `/optimize`, são produzidos automaticamente:

- gráfico da evolução do fitness;
- mapa interativo em HTML;
- resposta JSON contendo a melhor solução encontrada.

---

# 📸 Swagger

![Swagger](assets/swagger.png)

---

# 📈 Evolução do Fitness

![Fitness](assets/fitness_evolution.png)

---

# 🗺 Melhor Rota

![Mapa](assets/route_map.png)

---

# 🧪 Testes Automatizados

Executar:

```bash
pytest
```

Resultado esperado:

```text
=========================
6 passed
=========================
```

Os testes validam:

- algoritmo genético;
- função de fitness;
- geração do mapa;
- API FastAPI;
- endpoint `/deliveries`;
- endpoint `/optimize`.

---

# 🔮 Possíveis Evoluções

- múltiplos veículos;
- restrições de capacidade;
- janelas de tempo;
- integração com Google Maps;
- trânsito em tempo real;
- consumo de combustível;
- ajuste automático dos parâmetros genéticos;
- comparação com outras metaheurísticas (PSO, ACO e Simulated Annealing).

---

# 👨‍💻 Autor

**Leonardo Mendes de França**

QA Lead • Especialista em Testes • Automação • Python • Inteligência Artificial

Pós-Graduação em IA para Devs (FIAP)

---

# 📚 Referências

- Holland, J. H. _Adaptation in Natural and Artificial Systems._
- Goldberg, D. E. _Genetic Algorithms in Search, Optimization and Machine Learning._
- Russell, S.; Norvig, P. _Artificial Intelligence: A Modern Approac_

# 🧠 Tech Challenge – Fase 2

# Otimização Inteligente de Rotas Hospitalares com Algoritmo Genético

![Python](https://img.shields.io/badge/Python-3.11-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-0.118-green)
![Pytest](https://img.shields.io/badge/Pytest-9.x-yellow)
![Status](https://img.shields.io/badge/Tests-6_Passed-brightgreen)
![License](https://img.shields.io/badge/Academic_Project-IA_para_Devs-red)

---

# 📖 Sobre o Projeto

Este projeto foi desenvolvido para o **Tech Challenge - Fase 2** da Pós-Graduação **IA para Devs (FIAP)**.

O objetivo consiste em aplicar técnicas de Inteligência Artificial para resolver um problema clássico de otimização de rotas hospitalares utilizando **Algoritmos Genéticos**.

A solução simula entregas entre hospitais, buscando encontrar a sequência de visitas que minimize o custo total da rota.

Durante a execução são gerados automaticamente:

- gráfico da evolução do fitness;
- mapa interativo da melhor rota;
- API REST utilizando FastAPI;
- documentação Swagger;
- testes automatizados com Pytest.

---

# 🎯 Objetivo

Encontrar automaticamente a melhor sequência de entregas utilizando Computação Evolutiva.

O algoritmo utiliza:

- população inicial aleatória;
- avaliação por função de fitness;
- seleção por torneio;
- crossover Ordered Crossover (OX);
- mutação por troca (Swap Mutation);
- elitismo.

---

# 🧠 Conceitos de IA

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

# 🏗 Arquitetura

```text
                    FastAPI
                       │
                       ▼
                GET /optimize
                       │
                       ▼
            GeneticAlgorithm.py
                       │
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
    Selection     Crossover      Mutation
        │              │              │
        └──────────────┼──────────────┘
                       ▼
               Fitness Function
                       ▼
               Melhor Solução
                │           │
                ▼           ▼
        ChartService   MapService
                │           │
                ▼           ▼
      fitness_evolution.png
          route_map.html
```

---

# ⚙️ Tecnologias

- Python 3.11
- FastAPI
- Uvicorn
- NumPy
- Matplotlib
- Folium
- Pytest

---

# 📂 Estrutura do Projeto

```text
tech-challenge-fase2
│
├── app
│   ├── api
│   ├── data
│   ├── genetic
│   ├── models
│   ├── services
│   └── main.py
│
├── assets
│   ├── swagger.png
│   ├── fitness_evolution.png
│   └── route_map.png
│
├── reports
│   ├── fitness_evolution.png
│   └── route_map.html
│
├── tests
├── requirements.txt
├── README.md
└── .gitignore
```

---

# 🚀 Instalação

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

# ▶️ Executando a aplicação

```bash
uvicorn app.main:app --reload
```

API:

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

Retorna informações da aplicação.

Resposta:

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

---

## GET /deliveries

Lista todas as entregas cadastradas.

---

## GET /optimize

Executa o algoritmo genético.

Resposta:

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

Após executar o endpoint `/optimize`, são produzidos automaticamente:

- gráfico da evolução do fitness;
- mapa interativo em HTML;
- resposta JSON contendo a melhor solução encontrada.

---

# 📸 Swagger

![Swagger](assets/swagger.png)

---

# 📈 Evolução do Fitness

![Fitness](assets/fitness_evolution.png)

---

# 🗺 Melhor Rota

![Mapa](assets/route_map.png)

---

# 🧪 Testes Automatizados

Executar:

```bash
pytest
```

Resultado esperado:

```text
=========================
6 passed
=========================
```

Os testes validam:

- algoritmo genético;
- função de fitness;
- geração do mapa;
- API FastAPI;
- endpoint `/deliveries`;
- endpoint `/optimize`.

---

# 🔮 Possíveis Evoluções

- múltiplos veículos;
- restrições de capacidade;
- janelas de tempo;
- integração com Google Maps;
- trânsito em tempo real;
- consumo de combustível;
- ajuste automático dos parâmetros genéticos;
- comparação com outras metaheurísticas (PSO, ACO e Simulated Annealing).

---

# 👨‍💻 Autor

**Leonardo Mendes de França**

QA Lead • Especialista em Testes • Automação • Python • Inteligência Artificial

Pós-Graduação em IA para Devs (FIAP)

---

# 📚 Referências

- Holland, J. H. _Adaptation in Natural and Artificial Systems._
- Goldberg, D. E. _Genetic Algorithms in Search, Optimization and Machine Learning._
- Russell, S.; Norvig, P. _Artificial Intelligence: A Modern Approach._

# 🚀 Como Executar o Projeto

## 1. Clonar o repositório

```bash
git clone https://github.com/SEU-USUARIO/tech-challenge-fase2.git

cd tech-challenge-fase2
```

---

## 2. Criar o ambiente virtual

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

## 3. Instalar as dependências

```bash
pip install -r requirements.txt
```

---

## 4. Executar a API

```bash
uvicorn app.main:app --reload
```

A aplicação estará disponível em:

```text
http://127.0.0.1:8000
```

Documentação Swagger:

```text
http://127.0.0.1:8000/docs
```

---

# 📡 Endpoints Disponíveis

## GET /

Verifica se a API está em execução.

### Exemplo de resposta

```json
{
  "project": "Tech Challenge - Fase 2",
  "course": "Pós-Graduação IA para Devs",
  "author": "Leonardo Mendes de França",
  "api": "FastAPI",
  "algorithm": "Genetic Algorithm",
  "status": "Running"
}
```

---

## GET /deliveries

Retorna todas as entregas cadastradas.

### Exemplo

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

---

## GET /optimize

Executa o Algoritmo Genético para encontrar a melhor sequência de entregas.

Durante a execução são realizadas as seguintes etapas:

- criação da população inicial;
- cálculo do fitness;
- seleção dos pais;
- crossover;
- mutação;
- elitismo;
- evolução das gerações;
- geração do gráfico de fitness;
- geração do mapa da melhor rota.

### Exemplo de resposta

````json
# 🧠 Tech Challenge – Fase 2

## Hospital Route Optimization using Genetic Algorithms

![Python](https://img.shields.io/badge/Python-3.11-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-0.118-green)
![Pytest](https://img.shields.io/badge/Pytest-9.x-yellow)
![Status](https://img.shields.io/badge/Status-Completed-success)

---

## 📖 About

This project was developed for the **FIAP Tech Challenge – Phase 2** of the **AI for Developers** postgraduate program.

The application uses a **Genetic Algorithm** to optimize hospital delivery routes through a REST API built with **FastAPI**.

The optimization process includes:

- Tournament Selection
- Ordered Crossover (OX)
- Swap Mutation
- Elitism
- Fitness Evaluation

The project also generates:

- 📈 Fitness evolution chart
- 🗺 Interactive route map
- 📄 Swagger documentation
- ✅ Automated tests with Pytest

---

## 🏗 Architecture

```text
Client
   │
   ▼
FastAPI
   │
   ▼
GET /optimize
   │
   ▼
Genetic Algorithm
   │
   ├── Selection
   ├── Crossover
   ├── Mutation
   ├── Fitness
   └── Elitism
   │
   ▼
Best Solution
   │
   ├── Fitness Chart
   └── Route Map
````

---

## ⚙ Technologies

- Python 3.11
- FastAPI
- Uvicorn
- Matplotlib
- Folium
- NumPy
- Pytest

---

## 📂 Project Structure

```text
tech-challenge-fiap-genetic-route-optimize/
│
├── app/
├── assets/
├── reports/
├── tests/
├── requirements.txt
├── README.md
└── .gitignore
```

---

## 🚀 Running the Project

Clone the repository:

```bash
git clone https://github.com/lehofranca/tech-challenge-fiap-genetic-route-optimize.git
cd tech-challenge-fiap-genetic-route-optimize
```

Create the virtual environment:

```bash
python -m venv .venv
```

Activate it (Windows):

```powershell
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the API:

```bash
uvicorn app.main:app --reload
```

Swagger:

```text
http://127.0.0.1:8000/docs
```

---

## 📡 Endpoints

| Method | Endpoint      | Description               |
| ------ | ------------- | ------------------------- |
| GET    | `/`           | API status                |
| GET    | `/deliveries` | List deliveries           |
| GET    | `/optimize`   | Execute Genetic Algorithm |

---

## 📊 Example Response

```json
{
  "best_route": [2, 3, 1],
  "fitness": 3.17,
  "population_size": 50,
  "generations": 100,
  "history_points": 101,
  "chart": "reports/fitness_evolution.png",
  "map": "reports/route_map.html",
  "status": "Optimization completed"
}
```

---

## 🧪 Automated Tests

Run:

```bash
pytest
```

Expected result:

```text
==============================
6 passed
==============================
```

---

## 📸 Project Images

### Swagger

![Swagger](assets/swagger.png)

### Fitness Evolution

![Fitness](assets/fitness_evolution.png)

### Route Map

![Route Map](assets/route_map.png)

---

## 🔮 Future Improvements

- Multiple vehicles
- Capacity constraints
- Time windows
- Google Maps integration
- Real-time traffic
- Multi-objective optimization

---

## 👨‍💻 Author

**Leonardo Mendes de França**

QA Lead • Test Automation • Python • Artificial Intelligence

FIAP – AI for Developers

---

## 📚 References

- Holland, J. H. _Adaptation in Natural and Artificial Systems_
- Goldberg, D. E. _Genetic Algorithms in Search, Optimization and Machine Learning_
- Russell, S.; Norvig, P. _Artificial Intelligence: A Modern Approach_

````

---

# 📊 Resultados Gerados

Ao executar o endpoint `/optimize`, o sistema produz automaticamente:

- melhor rota encontrada;
- valor do fitness da solução;
- histórico da evolução do algoritmo;
- gráfico da evolução do fitness;
- mapa interativo da rota otimizada.

Todos esses arquivos são armazenados na pasta:

```text
reports/
````

Estrutura:

```text
reports/
├── fitness_evolution.png
└── route_map.html
```

---

# 📸 Demonstração

## Swagger

Após iniciar a aplicação, acesse:

```text
http://127.0.0.1:8000/docs
```

Imagem:

```markdown
![Swagger](assets/swagger.png)
```

---

## Evolução do Fitness

Imagem gerada automaticamente durante a execução do algoritmo.

```markdown
![Fitness](assets/fitness_evolution.png)
```

---

## Melhor Rota

Mapa interativo gerado automaticamente.

```markdown
![Mapa](assets/route_map.png)
```

---

# 🧪 Testes Automatizados

O projeto possui testes para validar:

- funcionamento da API;
- endpoint `/`;
- endpoint `/deliveries`;
- endpoint `/optimize`;
- algoritmo genético;
- geração do mapa.

Executar:

```bash
pytest
```

Resultado esperado:

```text
============================= test session starts =============================

collected 6 items

app/test_fitness.py .
app/test_map.py .
tests/test_api.py ...
tests/test_genetic.py .

============================== 6 passed ==============================
```

Todos os testes foram executados com sucesso, garantindo a estabilidade dos principais componentes da aplicação.

---

# 📈 Métricas do Projeto

| Item                 | Valor                  |
| -------------------- | ---------------------- |
| Linguagem            | Python 3.11            |
| Framework            | FastAPI                |
| Arquitetura          | REST API               |
| Algoritmo            | Genetic Algorithm      |
| Seleção              | Tournament Selection   |
| Crossover            | Ordered Crossover (OX) |
| Mutação              | Swap Mutation          |
| Estratégia           | Elitismo               |
| Testes Automatizados | Pytest                 |
| Cobertura dos testes | Endpoints e Algoritmo  |
| Status               | ✅ Projeto Funcional   |

---

# 🔍 Fluxo de Execução

O fluxo completo do sistema ocorre conforme ilustrado abaixo:

```text
Cliente
    │
    ▼
FastAPI
    │
    ▼
GET /optimize
    │
    ▼
Criação da População
    │
    ▼
Avaliação do Fitness
    │
    ▼
Seleção
    │
    ▼
Crossover
    │
    ▼
Mutação
    │
    ▼
Elitismo
    │
    ▼
Nova Geração
    │
    ▼
Melhor Solução
    │
    ├────────► Geração do gráfico
    │
    └────────► Geração do mapa
```

---

# 🧪 Qualidade do Software

Durante o desenvolvimento foram aplicadas boas práticas de engenharia de software, incluindo:

- Arquitetura modular;
- Separação de responsabilidades (Services, Models, Genetic, Data);
- Código orientado a objetos;
- Organização por camadas;
- Testes automatizados;
- API documentada com Swagger;
- Geração automática de artefatos (gráfico e mapa);
- Utilização de tipagem e estrutura preparada para evolução do projeto.

---

# 📊 Resultados Obtidos

Ao final da execução do algoritmo é possível obter:

- melhor sequência de entregas;
- valor do fitness da solução encontrada;
- histórico da evolução do algoritmo;
- gráfico da evolução do fitness;
- mapa da melhor rota.

Esses resultados demonstram como técnicas de Computação Evolutiva podem produzir soluções eficientes para problemas clássicos de otimização sem a necessidade de avaliar todas as combinações possíveis.

---

# 🔮 Possíveis Evoluções

Este projeto foi desenvolvido de forma modular para permitir futuras melhorias, como:

- suporte a múltiplos veículos;
- restrições de capacidade por veículo;
- janelas de tempo para entrega;
- cálculo de custo logístico;
- consumo de combustível;
- otimização multiobjetivo;
- utilização de dados reais de trânsito;
- integração com Google Maps API;
- integração com OpenStreetMap Routing;
- ajuste automático dos parâmetros do Algoritmo Genético;
- comparação entre diferentes metaheurísticas (PSO, Simulated Annealing, Ant Colony Optimization).

---

# 🎓 Conclusão

O desenvolvimento deste projeto possibilitou aplicar, na prática, conceitos estudados na disciplina de Inteligência Artificial para Devs, demonstrando como algoritmos inspirados na evolução natural podem ser utilizados para resolver problemas reais de otimização.

A utilização de um Algoritmo Genético permitiu encontrar rotas eficientes para entregas hospitalares por meio de operadores de seleção, recombinação, mutação e elitismo, evidenciando a aplicação de técnicas de Computação Evolutiva em um cenário logístico.

Além da implementação do algoritmo, o projeto foi estruturado como uma API REST utilizando FastAPI, contando com documentação automática via Swagger, geração de gráficos para análise da evolução do fitness, criação de mapas interativos da rota otimizada e testes automatizados para validação dos principais componentes.

Como próximos passos, a arquitetura desenvolvida permite a expansão para cenários mais complexos, incorporando múltiplos veículos, restrições operacionais e integração com serviços de mapas e dados em tempo real.

---

# 👨‍💻 Autor

**Leonardo Mendes de França**

QA Lead | Especialista em Testes | Automação | Python | Inteligência Artificial

Pós-Graduação em **IA para Devs**

---

# 📚 Referências

GOLDBERG, David E. _Genetic Algorithms in Search, Optimization and Machine Learning_. Addison-Wesley, 1989.

HOLLAND, John H. _Adaptation in Natural and Artificial Systems_. University of Michigan Press, 1975.

RUSSELL, Stuart; NORVIG, Peter. _Artificial Intelligence: A Modern Approach_. 4. ed. Pearson, 2021.

DEB, Kalyanmoy. _Optimization for Engineering Design_. Prentice Hall, 2012.

MICHALEWICZ, Zbigniew. _Genetic Algorithms + Data Structures = Evolution Programs_. Springer.

---

# ⭐ Agradecimentos

Projeto desenvolvido como requisito de avaliação do **Tech Challenge – Fase 2** da Pós-Graduação **IA para Devs**, aplicando conceitos de Inteligência Artificial, Computação Evolutiva e Engenharia de Software na construção de uma solução para otimização de rotas hospitalares.

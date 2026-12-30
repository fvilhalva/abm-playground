# abm-playground

Laboratório de **modelagem baseada em agentes (ABM)** em C++17: um motor de simulação reutilizável, cinco experimentos clássicos de ciências sociais e uma camada de análise em Python + SQL.

> **Status:** em desenvolvimento. Veja o [roadmap](STUDY_GUIDE.md) e a tabela de experimentos abaixo.

## Ideia

Cada experimento define regras simples para agentes individuais e observa o que **emerge** no coletivo: segregação, cooperação, desigualdade, colapso de recursos. O C++ roda a simulação (rápido e reprodutível com seed fixa) e grava métricas em arquivos. O Python lê esses arquivos para gerar gráficos e GIFs.

```
C++ (simulação)  →  CSV / SQLite  →  Python (análise e gráficos)
                 →  frames        →  make_gif.py (GIF)
```

C++ e Python não se chamam diretamente: a comunicação é por arquivos em `data/`.

## Experimentos

| # | Experimento | Pergunta | Status |
|---|---|---|---|
| 01 | [Parochial altruism](experiments/01_parochial_altruism/) | Cooperação interna e guerra entre tribos podem co-evoluir? | ⬜ planejado |
| 02 | [Sugarscape](experiments/02_sugarscape/) | A desigualdade (Gini) emerge de agentes idênticos sob escassez? | ⬜ planejado |
| 03 | [Dilema do prisioneiro](experiments/03_prisoners_dilemma/) | Como a cooperação sobrevive em rede com ruído e memória? | ⬜ planejado |
| 04 | [Schelling](experiments/04_schelling/) | Preferências leves geram segregação forte? Qual o efeito do custo de mudança? | ⬜ planejado |
| 05 | [Tragédia dos comuns](experiments/05_tragedy_of_commons/) | Regras de punição evitam o colapso de um recurso compartilhado? | ⬜ planejado |

<!-- Quando cada experimento ficar pronto, adicione aqui um GIF e um gráfico:
![Schelling](docs/schelling.gif)
-->

## Estrutura do repositório

```
abm-playground/
├── CMakeLists.txt             # Build único
├── core/                      # Motor reutilizável (headers-only)
│   ├── Simulation.hpp         # Loop principal (ticks/gerações)
│   ├── Grid2D.hpp             # Grade 2D com vizinhança e bordas
│   ├── Rng.hpp                # Gerador aleatório com seed fixa
│   └── Logger.hpp             # Exporta métricas para CSV/SQLite
├── experiments/               # Um módulo isolado por experimento
├── analysis/                  # Camada de dados em Python + SQL
│   ├── schema.sql             # Tabelas: runs, generations, metrics
│   ├── queries.sql            # Comparação de cenários e seeds
│   ├── plot_timeseries.py     # Plota curvas de qualquer run
│   └── make_gif.py            # Transforma frames do grid em GIF
└── data/                      # Logs e .db gerados (ignorado no git)
```

## Requisitos

- Compilador C++17 (GCC 9+ ou Clang 10+)
- CMake 3.16+
- Python 3.10+ com `pandas` e `matplotlib` (e `imageio` ou `Pillow` para os GIFs)
- *(Opcional, se o `Logger` gravar direto em SQLite)* `libsqlite3-dev`

```bash
# Debian/Ubuntu
sudo apt install build-essential cmake python3-venv libsqlite3-dev
```

## Compilar

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

## Rodar

```bash
./build/schelling --threshold 0.4 --seed 7 --out data/schelling_t04_s7.csv
```

## Analisar

```bash
python analysis/plot_timeseries.py data/schelling_t04_s7.csv --metric segregation
```

## Rodar várias seeds

```bash
for seed in $(seq 1 20); do
  ./build/schelling --threshold 0.4 --seed $seed --out data/schelling_t04_s$seed.csv
done
```

Rodar várias seeds por cenário é essencial: uma única execução não permite separar um efeito real de uma coincidência.

## Ambiente Python

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install pandas matplotlib imageio
```

## Reprodutibilidade

- Toda simulação recebe uma `--seed`; mesma seed e mesmos parâmetros geram exatamente o mesmo resultado.
- A ordem de ativação dos agentes é embaralhada com o RNG controlado, nunca com `rand()`.
- Os dados em `data/` não são versionados. Para reproduzir uma análise, rode de novo com a mesma seed.

## Referências

- Schelling, T. (1971). *Dynamic Models of Segregation.* Journal of Mathematical Sociology.
- Axelrod, R. (1984). *The Evolution of Cooperation.*
- Nowak, M. & May, R. (1992). *Evolutionary games and spatial chaos.* Nature.
- Epstein, J. & Axtell, R. (1996). *Growing Artificial Societies.*
- Choi, J.-K. & Bowles, S. (2007). *The Coevolution of Parochial Altruism and War.* Science.
- Hardin, G. (1968). *The Tragedy of the Commons.* Science.
- Ostrom, E. (1990). *Governing the Commons.*

## Licença

Veja [LICENSE](LICENSE).

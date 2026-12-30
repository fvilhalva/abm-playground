# Guia de estudo e roadmap — abm-playground

Estimativas assumem **~1h30 a 2h por dia, 5 dias por semana (~8-10h/semana)**.
Se tiver menos tempo, multiplique os prazos; a ordem continua a mesma.
Total estimado: **~12 a 14 semanas** (3 meses).

---

## Rotina semanal sugerida

| Dia | Foco | Duração |
|---|---|---|
| Seg | Estudo teórico (ler/assistir) | 1h30 |
| Ter | Implementar (C++) | 2h |
| Qua | Implementar (C++) | 2h |
| Qui | Análise: SQL + Python + gráficos | 1h30 |
| Sex | Revisar, escrever no README, commit | 1h |
| Fim de semana | Opcional: folga ou extensão do experimento | — |

**Regras de ouro**
- Commit ao fim de cada sessão, mesmo incompleto.
- Todo experimento termina com: código rodando, CSV gerado, 1 gráfico, 1 GIF, e um parágrafo no README.
- Se travar mais de 45 min num bug, anote a dúvida e passe para outra tarefa.
- Nunca avance de fase sem rodar o critério de "pronto" da fase atual.

---

## Fase 0 — Fundamentos (Semana 1, ~8h)

**Estudar**
- C++: classes, templates, `std::vector`, `unique_ptr`, headers-only (~3h)
- `<random>`: `mt19937_64`, distribuições; por que não usar `rand()` (~1h)
- Conceito de ABM: agente, ambiente, emergência; atualização síncrona vs assíncrona (~1h)
- CMake básico: `add_executable`, `add_library(INTERFACE)`, `add_subdirectory` (~1h)
- Vizinhança de Moore / von Neumann, bordas toroidais (~30min)

**Fazer**
1. Configurar o `CMakeLists.txt` raiz (C++17, `-Wall -O2`, target `core` INTERFACE).
2. Compilar um `main.cpp` "hello world" que inclua um header do `core/`.

**Pronto quando:** `cmake -B build && cmake --build build` funciona sem warnings.

---

## Fase 1 — Motor (`core/`) (Semanas 2-3, ~14h)

**Estudar**
- Indexação linear de grade (`y*w + x`) e acesso a vizinhos (~1h)
- CSV em C++ com `std::ofstream` (SQLite fica para depois) (~1h)
- Como derivar seeds por run (~30min)

**Fazer (nesta ordem)**
1. `Rng.hpp` — wrapper de `mt19937_64` com seed, `uniform_int`, `uniform_real`, `bernoulli`, `shuffle`. (~2h)
2. `Grid2D.hpp` — template `Grid2D<T>`, `at(x,y)`, vizinhança Moore/von Neumann, bordas toroidais ou fixas. (~4h)
3. `Logger.hpp` — escreve CSV (`run_id, seed, tick, metric, value`). (~2h)
4. `Simulation.hpp` — loop de ticks, callback `step()`, chamada ao logger por tick. (~3h)
5. Testes simples (asserts): mesma seed gera mesma sequência; vizinhos nas bordas corretos. (~2h)

**Pronto quando:** uma simulação dummy roda 1000 ticks, gera CSV, e duas execuções com a mesma seed geram arquivos idênticos.

---

## Fase 2 — Pipeline de dados (Semana 4, ~8h)

**Estudar**
- SQLite: `CREATE TABLE`, `INSERT`, `.import` de CSV (~1h)
- `pandas` + `matplotlib` básico (~2h)
- `imageio`/`Pillow` para GIF (~1h)

**Fazer**
1. `analysis/schema.sql` — tabelas `runs`, `generations`, `metrics`. (~1h)
2. `plot_timeseries.py` — recebe CSV/DB, run_id e métrica, plota curva. (~2h)
3. `make_gif.py` — junta frames PNG em GIF. (~1h)

**Pronto quando:** o CSV da simulação dummy vira gráfico via script, sem editar código.

---

## Fase 3 — Experimentos

### 04 Schelling (Semanas 5-6, ~14h) — *o primeiro: valida todo o motor*
- **Estudar (3h):** artigo de Schelling (1971) ou um resumo bom; índice de segregação.
- **Implementar:** grade com 2 tipos + vazios; agente satisfeito se fração de vizinhos iguais ≥ limiar; insatisfeitos mudam para célula vazia aleatória.
- **Extensão:** custo de mudança (agente só muda se tiver "orçamento"; mudar gasta orçamento).
- **Métricas:** % satisfeitos, fração média de vizinhos iguais, nº de movimentos.
- **Análise:** varrer o limiar (0.1 a 0.8) com 20 seeds; achar o *tipping point*.
- **Pronto quando:** gráfico segregação × limiar + GIF mostrando a formação de clusters.

### 03 Dilema do prisioneiro em rede (Semanas 7-8, ~16h)
- **Estudar (4h):** Axelrod, matriz de payoff, TFT/Pavlov/ALLD, Nowak & May (1992).
- **Implementar:** agentes na grade jogam com vizinhos; depois de cada rodada imitam o vizinho de maior payoff.
- **Extensão:** ruído (erro de execução), memória de 1-2 jogadas anteriores.
- **Métricas:** fração de cooperadores, payoff médio.
- **Análise:** varrer o payoff de tentação `b` e o ruído.
- **Pronto quando:** reproduz padrões espaciais de Nowak & May e mostra como o ruído os destrói.

### 05 Tragédia dos comuns (Semanas 9-10, ~16h)
- **Estudar (3h):** Hardin (1968), resumo de Ostrom, crescimento logístico.
- **Implementar:** recurso compartilhado que se regenera; agentes escolhem extrair pouco (coop) ou muito (free-rider).
- **Extensão:** punição (pagar um custo para sancionar quem extrai demais).
- **Métricas:** estoque do recurso, riqueza média, nº de colapsos.
- **Análise:** cenários com e sem punição, vários custos.
- **Pronto quando:** mostra colapso sem punição e sustentabilidade com punição.

### 02 Sugarscape (Semanas 11-12, ~18h)
- **Estudar (4h):** capítulo 2 de Epstein & Axtell; coeficiente de Gini e curva de Lorenz.
- **Implementar:** mapa de açúcar com 2 picos; agentes com visão, metabolismo e riqueza; movimento para a melhor célula visível; morte por fome.
- **Extensão:** reprodução, herança, combate.
- **Métricas:** população, Gini, riqueza média.
- **Análise:** evolução do Gini; comparar com/sem herança.
- **Pronto quando:** a distribuição de riqueza fica assimétrica (Gini crescente) sem regra explícita para isso.

### 01 Parochial altruism (Semanas 13-14, ~20h)
- **Estudar (5h):** Choi & Bowles (2007); seleção multinível; mutação.
- **Implementar:** tribos com agentes de 2 traços (altruísmo interno, hostilidade externa); guerra entre grupos; reprodução proporcional ao fitness; mutação.
- **Métricas:** frequência dos traços, nº de guerras, tamanho dos grupos.
- **Análise:** custo de guerra × frequência de altruístas.
- **Pronto quando:** altruísmo e hostilidade co-evoluem (um sem o outro desaparece).

---

## Fase 4 — Fechamento (Semana 15, ~6h)

- README: visão geral, 1 GIF + 1 gráfico por experimento, como compilar e rodar.
- `queries.sql`: pelo menos 1 consulta comparando cenários por experimento.
- Revisar o `.gitignore` e remover código morto.

---

## Resumo de tempo

| Fase | Semanas | Horas |
|---|---|---|
| 0 Fundamentos | 1 | ~8 |
| 1 Motor | 2-3 | ~14 |
| 2 Pipeline | 4 | ~8 |
| 3a Schelling | 5-6 | ~14 |
| 3b Dilema | 7-8 | ~16 |
| 3c Tragédia | 9-10 | ~16 |
| 3d Sugarscape | 11-12 | ~18 |
| 3e Parochial | 13-14 | ~20 |
| 4 Fechamento | 15 | ~6 |
| **Total** | **~15** | **~120h** |

Se atrasar numa fase, **corte a "extensão"** do experimento, não o estudo nem a análise. Um experimento simples e bem analisado vale mais que um complexo e incompleto.

---

## Checklist de qualidade (por experimento)

- [ ] Roda com seed fixa e reproduz o mesmo resultado
- [ ] Parâmetros vêm de argumentos/config, não ficam hard-coded
- [ ] Gera CSV via `Logger`
- [ ] Pelo menos 10 seeds por cenário na análise
- [ ] Gráfico + GIF no README
- [ ] Você consegue explicar o resultado com suas palavras

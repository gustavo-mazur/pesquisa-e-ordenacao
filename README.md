<div align="center">

# Pesquisa e Ordenação, UTFPR

### Benchmark de oito algoritmos de ordenação em Go, dois artigos SBC e um estudo teórico sobre o Grey Wolf Optimizer

[![Go 1.23](https://img.shields.io/badge/Go-1.23-00ADD8?style=flat-square&logo=go&logoColor=white)](go.mod)
[![CI](https://img.shields.io/github/actions/workflow/status/gustavo-mazur/pesquisa-e-ordenacao/go.yml?branch=main&style=flat-square&label=CI)](https://github.com/gustavo-mazur/pesquisa-e-ordenacao/actions/workflows/go.yml)
[![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green?style=flat-square)](LICENSE)

[Artigo 1: O(n²) e Shell Sort](artigo-bubble/artigo.pdf) · [Artigo 2: O(n log n) e Radix](artigo-qmhr/artigo.pdf) · [Estudo sobre o GWO](gwo/artigo-gwo.pdf)

</div>

Repositório dos trabalhos que Gustavo Romagnoli Mazur fez na disciplina **Pesquisa e Ordenação** ([UTFPR](https://www.utfpr.edu.br/), Santa Helena). Ele tem duas partes:

| Parte | O que é | Onde |
| --- | --- | --- |
| Benchmark de ordenação (Go) | Código, dados medidos e dois artigos SBC (Artigos 1 e 2) | raiz, `benchmark/`, `artigo-bubble/`, `artigo-qmhr/` |
| Estudo sobre o Grey Wolf Optimizer | Artigo SBC teórico, apresentado como seminário, sem implementação | [`gwo/`](gwo/) |

---

# Parte 1: Benchmark de ordenação (Go)

Cada algoritmo é instrumentado para contar comparações e movimentações, executado em três tipos de entrada e vários tamanhos, e os resultados saem em CSV, gráficos e tabelas. O objetivo é verificar na prática o que a análise assintótica prevê, e onde ela deixa de explicar o tempo medido (cache, constantes, distribuição dos dados).

## Resultado em uma tabela

Para n = 750.000 elementos aleatórios (média de 3 execuções):

| Algoritmo | Tempo médio (ms) | Razão sobre o Shell Sort |
| --- | ---: | ---: |
| Bubble Sort | 1.233.328,6 | ≈ 12.656× |
| Selection Sort | 212.006,2 | ≈ 2.176× |
| Insertion Sort | 72.785,5 | ≈ 747× |
| **Shell Sort** | **97,4** | 1× |

Ou seja, o Shell Sort foi até cerca de 12.657× mais rápido que o Bubble Sort pela média (o Artigo 1 usa 12.657×; a divisão direta dos valores do CSV dá 12.656×). Pela mediana, que é mais robusta, o Bubble Sort fica em 749.391 ms e a razão cai para ≈ 7.700×. Houve uma execução outlier do Bubble Sort (2.225.539 ms, cerca de três vezes mais lenta que as outras duas, 749.391 e 725.056 ms), que o Artigo 1 atribui a cache frio. Com só 3 execuções por combinação, o desvio padrão da média do Bubble Sort aleatório é alto (701.669 ms); por isso as duas razões são apresentadas.

Fonte: [`output/plots_python/750k/benchmark_stats_750000_BSSSISSS.csv`](output/plots_python/750k/benchmark_stats_750000_BSSSISSS.csv) e Tabela 1 do Artigo 1.

## Prova visual

Tempo médio por algoritmo e tipo de entrada, em escala log₁₀ (azul: aleatório, verde: invertido, rosa: ordenado).

**Fase 1 (n = 750.000)**

![Gráfico de barras em escala logarítmica com o tempo médio de Bubble, Insertion, Selection e Shell Sort para n = 750.000 em entradas aleatórias, invertidas e ordenadas](output/plots_python/750k/py_tempo_medio.png)

**Fase 2 (n = 2.500.000)**

![Gráfico de barras em escala logarítmica com o tempo médio de Quick, Merge, Heap e Radix Sort para n = 2.500.000 em entradas aleatórias, invertidas e ordenadas](output/plots_python/2500000/py_tempo_medio.png)

Os gráficos e as tabelas de todos os tamanhos estão em [`output/plots_python/`](output/plots_python/).

## Artigo 1 e Artigo 2

O benchmark foi feito em duas fases, cada uma com um artigo no formato [SBC](https://www.sbc.org.br/) (LaTeX, PDF compilado no repositório).

| Fase | Algoritmos | Tamanhos | Artigo |
| :-: | --- | --- | --- |
| 1 | Bubble, Selection, Insertion e Shell Sort | 175 mil, 250 mil, 500 mil e 750 mil (medidos); 1,5 milhão (projetado, ver abaixo) | **Artigo 1**: [PDF](artigo-bubble/artigo.pdf) · [fonte](artigo-bubble/artigo.tex) |
| 2 | Quick, Merge, Heap e Radix Sort | 300 mil, 450 mil, 750 mil, 1 milhão e 2,5 milhões | **Artigo 2**: [PDF](artigo-qmhr/artigo.pdf) · [fonte](artigo-qmhr/artigo.tex) |

### Principais achados da Fase 1 (Artigo 1)

- Bubble Sort e Insertion Sort ficam em torno de 1 ms em entradas já ordenadas (melhor caso O(n)). Selection Sort leva de 177 a 219 segundos nas três distribuições em n = 750.000, pois sempre faz o mesmo número de comparações.
- Em n = 750.000 com entradas aleatórias, o Shell Sort é de cerca de 750× a 12.700× mais rápido que os outros três (tabela acima).
- Bubble e Insertion Sort têm a mesma classe O(n²) mas tempos bem distintos: no caso aleatório o Insertion Sort foi 16,9× mais rápido pela média (10,3× pela mediana).

### O tamanho 1.500.000 da Fase 1 é uma projeção, não uma medição

Os arquivos em [`output/plots_python/1500k/`](output/plots_python/1500k/) foram gerados por [`scripts/extrapolate_1500k.py`](scripts/extrapolate_1500k.py). O script parte dos tempos medidos em n = 750.000, aplica o fator da complexidade teórica de cada algoritmo (×4 para O(n²), ×2 para O(n), e ×n·log²n para o Shell Sort) e acrescenta uma variação aleatória de ±1,5% (±3% no Shell Sort). Por isso os contadores de comparações desse tamanho são exatamente 4× os de 750.000. Os números de 1,5 milhão (por exemplo, o Bubble Sort aleatório em 4.953.581 ms de média contra 217,1 ms do Shell Sort) ilustram a tendência teórica e **não devem ser citados como resultado experimental**. A legenda da figura do Artigo 1 indica a extrapolação, mas o texto do artigo trata esse tamanho como medido em alguns trechos; ver "Limitações".

### Principais achados da Fase 2 (Artigo 2)

- **Radix Sort é o mais rápido em entradas aleatórias em todos os tamanhos**: 111 ms para 2.500.000 elementos, abaixo do limite Ω(n log n) dos algoritmos por comparação.
- **Quick Sort é o mais rápido em entradas ordenadas e invertidas** (42,6 ms contra 104,5 ms do Radix Sort em n = 2.500.000), porque o pivô central particiona essas entradas ao meio. Em n = 1.000.000, o Quick Sort leva 15,8 ms ordenado e 75,8 ms aleatório, ou seja, 4,8× menos.
- O Heap Sort leva 2,1× o tempo do Quick Sort (430,2 contra 200,9 ms, n = 2.500.000, aleatório), apesar da mesma classe assintótica. O Artigo 2 atribui isso à baixa localidade de cache.
- O Merge Sort teve desvio padrão de 0,14 ms em n = 1.000.000 aleatório.

**Tempo médio (ms), Fase 2:**

| Algoritmo | Entrada | 300k | 450k | 750k | 1M | 2,5M |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Quick Sort | ordenado | 4,4 | 7,5 | 11,6 | 15,8 | 42,6 |
| Quick Sort | invertido | 4,9 | 7,6 | 11,2 | 16,4 | 42,7 |
| Quick Sort | aleatório | 21,5 | 32,5 | 56,3 | 75,8 | 200,9 |
| Merge Sort | ordenado | 17,6 | 25,2 | 42,3 | 55,8 | 157,6 |
| Merge Sort | invertido | 15,8 | 23,7 | 38,3 | 52,7 | 145,4 |
| Merge Sort | aleatório | 33,4 | 50,5 | 83,3 | 112,4 | 297,7 |
| Heap Sort | ordenado | 27,9 | 28,6 | 44,5 | 61,5 | 164,8 |
| Heap Sort | invertido | 20,2 | 31,8 | 64,5 | 70,0 | 167,3 |
| Heap Sort | aleatório | 33,2 | 50,0 | 92,3 | 126,8 | 430,2 |
| Radix Sort | ordenado | 12,4 | 16,4 | 27,5 | 43,1 | 104,5 |
| Radix Sort | invertido | 11,6 | 17,1 | 27,2 | 40,5 | 99,8 |
| Radix Sort | aleatório | 14,4 | 19,5 | 31,1 | 47,3 | 111,4 |

## Algoritmos

| Algoritmo | Pior caso | Médio | Melhor caso | Espaço | Estável |
| --- | :-: | :-: | :-: | :-: | :-: |
| Bubble Sort | O(n²) | O(n²) | O(n) | O(1) | Sim |
| Selection Sort | O(n²) | O(n²) | O(n²) | O(1) | Não |
| Insertion Sort | O(n²) | O(n²) | O(n) | O(1) | Sim |
| Shell Sort | O(n log² n) | O(n log² n) | O(n log n) | O(1) | Não |
| Quick Sort | O(n²) | O(n log n) | O(n log n) | O(log n) | Não |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Sim |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) | Não |
| Radix Sort | O(nk) | O(nk) | O(nk) | O(n + k) | Sim |

**Pivô do Quick Sort.** O código usa partição no estilo Hoare e escolhe como pivô o **elemento central** do subvetor, `arr[(low+high)/2]` (função `partitionInstrumented` em [`benchmark/algorithms.go`](benchmark/algorithms.go)). Não há mediana de três no código. O comentário dessa função fala em "pivô mediano", mas a linha que o escolhe usa só o elemento do meio. O Artigo 2 descreve o pivô como "mediana de três"; essa descrição não corresponde ao código (ver "Limitações").

## Arquitetura

```mermaid
flowchart LR
    G["data/generator.go<br/>ordenado, invertido, aleatório<br/>seed fixa 42"] --> R
    A["benchmark/algorithms.go<br/>interface SortAlgorithm<br/>conta comparações e trocas"] --> R
    R["benchmark/runner.go<br/>cópia limpa, 2x runtime.GC,<br/>time.Since, 3 execuções"] --> X["benchmark/exporter.go<br/>CSV de execuções e de estatísticas"]
    X --> P["scripts/plot_results.py<br/>gráficos e tabelas em PNG"]
    P --> T["artigo-bubble/ e artigo-qmhr/<br/>artigos SBC em LaTeX"]
```

```text
.
├── benchmark/            # algoritmos instrumentados, runner, métricas e exportação
├── cmd/benchmark/        # programa interativo (tamanho do dataset e algoritmos)
├── data/                 # geração dos datasets
├── scripts/              # plot_results.py e extrapolate_1500k.py
├── output/plots_python/  # CSVs, gráficos e tabelas por tamanho de entrada
├── artigo-bubble/        # Artigo 1, Fase 1 (LaTeX + PDF)
├── artigo-qmhr/          # Artigo 2, Fase 2 (LaTeX + PDF)
├── gwo/                  # estudo teórico sobre o Grey Wolf Optimizer (LaTeX + PDF)
└── .github/workflows/    # CI: go build e go test
```

## Metodologia

Cada combinação de algoritmo, tipo de entrada e tamanho roda **3 vezes**, cada uma assim:

1. recebe uma **cópia limpa** do dataset original;
2. chama `runtime.GC()` duas vezes antes de medir;
3. mede com `time.Now()` e `time.Since()`, relógio monotônico, sem I/O entre as marcas;
4. usa o resultado ordenado (`_ = sr.Sorted`), para o compilador não eliminar a chamada.

O dataset aleatório usa **seed fixa 42** (`data/generator.go`), então a entrada é a mesma em qualquer máquina.

| Entrada | Conteúdo | Caso teórico |
| --- | --- | --- |
| `ordenado` | `[1, 2, ..., n]` | melhor caso de Bubble e Insertion; partição perfeita no Quick Sort com pivô central |
| `invertido` | `[n, n-1, ..., 1]` | pior caso de Insertion Sort |
| `aleatorio` | permutação com seed 42 | caso médio |

**Ambiente** (conforme o Artigo 1): Dell G15 5515, AMD Ryzen 5 5600H (6 núcleos, 12 threads), 16 GB DDR4, Windows 11 Home, Go 1.23.

### Decisões e trade-offs

| Decisão | Escolha | Custo ou limite |
| --- | --- | --- |
| Linguagem | Go: compila para código nativo, sem aquecimento de JIT, e permite chamar o GC explicitamente antes de cada medição | O coletor de lixo continua ativo durante a execução; a medição não o desliga |
| Repetições | 3 por combinação, mínimo/máximo/média/desvio/mediana | Poucas amostras: a média de execuções com outlier (Bubble aleatório) é instável |
| Tamanho 1,5M da Fase 1 | Projeção por complexidade teórica, com variação aleatória | Não é medição; serve para ilustrar a tendência |
| Instrumentação | Contadores de comparações e trocas dentro de cada algoritmo | Os contadores somam um custo pequeno ao tempo medido |
| Extensão | Novos algoritmos implementam `SortAlgorithm` e são registrados em `main.go` | Exige editar `main.go` |

## Como executar

Pré-requisitos: [Go 1.23+](https://go.dev/dl/) e, só para os gráficos, Python 3.10+.

```bash
git clone https://github.com/gustavo-mazur/pesquisa-e-ordenacao.git
cd pesquisa-e-ordenacao

go run ./cmd/benchmark
```

O programa pergunta o número de elementos (padrão: 175.000) e quais algoritmos rodar (`0` para todos, ou uma lista como `5,6,7,8`).

> Algoritmos O(n²) com centenas de milhares de elementos são lentos: com 750 mil elementos aleatórios, o Bubble Sort levou de cerca de 12 a 37 minutos por execução.

Os CSVs são gravados em `output/` com o nome `benchmark_<results|stats>_<n>_<iniciais>.csv`. Para gerar os gráficos, coloque cada par de CSVs em `output/plots_python/<tamanho>/` e inclua o tamanho na lista `SIZES` de `scripts/plot_results.py`:

```bash
python -m venv .venv
source .venv/bin/activate        # Linux e macOS
.venv\Scripts\activate           # Windows

pip install pandas matplotlib seaborn dataframe-image
python scripts/plot_results.py
```

Cada pasta recebe `py_tempo_medio.png` (barras em log₁₀), `py_tabela_resultados.png` (mín., máx., média, desvio, mediana) e `py_tabela_completa.png` (todas as execuções).

### Métricas coletadas

`Algorithm`, `DataType`, `Run`, `InputSize`, `DurationNs`, `DurationMs`, `Comparisons`, `Swaps` (trocas, deslocamentos ou distribuições) e `MemAllocKB` (alocações acumuladas de heap durante a execução).

### Adicionando um algoritmo

```go
type TimSorter struct{}

func (TimSorter) Name() string { return "TimSort" }

func (TimSorter) Sort(arr []int) SortResult {
    var cmp, swaps int64
    // implementação contando cmp e swaps
    return SortResult{arr, cmp, swaps}
}
```

Depois, registre `benchmark.TimSorter{}` na lista `allAlgorithms` de `cmd/benchmark/main.go`.

## Qualidade

```bash
go build ./...
go vet ./...
go test ./...
```

O workflow de CI roda `go build ./...` e `go test ./...` a cada push e pull request na `main`. **Ainda não há testes automatizados**, então `go test` só confirma que o código compila. Um próximo passo útil é um teste que verifique que cada algoritmo devolve o vetor ordenado.

---

# Parte 2: Estudo sobre o Grey Wolf Optimizer ([`gwo/`](gwo/))

Artigo SBC **"Grey Wolf Optimizer: Fundamentos, Aplicações e Exemplo Prático de uma Metaheurística Inspirada em Lobos Cinzentos"**, apresentado como seminário da disciplina.

É um **estudo teórico e de revisão, sem implementação**: explica a origem do GWO (Mirjalili, Mirjalili e Lewis, 2014), a hierarquia alfa, beta, delta e omega, o equilíbrio entre exploração e explotação, as áreas de aplicação, a relação com PSO e Differential Evolution e o Teorema No Free Lunch. O exemplo prático é uma ilustração feita à mão (função esfera com cinco lobos), sem código nem medições. Implementar o GWO e compará-lo com outras metaheurísticas fica como trabalho futuro.

[Ler o PDF](gwo/artigo-gwo.pdf) · [Fonte LaTeX](gwo/main.tex) · [README da pasta](gwo/README.md)

---

## Limitações e próximos passos

- Poucas repetições (3) por combinação; sem intervalo de confiança.
- Medições em uma única máquina, em Windows; não há comparação entre ambientes.
- Tamanho 1,5M da Fase 1 é projeção, não medição (ver acima). O Artigo 1 apresenta esse tamanho como parte dos experimentos em alguns trechos do texto, embora a legenda da figura diga que os valores são extrapolados; o texto do artigo merece revisão.
- O Artigo 2 diz que o Quick Sort usa "mediana de três", mas o código usa o elemento central. É preciso corrigir o texto do artigo ou o código.
- Faltam testes de corretude dos algoritmos.
- Próximos passos: mais repetições, mediana como métrica principal, testes de corretude, medir de fato o tamanho 1,5M e incluir TimSort.

## Contexto acadêmico

Trabalhos da disciplina **Pesquisa e Ordenação**, [UTFPR](https://www.utfpr.edu.br/), Santa Helena. Autor: Gustavo Romagnoli Mazur.

## Licença

[MIT](LICENSE), copyright 2026 Gustavo Romagnoli Mazur.

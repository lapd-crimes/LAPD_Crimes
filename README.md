# LAPD Crimes

Estudo exploratório da base de criminalidade do Departamento de Polícia de Los Angeles (LAPD).

**Projeto Integrador III** — Ciência de Dados e Machine Learning, CEUB.

**Integrantes:** Davi Silva Amâncio · Henrique Valle Chaves · Italo Nascimento de Sousa · Matheus Lopes Amado

**Orientador:** Tiago Leite Pereira

O objetivo do projeto é realizar um estudo da base de dados, apresentando ao final do semestre uma página web com o relatório do que foi desenvolvido. As questões relacionadas ao pipeline de dados são tratadas de forma a garantir um processamento profissional.

## Perguntas de pesquisa

1. **PP1** — Existem tipos de crime que ocorrem associados entre si?
2. **PP2** — Existem associações entre tipo de crime, área geográfica e características demográficas das vítimas?

## Base de dados

| Item | Valor |
|---|---|
| Fonte | [Los Angeles Open Data](https://data.lacity.org/Public-Safety/Crime-Data-from-2020-to-Present/2nrs-mtv8) |
| Identificador | `2nrs-mtv8` |
| Registros | 1.004.894 |
| Colunas | 28 |
| Período | 01/01/2020 a 30/12/2024 |

Os dados **não são versionados** neste repositório. Instruções de download em [`data/README.md`](data/README.md).

## Estrutura

```
LAPD_Crimes/
├── data/
│   ├── raw/              # CSV original (não versionado)
│   ├── processed/        # bases tratadas (não versionado)
│   └── README.md         # instruções de download
├── docs/
│   ├── relatorios/       # entregas do projeto
│   └── figuras/          # figuras geradas pelos notebooks
├── notebooks/
│   ├── 01_limpeza.ipynb
│   ├── 02_clusterizacao.ipynb
│   ├── 03_visualizacoes.ipynb
│   ├── complementares/   # execuções independentes
│   └── LEIA-ME.md
├── src/
├── requirements.txt
└── README.md
```

## Entregas

| Data | Documento | Etapa |
|---|---|---|
| 30/11/2026 | [Artigo Científico — Entrega Final](docs/relatorios/2026-11-30_artigo-cientifico.pdf) | Validação formal da estrutura de agrupamento, replicações independentes e análise de *modus operandi* |
| 26/10/2026 | [Relatório Técnico — Segunda Entrega](docs/relatorios/2026-10-26_relatorio-segunda-entrega.pdf) | Reestruturação do *pipeline* e validação formal do agrupamento |
| 02/09/2026 | [Relatório Técnico Parcial](docs/relatorios/2026-09-02_relatorio-parcial.pdf) | Exploração, qualidade e primeiros experimentos de agrupamento |

## Notebooks

### Cadeia principal

Três notebooks encadeados, com contratos explícitos entre etapas. Devem ser executados na ordem, a partir da **raiz do repositório** — ver [`notebooks/LEIA-ME.md`](notebooks/LEIA-ME.md).

```
01_limpeza.ipynb        → data/processed/lapd_clean.csv
02_clusterizacao.ipynb  → data/processed/amostra_clusters.csv
03_visualizacoes.ipynb  → docs/figuras/*.png
```

O terceiro notebook cobre a análise completa dos grupos: visão geral, distribuição de crime, local e arma, perfil da vítima, desfecho da investigação, *modus operandi*, métricas de escolha de *k*, caracterização sistemática de cada *cluster* e mapas dos grupos mais bem caracterizados. As 43 figuras que ele produz estão versionadas em [`docs/figuras/`](docs/figuras).

### Notebooks complementares

Execuções autônomas do *pipeline*, em ambientes e configurações distintas. São elas que sustentam a Seção 4.4 do artigo — a documentação da não reprodutibilidade.

| Notebook | O que é | Resultado |
|---|---|---|
| [`agrupamento_de_ocorrencias.ipynb`](notebooks/complementares/agrupamento_de_ocorrencias.ipynb) | **Replicação 1.** Repete o agrupamento sobre a mesma amostra de 50.000 registros e a mesma configuração da execução de referência, em outro ambiente, sem alterar código, semente ou parâmetros. | Selecionou *k* = 7 contra os *k* = 6 da referência; silhueta 0,061. |
| [`LAPD_crimes_notebook_unico.ipynb`](notebooks/complementares/LAPD_crimes_notebook_unico.ipynb) | **Replicação 2.** *Pipeline* completo em arquivo único, com reimplementação própria do K-Modes em JAX, projeção por correspondência múltipla, silhueta registro a registro e intervalos de Wilson. 100.000 registros. | Selecionou *k* = 4; silhueta 0,114. Concordância de apenas 0,315 com a implementação de biblioteca sobre os mesmos dados e parâmetros. |
| [`03_visualizacoes_executado.ipynb`](notebooks/complementares/03_visualizacoes_executado.ipynb) | Versão anterior do terceiro notebook da cadeia, preservada **com as 18 figuras embutidas** na saída. Mantida como registro da execução que gerou os resultados do relatório de outubro. | — |

## Resultado

A hipótese de que as ocorrências formam agrupamentos naturais quando descritas apenas por atributos categóricos do fato foi **rejeitada**. A rejeição se apoia em sete evidências convergentes:

- **Quebra estrutural em março de 2024.** O volume mensal cai de ~19.000 para ~8.000 registros em decorrência da migração do LAPD para sistema alinhado ao NIBRS. Não representa redução de criminalidade. A base é truncada em 29/02/2024, restando 913.647 registros (90,9% do total).
- **O ganho sobre o modelo nulo é marginal.** Em *k* = 6, 87,5% da redução de custo obtida pelo K-Modes é reproduzida por dados com toda associação entre colunas destruída por embaralhamento. Com barra de erro, o ganho em *k* = 2 chega a ser negativo.
- **A silhueta fica abaixo de 0,14** em todas as execuções, e nenhum valor de *k* atinge o limiar de estabilidade de 0,6.
- **A partição não é reproduzível.** Variando apenas a semente aleatória, o ARI médio entre execuções é de 0,226, com custo praticamente equivalente. Quatro execuções do mesmo *pipeline* selecionaram quatro valores distintos de *k* (6, 7, 4 e 5), e duas implementações do mesmo algoritmo, sobre os mesmos dados e parâmetros, concordaram em apenas 0,315.
- **A geometria confirma o diagnóstico.** Na projeção por correspondência múltipla, os quatro primeiros eixos explicam 12,0% da inércia e os grupos se interpenetram sem fronteira.
- **Os grupos não se caracterizam.** Nenhum deles concentra mais de 37% dos próprios registros no tipo de crime que lhe dá nome, e o maior grupo, com 44,8% da amostra, é o menos distinto da base.
- **Nem a área nem o perfil demográfico da vítima diferenciam os grupos.** O V de Cramér entre partição e área do LAPD é 0,065; a associação demográfica aparente cai pela metade quando restrita a registros com vítima pessoa física.

Dois resultados positivos sobrevivem:

- **O agrupamento de *modus operandi* é o caminho mais promissor.** `Mocodes` tratado como texto (TF-IDF → SVD → K-Means) atinge silhueta de 0,40 e produz grupos coerentes.
- **O sinal mais forte da base está na taxa de prisão por tipo de crime**, que varia de 0,0% a 36,2% — amplitude que a partição comprime para 7,0% a 16,6%.

## Reprodução

```bash
git clone https://github.com/lapd-crimes/LAPD_Crimes.git
cd LAPD_Crimes
pip install -r requirements.txt
# baixar a base conforme data/README.md
jupyter notebook
```

Os notebooks usam caminhos relativos à raiz do repositório. Execute-os a partir de `LAPD_Crimes/`, não de dentro de `notebooks/`.

## Licença

MIT — ver [LICENSE](LICENSE).

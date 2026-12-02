# Notebooks complementares

Esta pasta reúne execuções do *pipeline* de agrupamento que **não fazem parte da cadeia numerada** em `notebooks/`. Cada uma roda por conta própria, da carga dos dados até as figuras.

As duas primeiras são replicações independentes e sustentam a Seção 4.4 do artigo, que documenta a não reprodutibilidade da partição. A terceira é um registro histórico.

| Notebook | O que é | Registros | *k* | Silhueta |
|---|---|---|---|---|
| `agrupamento_de_ocorrencias.ipynb` | Replicação 1 | 50.000 | 7 | 0,061 |
| `LAPD_crimes_notebook_unico.ipynb` | Replicação 2 | 100.000 | 4 | 0,114 |
| `03_visualizacoes_executado.ipynb` | Execução arquivada | 50.000 | 6 | 0,080 |

Para comparação, a execução de referência — a cadeia de três notebooks na pasta acima — usou 50.000 registros e selecionou *k* = 6, com silhueta de 0,080.

## O que cada um contém

**Replicação 1** repete o agrupamento sobre a mesma amostra e a mesma configuração da execução de referência, em outro ambiente, sem alteração de código, de semente ou de parâmetros. Selecionou *k* = 7 contra os *k* = 6 da referência — e é esse resultado, obtido sem variar nada de propósito, que motiva o argumento central da Seção 4.4. Acrescenta a descrição dos grupos por variáveis numéricas alheias ao modelo: hora exata, idade da vítima, atraso de notificação, coordenadas e número de tipificações.

**Replicação 2** é o *pipeline* completo em arquivo único, com reimplementação própria do K-Modes em JAX, projeção por correspondência múltipla, silhueta registro a registro e intervalos de confiança de Wilson. A comparação entre essa implementação e a de biblioteca, sobre os mesmos dados e os mesmos parâmetros, resultou em custos equivalentes — razão de 0,996 — e concordância de apenas 0,315 entre as partições.

> **Nota:** a Replicação 2 rodou em configuração reduzida — busca de *k* de 2 a 8 e menos reinicializações. Seus valores precisam ser reproduzidos em configuração plena antes de serem tratados como definitivos.

**Execução arquivada** é a versão anterior do terceiro notebook da cadeia, preservada aqui porque mantém as 18 figuras embutidas na saída. A versão atual, em `notebooks/03_visualizacoes.ipynb`, é mais completa — acrescenta caracterização sistemática por *cluster* e mapas dos grupos mais bem caracterizados — mas é distribuída sem saídas, com as figuras versionadas separadamente em `docs/figuras/`. Este arquivo serve como registro do que foi efetivamente executado para o relatório de outubro.

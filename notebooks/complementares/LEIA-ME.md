# Replicações independentes

Esta pasta reúne três execuções autônomas do *pipeline* de agrupamento, feitas em ambientes e configurações distintas. **Não fazem parte da cadeia numerada** de `notebooks/` — cada uma roda por conta própria, da carga dos dados até as figuras.

São elas que sustentam a Seção 4.4 do artigo, que documenta a não reprodutibilidade da partição, e delas vem boa parte das figuras da entrega final.

| Notebook | Execução | Registros | *k* selecionado | Silhueta |
|---|---|---|---|---|
| `agrupamento_de_ocorrencias.ipynb` | Replicação 1 | 50.000 | 7 | 0,061 |
| `LAPD_crimes_notebook_unico.ipynb` | Replicação 2 | 100.000 | 4 | 0,114 |
| `notebook_execucao.ipynb` | Replicação 3 | 30.000 | 5 | 0,134 |

Para comparação, a execução de referência — a cadeia de três notebooks na pasta acima — usou 50.000 registros e selecionou *k* = 6, com silhueta de 0,080.

## O que cada uma contém

**Replicação 1** repete o agrupamento sobre a mesma amostra e a mesma configuração da execução de referência, em outro ambiente, sem alteração de código, de semente ou de parâmetros. Selecionou *k* = 7 contra os *k* = 6 da referência. Acrescenta a descrição dos grupos por variáveis numéricas alheias ao modelo — hora exata, idade da vítima, atraso de notificação, coordenadas e número de tipificações.

**Replicação 2** é o *pipeline* completo em arquivo único, com reimplementação própria do K-Modes em JAX, projeção por correspondência múltipla, silhueta registro a registro e intervalos de confiança de Wilson. A comparação entre essa implementação e a de biblioteca, sobre os mesmos dados e parâmetros, resultou em custos equivalentes e concordância de apenas 0,315 entre as partições.

**Replicação 3** é a execução instrumentada, voltada à caracterização sistemática dos grupos: moda e pureza por atributo, distância de variação total em relação à base, força de caracterização e mapas por grupo.

> **Nota sobre a Replicação 2:** ela rodou em configuração reduzida — busca de *k* de 2 a 8 e menos reinicializações. Os valores dela precisam ser reproduzidos em configuração plena antes de serem tratados como definitivos.

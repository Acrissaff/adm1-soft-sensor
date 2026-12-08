# 0009 — Separação dos conjuntos por experimento

**Status:** aceita para o protótipo · **Data:** 07/12/2026 · **Etapa:** 02

## Contexto

As séries do ADM1 são organizadas em arquivos por cenário. Janelas deslizantes de uma mesma
série são correlacionadas; distribuí-las aleatoriamente entre treino e teste poderia produzir
avaliação otimista. Há cinco resultados ordenados para cada classe de cenário: degrau e
estocástico.

## Decisão

Separar os experimentos antes de criar janelas, usando os três primeiros arquivos de cada
classe para treino, o quarto para validação e o quinto para teste.

## Alternativas consideradas

| Alternativa | Por que não foi escolhida |
|---|---|
| Dividir aleatoriamente as linhas/janelas | Permite que amostras temporalmente próximas ou do mesmo experimento apareçam em conjuntos diferentes |
| Dividir cada série cronologicamente | Não mede diretamente a transferência entre cenários de entrada distintos |

## Consequências

- (+) As janelas de treino, validação e teste provêm de arquivos separados.
- (+) Degrau e ruído estocástico estão representados em cada partição.
- (−) Com cinco arquivos por classe, validação e teste têm somente um experimento de cada classe.
- Obrigações: manter os arquivos ordenados/identificados de forma determinística e registrar os
  cenários reservados; quando a quantidade mudar, revisar a regra de índices em vez de assumir
  que haverá sempre cinco arquivos.
- A avaliação obtida não demonstra generalização para toda a distribuição operacional.

## Evidências

- `Soft_sensor`, `Soft_sensor_2` e `Soft_sensor_3`: listas `experimentos_*_treinamento`,
  `experimentos_*_validação` e `experimentos_*_teste`, definidas após ordenar os nomes.
- No conjunto de arquivos observado em 07/12/2026, há cinco `dataset_1h*.csv` em cada pasta
  de resultados: Degrau e Estocásticos.
- Histórico: commits `44e7671` (criação da validação) e `bef075e` (variantes).

## Relacionadas

- Guia: [02 — Desenvolvimento do soft sensor](../02-desenvolvimento-do-soft-sensor.md)

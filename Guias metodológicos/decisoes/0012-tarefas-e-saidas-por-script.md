# 0012 — Tarefas e saídas específicas por script

**Status:** proposta experimental · **Data:** 07/12/2026 · **Etapa:** 02

## Contexto

O objetivo inclui estados de natureza distinta: nitrogênio inorgânico, espécies de AGVs e
biomassa por grupos tróficos. Eles têm diferentes dimensões de saída, e as entradas
nitrogenadas disponíveis nem sempre são adequadas à tarefa de estimar nitrogênio no efluente.

## Decisão

Manter três scripts experimentais independentes, cada um com seleção de entradas própria e
uma cabeça linear cujo número de saídas corresponde aos alvos da tarefa.

## Alternativas consideradas

| Alternativa | Por que não foi escolhida |
|---|---|
| Um único modelo para todos os alvos | A implementação atual não compartilha uma representação nem compara desempenho conjunto |
| Um modelo independente para cada alvo | A configuração multialvo permite estimar conjuntamente as espécies VFA ou os grupos de biomassa |
| Usar todas as entradas em todas as tarefas | Em `Soft_sensor`, TAN e FAN foram removidos das entradas ao estimar `eff_S_IN` |

## Consequências

- (+) A saída pode ser adaptada por tarefa: um alvo de `eff_S_IN`, quatro de VFA ou sete de
  biomassa.
- (−) Entradas e arquiteturas distintas impedem atribuir diferenças de erro apenas ao tipo de
  alvo.
- (−) Scripts duplicados podem divergir em correções e parâmetros.
- Obrigações: reportar features e alvos exatos por tarefa; comparar modelos apenas sob
  protocolo comum; registrar mudanças de arquitetura e evitar tratar valores atuais como
  hiperparâmetros finais.
- `Soft_sensor` usa 12 entradas observáveis após remover `t`, TAN de entrada/efluente e FAN de
  efluente; VFA e biomassa mantêm os outros 15 observáveis após remover apenas `t`.

## Evidências

- `Soft_sensor`: `target_cols`/`out_liq_nitro` seleciona `eff_S_IN`; camada final de dimensão
  1 e descarte das três entradas nitrogenadas.
- `Soft_sensor_2`: alvos `eff_S_va`, `eff_S_bu`, `eff_S_pro`, `eff_S_ac`; saída linear de
  dimensão 4.
- `Soft_sensor_3`: alvos `eff_X_su`, `eff_X_aa`, `eff_X_fa`, `eff_X_c4`, `eff_X_pro`,
  `eff_X_ac`, `eff_X_h2`; saída linear de dimensão 7.
- No commit `61d553c`, biomassa ainda usava LSTM de uma camada e 32 unidades. O diff local
  consultado em 07/12/2026 altera `Soft_sensor_3` para duas camadas e 256 unidades; a chamada
  instancia `dropout=0.0` (apesar do valor padrão 0,2 no construtor).

## Relacionadas

- Guia: [02 — Desenvolvimento do soft sensor](../02-desenvolvimento-do-soft-sensor.md)

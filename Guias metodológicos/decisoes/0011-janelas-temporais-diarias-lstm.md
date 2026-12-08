# 0011 — Janelas temporais diárias na LSTM

**Status:** proposta experimental · **Data:** 07/12/2026 · **Etapa:** 02

## Contexto

O processo é dinâmico e cada arquivo `dataset_1h` contém uma série temporal em grade horária,
com `t` em dias. Os scripts transformam a série em janelas consecutivas e estimam o alvo no
instante final.

## Decisão

Para o protótipo, selecionar amostras em tempos inteiros (`t % 1 == 0`) e usar uma LSTM
sequência-para-um com histórico de sete amostras diárias nas variantes de nitrogênio e VFA;
a cópia de trabalho de biomassa amplia o histórico para 14 amostras.

## Alternativas consideradas

| Alternativa | Por que não foi escolhida |
|---|---|
| Usar todos os pontos horários | Não foi a configuração implementada nas primeiras variantes; aumenta a resolução e a quantidade de janelas |
| Estimar o próximo instante após a janela | O protótipo estima o alvo do último instante, não uma previsão futura |
| Concatenar janelas entre experimentos | Criaria históricos artificiais na fronteira de séries independentes |

## Consequências

- (+) A janela fornece contexto temporal ao modelo e preserva o alinhamento do alvo com a
  última observação.
- (−) `t % 1 == 0` resulta em amostragem diária; “7” e “14” representam dias de histórico,
  apesar de os CSVs de origem serem horários.
- (−) A diferença entre 7 e 14 amostras não permite comparar arquiteturas de modo controlado.
- Obrigações: documentar a unidade de `t`, nunca juntar janelas de arquivos diferentes e
  decidir a frequência/horizonte com justificativa antes de fixar o protocolo do artigo.
- A ampliação para 14 amostras e a rede maior em `Soft_sensor_3` estão apenas na cópia de
  trabalho, sem commit em 07/12/2026; são experimentos pendentes de validação.

## Evidências

- `filter_columns` aplica `df['t'] % 1 == 0` nos três scripts.
- `criar_janelas` constrói sequências dentro de cada par de tabelas do mesmo experimento e
  associa cada sequência ao alvo do seu último índice.
- Em 07/12/2026, `Soft_sensor_3` tem diff local: `sequence_length` alterado de 7 para 14.
- Histórico: `e2d22a0`, `bef075e` e `61d553c`; diff de trabalho consultado em 07/12/2026.

## Relacionadas

- Guia: [02 — Desenvolvimento do soft sensor](../02-desenvolvimento-do-soft-sensor.md)

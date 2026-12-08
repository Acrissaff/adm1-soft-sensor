# 0010 — Normalização ajustada somente no treino

**Status:** aceita para o protótipo · **Data:** 07/12/2026 · **Etapa:** 02

## Contexto

As variáveis observadas e os estados-alvo têm escalas distintas. A LSTM é treinada com MSE,
logo a escala dos dados afeta a otimização. Usar estatísticas de validação ou teste para
ajustar o escalonamento também contaminaria a avaliação.

## Decisão

Aplicar normalização min–max por coluna, calculando mínimos e amplitudes nos experimentos de
treino e reutilizando esses parâmetros na validação e no teste.

## Alternativas consideradas

| Alternativa | Por que não foi escolhida |
|---|---|
| Ajustar um escalonador por partição | Coloca os conjuntos em escalas diferentes e usa informação de validação/teste |
| Normalizar cada série individualmente | Altera a referência entre cenários e pode ocultar diferenças de nível |
| Treinar diretamente nas escalas originais | Escalas heterogêneas podem dominar a função de perda |

## Consequências

- (+) A transformação de validação e teste depende apenas dos dados de treino.
- (+) Mínimo e amplitude do alvo são preservados para converter previsões à escala original.
- (−) Valores fora da faixa de treino podem ficar abaixo de 0 ou acima de 1; não são truncados.
- Obrigações: guardar os parâmetros de transformação junto ao modelo/configuração para
  inferência e aplicação futura; tratar amplitudes nulas com divisor unitário, como fazem os
  scripts.
- MSE, MAE e RMSE reportadas após a conversão ficam na escala/unidade do alvo (MSE na unidade
  ao quadrado).

## Evidências

- Funções `min_max_normalize`, `norm_param` e `converter_escala_original` nos três scripts.
- A referência de normalização de entrada e saída é construída a partir das listas de treino;
  os alvos de validação/teste usam essa referência.
- As métricas são calculadas depois da conversão à escala original.

## Relacionadas

- Guia: [02 — Desenvolvimento do soft sensor](../02-desenvolvimento-do-soft-sensor.md)

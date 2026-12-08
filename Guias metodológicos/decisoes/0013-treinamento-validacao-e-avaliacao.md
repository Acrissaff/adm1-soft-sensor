# 0013 — Treinamento com validação e avaliação separada

**Status:** aceita para o protótipo · **Data:** 07/12/2026 · **Etapa:** 02

## Contexto

O protótipo inicial treinava por número fixo de épocas e ainda não separava explicitamente
validação e teste. O histórico posterior introduziu seleção do estado do modelo pela validação,
avaliação no teste e artefatos quantitativos/visuais.

## Decisão

Treinar com MSE e Adam, selecionar/restaurar o estado de menor perda de validação e manter o
conjunto de teste fora do ajuste, reportando MSE, MAE e RMSE após retornar à escala original.

## Alternativas consideradas

| Alternativa | Por que não foi escolhida |
|---|---|
| Número fixo de épocas sem validação | Não seleciona o estado do modelo com base em dados separados |
| Escolher hiperparâmetros pelo erro de teste | Contamina a estimativa final de generalização |
| Reportar somente a perda normalizada | Não expressa diretamente o erro na escala de cada alvo |

## Consequências

- (+) A validação seleciona o estado e o teste é avaliado após o treinamento.
- (+) Curvas de aprendizado, gráficos de comparação e arquivos CSV tornam as execuções
  inspecionáveis.
- (−) A execução completa não é reprodutível apenas a partir dos CSVs de métricas, pois os
  artefatos não identificam integralmente versão do código, dados e configuração.
- Obrigações: usar o teste somente para a avaliação final; registrar os parâmetros efetivos e
  a versão do código e dos dados; associar cada métrica ao alvo e à unidade correspondente.
- Semente configurada: 42 para Python, NumPy e PyTorch; determinismo cuDNN é solicitado, mas
  não garante por si só reprodutibilidade bit a bit em todo hardware/ambiente.

## Evidências

- `SEED = 42`, inicialização dos geradores e `torch.backends.cudnn.deterministic = True` nos
  scripts.
- Parâmetros atuais: `batch_size=32`, `lr=0.001`, `max_epocas=10000`, `paciencia=200`,
  `min_delta=1e-5`; melhor `state_dict` copiado e restaurado.
- Relatórios de métricas distinguem treino, validação e teste; gráficos mostram curva de
  aprendizado e previsões no teste.
- Histórico: `44e7671` adiciona validação e avaliação; `bef075e` adiciona variantes com
  semente e saídas separadas.

## Relacionadas

- Guia: [02 — Desenvolvimento do soft sensor](../02-desenvolvimento-do-soft-sensor.md)

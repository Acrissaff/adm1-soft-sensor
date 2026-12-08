# 02 — Desenvolvimento do soft sensor

**Status:** em andamento · **Última atualização:** 07/12/2026

Este guia registra a implementação experimental do soft sensor a partir dos dados sintéticos
do ADM1. Os modelos e resultados aqui descritos são protótipos: ainda não constituem uma
arquitetura final nem evidência de desempenho em dados reais.

## 1. Objetivo

Estimar variáveis internas de difícil medição a partir de observáveis do reator. Os scripts
atuais implementam três tarefas supervisionadas: nitrogênio inorgânico, ácidos graxos
voláteis (AGVs/VFA) e biomassa por grupo trófico.

## 2. Entradas e pré-requisitos

- Os arquivos `dataset_1h*.csv` gerados para cada cenário nas pastas
  `Experimentos/Experimentos Degrau/resultados/` e
  `Experimentos/Experimentos Estocásticos/resultados/`.
- Cada tabela combina variáveis observáveis do reator com os estados ADM1 usados como rótulos.
- Os scripts leem cinco resultados ordenados por nome em cada classe de cenário (degrau e
  estocástico). A execução depende de caminhos absolutos locais definidos no código.
- Os arquivos `Soft_sensor`, `Soft_sensor_2` e `Soft_sensor_3` são scripts Python sem extensão.

## 3. Método

### 3.1 Separação dos experimentos

Os dados são separados por arquivo de experimento antes da criação das janelas temporais.
Com cinco arquivos em cada classe, os três primeiros são usados para treino, o quarto para
validação e o quinto para teste. Assim, janelas do mesmo experimento não atravessam conjuntos.
Os scripts juntam os conjuntos de degrau e estocástico correspondentes.

Essa separação avalia generalização para os cenários reservados, mas ainda representa apenas
um experimento de validação e um de teste de cada classe. Não deve ser descrita como validação
abrangente de toda a distribuição operacional.

### 3.2 Variáveis

| Script | Entradas usadas | Alvos |
|---|---|---|
| `Soft_sensor` | 12 observáveis: HRT, pH, alcalinidades, acidez volátil, sólidos e DQO de entrada/efluente | `eff_S_IN` |
| `Soft_sensor_2` | 15 observáveis: os anteriores e TAN de entrada/efluente e FAN do efluente | `eff_S_va`, `eff_S_bu`, `eff_S_pro`, `eff_S_ac` |
| `Soft_sensor_3` | 15 observáveis: os anteriores e TAN de entrada/efluente e FAN do efluente | `eff_X_su`, `eff_X_aa`, `eff_X_fa`, `eff_X_c4`, `eff_X_pro`, `eff_X_ac`, `eff_X_h2` |

O tempo `t` é usado para selecionar as amostras e alinhar entradas e alvos, mas é removido
antes de alimentar a rede. O script de `eff_S_IN` também remove as três colunas de espécies
nitrogenadas da entrada. Os alvos são estados de saída da simulação; as colunas preservam as
unidades presentes nos CSVs do ADM1.

### 3.3 Amostragem, normalização e janelas

Embora os arquivos de origem tenham resolução de uma hora (`dataset_1h`), a condição
`t % 1 == 0` seleciona somente tempos inteiros. Como `t` é expresso em dias, a amostragem
efetivamente usada pelo protótipo é diária, e não horária.

As entradas e os alvos são normalizados por min–max. Mínimos e amplitudes são calculados nos
experimentos de treino e reutilizados na validação e no teste; previsões e rótulos são
convertidos de volta à escala original antes do cálculo das métricas. A normalização é feita
separadamente por coluna.

Cada amostra da LSTM contém uma janela de observações consecutivas do mesmo experimento e
prevê o alvo no último instante dessa janela (mapeamento sequência-para-um). As janelas não
cruzam fronteiras entre experimentos. As versões de `Soft_sensor` e `Soft_sensor_2` usam sete
amostras diárias; a versão atual de trabalho de `Soft_sensor_3` usa 14. Portanto, esses
horizontes correspondem a sete e 14 dias de histórico, respectivamente, não a horas.

## 4. Implementação

Os três scripts usam PyTorch, uma LSTM e uma camada linear de saída. As tarefas são treinadas
em scripts independentes para permitir diferentes conjuntos de alvos e variáveis de entrada.

| Script | Saída | Arquitetura identificada |
|---|---|---|
| `Soft_sensor` | um alvo (`eff_S_IN`) | LSTM de uma camada, 32 unidades ocultas; saída linear |
| `Soft_sensor_2` | quatro alvos VFA | LSTM de uma camada, 32 unidades ocultas; saída linear multivariada |
| `Soft_sensor_3` | sete alvos de biomassa | no último commit, LSTM de uma camada e 32 unidades; na cópia de trabalho, duas camadas, 256 unidades e `dropout=0.0` na instanciação |

A evolução recente está registrada nos commits `e2d22a0` (protótipo LSTM), `44e7671`
(validação e avaliação), `bef075e` (variantes reproduzíveis) e `61d553c` (saídas de biomassa).
Na data deste guia, `Soft_sensor_3` também contém alterações locais não commitadas: janela de
14 amostras e aumento da rede. Esses parâmetros ainda são experimentais.

O treinamento usa Adam, MSE, lotes de 32, taxa de aprendizado 0,001 e limite de 10.000 épocas.
O melhor estado segundo a perda de validação é restaurado, com parada antecipada após 200
épocas sem melhora de pelo menos `1e-5`. Esses valores descrevem a implementação atual, não
uma otimização comparativa de hiperparâmetros.

## 5. Resultados e artefatos

Os scripts exportam métricas MSE, MAE e RMSE para treino, validação e teste, após retornar
previsões e alvos à escala original. Também produzem curvas de aprendizado, gráficos
previsto-versus-alvo e séries temporais de teste. Os arquivos existentes na raiz incluem:

- `metricas_soft_sensor_S_IN.csv`, `metricas_soft_sensor_VFA.csv` e
  `metricas_soft_sensor_BIOMASS.csv`;
- `curva_aprendizado_S_IN.png`, `curva_aprendizado_VFA.png` e
  `curva_aprendizado_BIOMASS.png`;
- figuras de comparação e séries temporais de teste com os sufixos correspondentes.

Esses artefatos são registros de execuções do protótipo, não uma comparação controlada entre
arquiteturas. Antes de citar valores no artigo, associar cada resultado à versão exata do
script, aos dados, à semente e aos parâmetros da execução; não misturar resultados produzidos
antes e depois das alterações locais em `Soft_sensor_3`.

## 6. Verificação

- A separação por experimento precede a criação das janelas, evitando que janelas do mesmo
  arquivo sejam repartidas entre treino, validação e teste.
- O escalonador é ajustado nos dados de treino e aplicado sem reajuste aos outros conjuntos.
- Os scripts verificam se os tempos das previsões de teste estão alinhados ao número de
  alvos.
- Os CSVs de métricas e figuras de cada tarefa servem como saídas verificáveis da execução.

Ainda falta uma execução reproduzível documentada de ponta a ponta, incluindo comando,
ambiente, hash do código, dados efetivamente lidos e métricas comparáveis.

## 7. Limitações e riscos

- Dados sintéticos do ADM1 não substituem validação com dados experimentais.
- Uma única simulação por classe nos conjuntos de validação e teste limita a avaliação da
  variabilidade entre cenários.
- A filtragem diária descarta a resolução horária disponível e precisa ser justificada ou
  revisada antes de fixar a frequência de operação do sensor.
- Os caminhos absolutos impedem portabilidade direta para outras máquinas.
- Variáveis de entrada, exclusões, janela e tamanho da rede variam entre tarefas; os resultados
  atuais não isolam o efeito de cada escolha.
- MSE/MAE/RMSE agregadas não substituem análise de erros por variável, cenário e regime
  dinâmico.

## 8. Próximos passos

1. Tornar os caminhos relativos à raiz do projeto e validar a presença e o esquema dos CSVs.
2. Corrigir/documentar os comentários de partição para refletir três experimentos de treino,
   um de validação e um de teste por classe, quando houver cinco arquivos.
3. Comparar a amostragem horária com a diária e definir o horizonte temporal com justificativa
   física/operacional.
4. Fixar versões e configurações por tarefa; comparar modelos baseline e LSTM sob a mesma
   partição e protocolo.
5. Salvar configuração, métricas e identificadores dos dados/código junto a cada execução.
6. Avaliar generalização em cenários independentes adicionais e, posteriormente, dados reais.

## 9. Decisões relacionadas

- [0009 — Separação dos conjuntos por experimento](decisoes/0009-separacao-por-experimento.md)
- [0010 — Normalização ajustada somente no treino](decisoes/0010-normalizacao-ajustada-no-treino.md)
- [0011 — Janelas temporais diárias na LSTM](decisoes/0011-janelas-temporais-diarias-lstm.md)
- [0012 — Tarefas e saídas específicas por script](decisoes/0012-tarefas-e-saidas-por-script.md)
- [0013 — Treinamento com validação e avaliação separada](decisoes/0013-treinamento-validacao-e-avaliacao.md)

## 10. Histórico de revisões

| Data | Mudança |
|---|---|
| 07/12/2026 | Registro inicial do protótipo e das decisões identificadas no histórico Git e nos scripts |

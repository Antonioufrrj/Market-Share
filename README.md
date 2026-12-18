# Predição de Market Share Móvel — Vivo

Este repositório contém a análise e o modelo de previsão do market share da Vivo no mercado brasileiro de telefonia móvel.

## Origem dos dados

Os dados são **públicos e provenientes do painel de Acessos de Telefonia Móvel da Anatel**:
**https://informacoes.anatel.gov.br/paineis/acessos/telefonia-movel**

A base utilizada (`tvic_ods_mkt_shre_mvel_ddd_1_1.txt`) é um recorte desse painel: quantidade de acessos (parque) por mês, operadora, produto, DDD e tipo de pessoa.

---

## Enunciado original do teste (data_science_test.pdf)

> Este documento substitui o PDF do teste, que será apagado. O conteúdo abaixo é o que dele importa.

**Título:** Teste de Ciência de Dados — Predição de marketing share

**Informações sobre a base:**
- BASE: informações públicas com dados de parque (quantidade de acessos)
- PERÍODO: 02/2021 a 11/2023

**Dicionário de dados:**

| Campo | Descrição | Exemplo |
|---|---|---|
| `NU_ANO_MES_RFRN` | Ano/mês de referência | `202311` |
| `NM_SGMT_OPRD` | Nome do segmento da base | `MÓVEL` |
| `DS_SGMT_PRDT` | Descrição do segmento do produto | `PRÉ PAGO` \| `PÓS PAGO` |
| `NM_OPRD_AGRP` | Nome agrupado da operadora | `CLARO` \| `TIM` \| `VIVO` \| `OI` |
| `CD_NACL_CHIP` | Código nacional de cadastro (CHIP), vulgo DDD | `11` \| `21` \| `32` |
| `NO_TIPO_PSSA` | Nome do tipo da pessoa | `PESSOA FÍSICA` \| `PESSOA JURÍDICA` |
| `QT_ACSS` | Quantidade de acessos (parque) | `90123` |

**Tarefa:** analisar e prever o market share da Vivo nos próximos 3 meses, com a técnica e a linguagem de preferência. Insights adicionais relevantes para o negócio são bem-vindos, pois o market share orienta onde a empresa deve olhar e atuar.

**Entregáveis exigidos:**
- Código-fonte (preferencialmente Python, Scala ou R)
- Relatório explicativo em documento ou apresentação

**Observações do teste:**
- Documentar o código de maneira clara
- Justificar todas as decisões tomadas no processo

---

## Arquivos do projeto

| Arquivo | Conteúdo |
|---|---|
| `tvic_ods_mkt_shre_mvel_ddd_1_1.txt` | Base de dados (CSV com `sep=';'`, encoding `latin-1`) |
| `predição_marketing_share.ipynb` | Análise exploratória e insights estratégicos (3 questões de negócio) |
| `modelo_previsao_market_share.ipynb` | Modelagem e previsão do share da Vivo para 3 meses |
| `README.md` | Este documento (inclui o conteúdo do PDF original do teste, já apagado) |

**Como carregar a base:**
```python
df = pd.read_csv('tvic_ods_mkt_shre_mvel_ddd_1_1.txt', sep=';', encoding='latin-1',
                 dtype={'CD_NACL_CHIP': str})
df['PERIODO'] = pd.to_datetime(df['NU_ANO_MES_RFRN'].astype(str), format='%Y%m')
```

---

## Visão geral da base (verificada)

- 34.775 linhas; 34 meses (2021-02 a 2023-11); 67 DDDs distintos
- Segmento único: `MOVEL`; produtos: `PRÉ PAGO` e `PÓS PAGO`; tipos: `PESSOA FÍSICA` e `PESSOA JURÍDICA`
- Operadoras presentes: `CLARO`, `OI` (até 2022-03), `OUTROS`, `TIM`, `VIVO`
- Parque total do mercado: 238,5 M de acessos (2021-02) → 254,9 M (2023-11)
- Detalhe importante de leitura: os acentos vêm corrompidos pelo encoding (`P�S PAGO`, `PESSOA F�SICA`); usar `latin-1` e normalizar os rótulos de produto por regex

---

## Insights principais

### 1. Quebra estrutural em abril/2022: a saída da Oi redefiniu o mercado

A Oi Móvel está na base até 2022-03 com ~42 M de acessos (16,3% de share) e desaparece em 2022-04. No mesmo mês, os shares saltam:

| Operadora | Share 2022-03 | Share 2022-04 | Variação |
|---|---|---|---|
| Vivo | 33,0% | 38,1% | +5,0 pp |
| Claro | 27,8% | 32,8% | +5,0 pp |
| TIM | 20,3% | 26,5% | +6,2 pp |

Entre março e julho de 2022, a variação líquida de acessos foi de aproximadamente +14,1 M (Vivo), +14,2 M (Claro) e +16,7 M (TIM), compatível com a absorção dos clientes da Oi pelas três operadoras (concentração aprovada pela Anatel/CADE). Qualquer modelo treinado nessa série precisa tratar esse degrau; ignorá-lo infla o erro das previsões.

### 2. Market share consolidado (2023-11)

| Operadora | Share inicial (2021-02) | Share final (2023-11) | Variação |
|---|---|---|---|
| VIVO | 33,3% | **38,7%** | +5,5 pp |
| CLARO | 27,4% | **33,8%** | +6,4 pp |
| TIM | 21,7% | **24,0%** | +2,3 pp |
| OUTROS | 1,9% | **3,5%** | +1,6 pp |
| OI | 15,8% | — | saiu da base |

No recorte pós-consolidação (abril/2022 em diante), o share da Vivo é estável, oscilando entre ~38,3% e 39,1%: sobe até o pico de 39,1% (2023-02) e recua suavemente até 38,7% (2023-11). A Claro é quem mais ganha share no período total; a Vivo tem o maior share absoluto.

### 3. Migração de mix: o mercado sai do pré e vai para o pós-pago

- Participação do pós-pago no parque total: **51,5% (2021-02) → 57,9% (2023-11)**, ou +6,4 pp; o pré recua de 48,5% para 42,1%
- A Vivo cresce nos dois produtos: share de 37,2% → 41,7% no pós (+4,5 pp) e de 29,1% → 34,7% no pré (+5,6 pp)
- Leitura de negócio: parte do ganho no pré-pago da Vivo vem da herança de clientes Oi (fortemente pré-pago); o crescimento estrutural de mercado, porém, está no pós, onde a Vivo também amplia liderança

### 4. Geografia: onde a Vivo lidera e onde perde

Liderança por DDD no último mês (2023-11): **Vivo lidera em 28 dos 67 DDDs, Claro em 25, TIM em 12 e OUTROS em 2 (DDDs 16 e 34, praças regionais como a área da Algar em Uberlândia)**.

- **Fortes da Vivo:** DDD 28 (86,5%), 27 (72,5%), 93 (71,1%), 79 (70,7%), 38 (67,3%) — ES, interior/NE, forte predominância em praças menores
- **Capitais estratégicas:** Vivo ganha em **São Paulo, DDD 11 (48,8% vs 26,2% Claro e 22,6% TIM)** e em **Belo Horizonte, DDD 31 (48,2%)**; perde claramente no **Rio de Janeiro, DDD 21 (25,1% vs 42,7% da Claro)**
- **Fracos da Vivo:** DDD 63 (12,7%), 16 (14,3%), 42/45/44 (17–18%) — o Paraná inteiro (DDDs 41 a 49) é liderado pela TIM, herança da praça histórica da Oi absorvida por ela
- **Maiores perdas de share da Vivo por DDD (2021-02 → 2023-11):** 54 (-8,9 pp), 15 (-7,4 pp), 97, 95 e 16
- **Maiores ganhos:** DDDs 85 (+25,1 pp), 81 (+23,5 pp), 83 (+19,8 pp), 98 (+19,3 pp), 84 (+19,0 pp) — expansão expressiva no interior do NE e de SP, em boa parte também reflexo da redistribuição da base Oi

### 5. Quem disputa com quem: correlação das variações mensais de share

Correlação entre as variações mensais de share (joint de operadoras):

| | Claro | Oi | Outros | TIM | Vivo |
|---|---|---|---|---|---|
| Claro | 1,00 | 0,20 | -0,08 | -0,50 | **-0,58** |
| Vivo | -0,58 | -0,59 | 0,15 | 0,40 | 1,00 |

- **Vivo × Claro = -0,58**: relação fortemente inversa; quando uma ganha, a outra tende a perder. São as duas principais disputantes diretas do share.
- **Oi × TIM = -0,78**: no período em que a Oi declinava, a TIM era a maior capturadora.
- **TIM × Vivo = +0,40**: positivamente correlacionadas — cresceram juntas às custas da Oi e das praças regionais, não uma contra a outra.
- Conclusão prática: o share é um jogo de soma zero na base; monitorar Claro é o melhor termômetro do risco à posição da Vivo.

### 6. Pessoa jurídica é um mercado distinto

No último mês (acessos em milhões):

| Operadora | PF | PJ |
|---|---|---|
| VIVO | 74,6 | 24,2 |
| CLARO | 66,3 | 19,9 |
| TIM | 53,3 | 7,9 |
| OUTROS | 1,9 | **7,0** |

O grupo OUTROS tem perfil atípico: mais acessos PJ (7,0 M) que PF (1,9 M), indicando presença relevante de operadoras regionais/MVNOs corporativas. A Vivo lidera em PF e em PJ, com a maior carteira corporativa das grandes.

---

## Modelagem e previsão (`modelo_previsao_market_share.ipynb`)

**Objetivo:** prever o market share da Vivo para dez/2023, jan/2024 e fev/2024.

**Série analisada:** share mensal da Vivo (total de acessos Vivo ÷ total do mercado), 34 pontos (2021-02 a 2023-11), mínimo 32,9%, máximo 39,1%, média 36,2%.

**Decisões e justificativas:**
1. **Diagnóstico antes de modelar:** testes ADF (p=0,74) e KPSS (p=0,02) concluem que a série é **não-estacionária** — há o degrau estrutural de abril/2022. Por isso foram testados modelos capazes de lidar com diferenças/tendência, e a validação é feita por *walk-forward*, simulando o uso real e evitando *look-ahead bias*.
2. **Três famílias de modelo em competição**, avaliadas com **Walk-Forward Validation (6 folds, horizonte de 3 meses)**: SARIMA via auto-ARIMA (AIC), Prophet e XGBoost com features de série (lags, médias móveis, tendência, calendário).
3. **Seleção pelo menor RMSE** no backtesting.

**Resultados do backtesting:**

| Modelo | MAE (pp) | RMSE (pp) | MAPE |
|---|---|---|---|
| **SARIMA** | **0,142** | **0,170** | **0,37%** |
| XGBoost | 0,203 | 0,271 | 0,52% |
| Prophet | 3,553 | 4,535 | 9,14% |

O Prophet foi descartado: com apenas 34 pontos e uma quebra estrutural no meio da série, ele extrapolou a tendência de queda pós-pico e errou na casa de pontos percentuais inteiros.

**Previsão final (SARIMA treinado com toda a série):**

| Período | Previsão | IC inferior | IC superior |
|---|---|---|---|
| 2023-12 | 38,73% | 38,39% | 39,07% |
| 2024-01 | 38,73% | 38,39% | 39,07% |
| 2024-02 | 38,73% | 38,39% | 39,07% |

Último valor observado (2023-11): 38,73%. A previsão é de **estabilidade** (~38,7%, ±0,34 pp), coerente com os 20 meses pós-consolidação, em que a série oscila num intervalo estreito sem tendência clara. A importância de features do XGBoost corrobora: `lag_1` é de longe a variável mais relevante (a série é persistente mês a mês), seguida de tendência e média móvel de 3 meses.

**Limitações e próximos passos:**
- Série curta (34 pontos) e com uma quebra estrutural; intervalos de confiança são aproximados (±2×RMSE)
- Melhorias possíveis: modelar share por DDD/produto e agregar; adicionar variáveis exógenas (preços, promoções, portabilidade, cobertura 5G); re-treinar mensalmente com os novos dados do painel da Anatel

---

## Notas de reprodutibilidade

- Acentos corrompidos: sempre ler com `encoding='latin-1'`; os rótulos de produto exigem normalização (ex.: regex para `PÓS/PRÉ PAGO`)
- `CD_NACL_CHIP` deve ser lido como string para preservar DDDs com zero à esquerda e consistência de chave
- Os notebooks de análise e de modelagem partem do mesmo arquivo txt; nenhum dado externo é necessário
- Os números citados neste README foram recalculados diretamente da base com a mesma pipeline de leitura descrita acima; o notebook de insights não tinha saídas salvas quando este documento foi escrito

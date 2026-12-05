# 🌡️ Máxima prevista para 05/12/2026: 25,1 °C

📌 **Modelo vigente mantido** · 🟢 **Sem alerta de drift** · 1 dia novo no ERA5 (28/11/2026)

Previsão feita com os dados até 04/12/2026: ERA5 até 28/11/2026 e, depois, dado provisório da API de previsão do Open-Meteo.

### 🗳️ Votação: 26 candidatas, 8 eleitas
Cada método vota nas suas 10 melhores olhando só o treino, e entra quem tiver pelo menos 2 votos.

| Feature | SelectKBest | Random Forest | RFE | Votos |
|:--|:-:|:-:|:-:|:-:|
| `tmed` | ● | ● | ● | 3 |
| `dia_ano_cos` | ● | ● | ● | 3 |
| `tmin` | ● | ● | ● | 3 |
| `vento_dir_cos` |  | ● | ● | 2 |
| `tmax` | ● | ● |  | 2 |
| `radiacao` | ● |  | ● | 2 |
| `pressao_delta` |  | ● | ● | 2 |
| `rajada` |  | ● | ● | 2 |

<details><summary>As outras 18 candidatas</summary>

| Feature | SelectKBest | Random Forest | RFE | Votos |
|:--|:-:|:-:|:-:|:-:|
| `orvalho` | ● |  |  | 1 |
| `tmax_media7` | ● |  |  | 1 |
| `amplitude` |  |  | ● | 1 |
| `pressao` | ● |  |  | 1 |
| `tmax_media3` | ● |  |  | 1 |
| `chuva` |  | ● |  | 1 |
| `nuvens` |  |  | ● | 1 |
| `vento_dir_sin` |  | ● |  | 1 |
| `dia_ano_sin` |  | ● |  | 1 |
| `tmax_lag1` | ● |  |  | 1 |
| `umidade` |  |  | ● | 1 |
| `tmax_lag2` |  |  |  | 0 |
| `tmax_lag3` |  |  |  | 0 |
| `tmax_delta` |  |  |  | 0 |
| `vento_med` |  |  |  | 0 |
| `chuva_3d` |  |  |  | 0 |
| `vento_max` |  |  |  | 0 |
| `umidade_delta` |  |  |  | 0 |

</details>

### 🏁 Competição A × B: erro médio na validação, de 29/10/2025 a 28/10/2026

| Modelo | MAE (°C) | Erra menos que a persistência |
|:--|--:|--:|
| 🥇 **B · HistGradientBoosting** | 1,930 | 25,7% |
| A · Ridge | 1,971 | 24,2% |
| Persistência (amanhã = hoje) | 2,599 | referência |

### 📌 Promoção: modelo mantido

| | MAE na mesma janela (°C) |
|:--|--:|
| Modelo vigente | 1,928 |
| Vencedor desta execução (B · HistGradientBoosting) | 1,930 |
| **Melhora** (o limiar é 2%) | **−0,1%** |

_Melhora de -0,1% sobre o vigente, abaixo do limiar de 2%._

### 🔮 Previsões do modelo vigente

| Dia | Previsto | Real | Erro |
|:--|--:|--:|--:|
| **05/12/2026** | **25,1 °C** | aguardando | |
| 28/11/2026 | 26,5 °C | 19,6 °C | +6,9 °C |
| 27/11/2026 | 24,9 °C | 23,6 °C | +1,3 °C |
| 26/11/2026 | 28,6 °C | 22,1 °C | +6,5 °C |

O valor real chega com uns 7 dias de atraso. No teste (últimos 30 dias) o vigente errou 1,80 °C em média, contra 2,52 °C da persistência.

### 🟢 Drift: sem alerta

| Sinal | Valor | Alarme acima de |
|:--|--:|--:|
| Maior PSI sazonal (`radiacao`) | 0,62 | 1,0 |
| Erro do último mês ÷ mesmas datas do ano anterior | 0,70 | 1,5 |

<details><summary>🔎 Rastreabilidade</summary>

- **Versão dos dados:** `dv-20261128-a0d0f299` (6.176 dias, de 01/01/2010 a 28/11/2026)
- **Dado provisório:** de 29/11/2026 a 04/12/2026, da API de previsão do Open-Meteo, só na linha da previsão (`evidencias/ciclos/20261205-192136/provisorio.csv`)
- **Janelas:** treino de 07/01/2010 a 28/10/2025 · validação de 29/10/2025 a 28/10/2026 · teste de 29/10/2026 a 27/11/2026
- **Runs no MLflow:** votação `06b24583` · A `6894cec9` · B `0ade41c7` · decisão `4cc76748` · previsões `550f48d3` · monitoramento `4b2ebcc8`
- **Evidências:** [`evidencias/ciclos/20261205-192136/`](https://github.com/zanelladev/n3-mlops-temperatura-jaragua/tree/main/evidencias/ciclos/20261205-192136/)

</details>

<sub>Execução agendada de 05/12/2026 às 16:21 (horário de Brasília) · identificador `20261205-192136`</sub>

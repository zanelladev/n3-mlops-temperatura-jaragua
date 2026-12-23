# 🌡️ Máxima prevista para 23/12/2026: 29,2 °C

📌 **Modelo vigente mantido** · 🟢 **Sem alerta de drift** · 1 dia novo no ERA5 (16/12/2026)

Previsão feita com os dados até 22/12/2026: ERA5 até 16/12/2026 e, depois, dado provisório da API de previsão do Open-Meteo.

### 🗳️ Votação: 26 candidatas, 8 eleitas
Cada método vota nas suas 10 melhores olhando só o treino, e entra quem tiver pelo menos 2 votos.

| Feature | SelectKBest | Random Forest | RFE | Votos |
|:--|:-:|:-:|:-:|:-:|
| `tmed` | ● | ● | ● | 3 |
| `dia_ano_cos` | ● | ● | ● | 3 |
| `tmin` | ● | ● | ● | 3 |
| `vento_dir_cos` |  | ● | ● | 2 |
| `radiacao` | ● |  | ● | 2 |
| `tmax` | ● | ● |  | 2 |
| `pressao_delta` |  | ● | ● | 2 |
| `rajada` |  | ● | ● | 2 |

<details><summary>As outras 18 candidatas</summary>

| Feature | SelectKBest | Random Forest | RFE | Votos |
|:--|:-:|:-:|:-:|:-:|
| `orvalho` | ● |  |  | 1 |
| `tmax_media7` | ● |  |  | 1 |
| `amplitude` |  |  | ● | 1 |
| `pressao` | ● |  |  | 1 |
| `chuva` |  | ● |  | 1 |
| `tmax_media3` | ● |  |  | 1 |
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
| `umidade_delta` |  |  |  | 0 |
| `vento_max` |  |  |  | 0 |

</details>

### 🏁 Competição A × B: erro médio na validação, de 16/11/2025 a 15/11/2026

| Modelo | MAE (°C) | Erra menos que a persistência |
|:--|--:|--:|
| 🥇 **B · HistGradientBoosting** | 1,902 | 25,8% |
| A · Ridge | 1,948 | 24,0% |
| Persistência (amanhã = hoje) | 2,564 | referência |

### 📌 Promoção: modelo mantido

| | MAE na mesma janela (°C) |
|:--|--:|
| Modelo vigente | 1,903 |
| Vencedor desta execução (B · HistGradientBoosting) | 1,902 |
| **Melhora** (o limiar é 2%) | **0,1%** |

_Melhora de 0,1% sobre o vigente, abaixo do limiar de 2%._

### 🔮 Previsões do modelo vigente

| Dia | Previsto | Real | Erro |
|:--|--:|--:|--:|
| **23/12/2026** | **29,2 °C** | aguardando | |
| 16/12/2026 | 28,4 °C | 26,6 °C | +1,8 °C |
| 15/12/2026 | 28,2 °C | 30,9 °C | −2,7 °C |
| 13/12/2026 | 26,5 °C | 28,7 °C | −2,2 °C |

O valor real chega com uns 7 dias de atraso. No teste (últimos 30 dias) o vigente errou 2,39 °C em média, contra 3,60 °C da persistência.

### 🟢 Drift: sem alerta

| Sinal | Valor | Alarme acima de |
|:--|--:|--:|
| Maior PSI sazonal (`tmin`) | 0,66 | 1,0 |
| Erro do último mês ÷ mesmas datas do ano anterior | 0,94 | 1,5 |

<details><summary>🔎 Rastreabilidade</summary>

- **Versão dos dados:** `dv-20261216-edd8ccb1` (6.194 dias, de 01/01/2010 a 16/12/2026)
- **Dado provisório:** de 17/12/2026 a 22/12/2026, da API de previsão do Open-Meteo, só na linha da previsão (`evidencias/ciclos/20261223-175556/provisorio.csv`)
- **Janelas:** treino de 07/01/2010 a 15/11/2025 · validação de 16/11/2025 a 15/11/2026 · teste de 16/11/2026 a 15/12/2026
- **Runs no MLflow:** votação `e0bee81e` · A `9a84faec` · B `1351eab1` · decisão `4592bded` · previsões `61d89488` · monitoramento `0ab2e97a`
- **Evidências:** [`evidencias/ciclos/20261223-175556/`](https://github.com/zanelladev/n3-mlops-temperatura-jaragua/tree/main/evidencias/ciclos/20261223-175556/)

</details>

<sub>Execução agendada de 23/12/2026 às 14:55 (horário de Brasília) · identificador `20261223-175556`</sub>

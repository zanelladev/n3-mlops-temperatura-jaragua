# 🌡️ Máxima prevista para 16/12/2026: 28,4 °C

📌 **Modelo vigente mantido** · 🟢 **Sem alerta de drift** · 1 dia novo no ERA5 (09/12/2026)

Previsão feita com os dados até 15/12/2026: ERA5 até 09/12/2026 e, depois, dado provisório da API de previsão do Open-Meteo.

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
| `umidade_delta` |  |  |  | 0 |
| `vento_max` |  |  |  | 0 |

</details>

### 🏁 Competição A × B: erro médio na validação, de 09/11/2025 a 08/11/2026

| Modelo | MAE (°C) | Erra menos que a persistência |
|:--|--:|--:|
| 🥇 **B · HistGradientBoosting** | 1,918 | 25,4% |
| A · Ridge | 1,958 | 23,8% |
| Persistência (amanhã = hoje) | 2,570 | referência |

### 📌 Promoção: modelo mantido

| | MAE na mesma janela (°C) |
|:--|--:|
| Modelo vigente | 1,905 |
| Vencedor desta execução (B · HistGradientBoosting) | 1,918 |
| **Melhora** (o limiar é 2%) | **−0,7%** |

_Melhora de -0,7% sobre o vigente, abaixo do limiar de 2%._

### 🔮 Previsões do modelo vigente

| Dia | Previsto | Real | Erro |
|:--|--:|--:|--:|
| **16/12/2026** | **28,4 °C** | aguardando | |
| 09/12/2026 | 24,8 °C | 22,7 °C | +2,1 °C |
| 08/12/2026 | 24,4 °C | 27,3 °C | −2,9 °C |
| 07/12/2026 | 28,1 °C | 31,3 °C | −3,2 °C |

O valor real chega com uns 7 dias de atraso. No teste (últimos 30 dias) o vigente errou 1,84 °C em média, contra 2,74 °C da persistência.

### 🟢 Drift: sem alerta

| Sinal | Valor | Alarme acima de |
|:--|--:|--:|
| Maior PSI sazonal (`radiacao`) | 0,44 | 1,0 |
| Erro do último mês ÷ mesmas datas do ano anterior | 0,78 | 1,5 |

<details><summary>🔎 Rastreabilidade</summary>

- **Versão dos dados:** `dv-20261209-7f50409f` (6.187 dias, de 01/01/2010 a 09/12/2026)
- **Dado provisório:** de 10/12/2026 a 15/12/2026, da API de previsão do Open-Meteo, só na linha da previsão (`evidencias/ciclos/20261216-050454/provisorio.csv`)
- **Janelas:** treino de 07/01/2010 a 08/11/2025 · validação de 09/11/2025 a 08/11/2026 · teste de 09/11/2026 a 08/12/2026
- **Runs no MLflow:** votação `8827470d` · A `a7188483` · B `3a5aef98` · decisão `ee76a9e1` · previsões `7d2002ba` · monitoramento `6d215e28`
- **Evidências:** [`evidencias/ciclos/20261216-050454/`](https://github.com/zanelladev/n3-mlops-temperatura-jaragua/tree/main/evidencias/ciclos/20261216-050454/)

</details>

<sub>Execução agendada de 16/12/2026 às 02:04 (horário de Brasília) · identificador `20261216-050454`</sub>

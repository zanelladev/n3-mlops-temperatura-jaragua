# 🌡️ Máxima prevista para 17/12/2026: 27,6 °C

📌 **Modelo vigente mantido** · 🟢 **Sem alerta de drift** · 1 dia novo no ERA5 (10/12/2026)

Previsão feita com os dados até 16/12/2026: ERA5 até 10/12/2026 e, depois, dado provisório da API de previsão do Open-Meteo.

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

### 🏁 Competição A × B: erro médio na validação, de 10/11/2025 a 09/11/2026

| Modelo | MAE (°C) | Erra menos que a persistência |
|:--|--:|--:|
| 🥇 **B · HistGradientBoosting** | 1,913 | 25,4% |
| A · Ridge | 1,954 | 23,9% |
| Persistência (amanhã = hoje) | 2,566 | referência |

### 📌 Promoção: modelo mantido

| | MAE na mesma janela (°C) |
|:--|--:|
| Modelo vigente | 1,903 |
| Vencedor desta execução (B · HistGradientBoosting) | 1,913 |
| **Melhora** (o limiar é 2%) | **−0,6%** |

_Melhora de -0,6% sobre o vigente, abaixo do limiar de 2%._

### 🔮 Previsões do modelo vigente

| Dia | Previsto | Real | Erro |
|:--|--:|--:|--:|
| **17/12/2026** | **27,6 °C** | aguardando | |
| 09/12/2026 | 24,8 °C | 22,7 °C | +2,1 °C |
| 08/12/2026 | 24,4 °C | 27,3 °C | −2,9 °C |
| 07/12/2026 | 28,1 °C | 31,3 °C | −3,2 °C |

O valor real chega com uns 7 dias de atraso. No teste (últimos 30 dias) o vigente errou 2,01 °C em média, contra 3,02 °C da persistência.

### 🟢 Drift: sem alerta

| Sinal | Valor | Alarme acima de |
|:--|--:|--:|
| Maior PSI sazonal (`tmin`) | 0,53 | 1,0 |
| Erro do último mês ÷ mesmas datas do ano anterior | 0,86 | 1,5 |

<details><summary>🔎 Rastreabilidade</summary>

- **Versão dos dados:** `dv-20261210-cf22ec5f` (6.188 dias, de 01/01/2010 a 10/12/2026)
- **Dado provisório:** de 11/12/2026 a 16/12/2026, da API de previsão do Open-Meteo, só na linha da previsão (`evidencias/ciclos/20261217-171535/provisorio.csv`)
- **Janelas:** treino de 07/01/2010 a 09/11/2025 · validação de 10/11/2025 a 09/11/2026 · teste de 10/11/2026 a 09/12/2026
- **Runs no MLflow:** votação `8f07ce27` · A `8b545179` · B `f81c8432` · decisão `c0d9d1a7` · previsões `e982957a` · monitoramento `64181245`
- **Evidências:** [`evidencias/ciclos/20261217-171535/`](https://github.com/zanelladev/n3-mlops-temperatura-jaragua/tree/main/evidencias/ciclos/20261217-171535/)

</details>

<sub>Execução agendada de 17/12/2026 às 14:15 (horário de Brasília) · identificador `20261217-171535`</sub>

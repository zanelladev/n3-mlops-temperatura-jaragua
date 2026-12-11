# 🌡️ Máxima prevista para 11/12/2026: 30,1 °C

📌 **Modelo vigente mantido** · 🟢 **Sem alerta de drift** · 1 dia novo no ERA5 (04/12/2026)

Previsão feita com os dados até 10/12/2026: ERA5 até 04/12/2026 e, depois, dado provisório da API de previsão do Open-Meteo.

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

### 🏁 Competição A × B: erro médio na validação, de 04/11/2025 a 03/11/2026

| Modelo | MAE (°C) | Erra menos que a persistência |
|:--|--:|--:|
| 🥇 **B · HistGradientBoosting** | 1,928 | 26,0% |
| A · Ridge | 1,976 | 24,2% |
| Persistência (amanhã = hoje) | 2,605 | referência |

### 📌 Promoção: modelo mantido

| | MAE na mesma janela (°C) |
|:--|--:|
| Modelo vigente | 1,926 |
| Vencedor desta execução (B · HistGradientBoosting) | 1,928 |
| **Melhora** (o limiar é 2%) | **−0,1%** |

_Melhora de -0,1% sobre o vigente, abaixo do limiar de 2%._

### 🔮 Previsões do modelo vigente

| Dia | Previsto | Real | Erro |
|:--|--:|--:|--:|
| **11/12/2026** | **30,1 °C** | aguardando | |
| 04/12/2026 | 24,7 °C | 20,9 °C | +3,8 °C |
| 03/12/2026 | 23,8 °C | 21,3 °C | +2,5 °C |
| 02/12/2026 | 29,1 °C | 30,5 °C | −1,4 °C |

O valor real chega com uns 7 dias de atraso. No teste (últimos 30 dias) o vigente errou 1,72 °C em média, contra 2,65 °C da persistência.

### 🟢 Drift: sem alerta

| Sinal | Valor | Alarme acima de |
|:--|--:|--:|
| Maior PSI sazonal (`radiacao`) | 0,71 | 1,0 |
| Erro do último mês ÷ mesmas datas do ano anterior | 0,67 | 1,5 |

<details><summary>🔎 Rastreabilidade</summary>

- **Versão dos dados:** `dv-20261204-e974e6cb` (6.182 dias, de 01/01/2010 a 04/12/2026)
- **Dado provisório:** de 05/12/2026 a 10/12/2026, da API de previsão do Open-Meteo, só na linha da previsão (`evidencias/ciclos/20261211-042853/provisorio.csv`)
- **Janelas:** treino de 07/01/2010 a 03/11/2025 · validação de 04/11/2025 a 03/11/2026 · teste de 04/11/2026 a 03/12/2026
- **Runs no MLflow:** votação `1aef4105` · A `7e45d387` · B `eb963b67` · decisão `1b40f566` · previsões `f898201a` · monitoramento `27e0ca80`
- **Evidências:** [`evidencias/ciclos/20261211-042853/`](https://github.com/zanelladev/n3-mlops-temperatura-jaragua/tree/main/evidencias/ciclos/20261211-042853/)

</details>

<sub>Execução agendada de 11/12/2026 às 01:28 (horário de Brasília) · identificador `20261211-042853`</sub>

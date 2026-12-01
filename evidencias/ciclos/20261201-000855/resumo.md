# 🌡️ Máxima prevista para 30/11/2026: 24,3 °C

📌 **Modelo vigente mantido** · 🟢 **Sem alerta de drift** · 1 dia novo no ERA5 (23/11/2026)

Previsão feita com os dados até 29/11/2026: ERA5 até 23/11/2026 e, depois, dado provisório da API de previsão do Open-Meteo.

### 🗳️ Votação: 26 candidatas, 8 eleitas
Cada método vota nas suas 10 melhores olhando só o treino, e entra quem tiver pelo menos 2 votos.

| Feature | SelectKBest | Random Forest | RFE | Votos |
|:--|:-:|:-:|:-:|:-:|
| `tmed` | ● | ● | ● | 3 |
| `dia_ano_cos` | ● | ● | ● | 3 |
| `tmin` | ● | ● | ● | 3 |
| `radiacao` | ● | ● | ● | 3 |
| `vento_dir_cos` |  | ● | ● | 2 |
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
| `tmax_media3` | ● |  |  | 1 |
| `chuva` |  | ● |  | 1 |
| `nuvens` |  |  | ● | 1 |
| `vento_dir_sin` |  | ● |  | 1 |
| `tmax_lag1` | ● |  |  | 1 |
| `umidade` |  |  | ● | 1 |
| `tmax_lag2` |  |  |  | 0 |
| `dia_ano_sin` |  |  |  | 0 |
| `tmax_lag3` |  |  |  | 0 |
| `tmax_delta` |  |  |  | 0 |
| `vento_med` |  |  |  | 0 |
| `chuva_3d` |  |  |  | 0 |
| `vento_max` |  |  |  | 0 |
| `umidade_delta` |  |  |  | 0 |

</details>

### 🏁 Competição A × B: erro médio na validação, de 24/10/2025 a 23/10/2026

| Modelo | MAE (°C) | Erra menos que a persistência |
|:--|--:|--:|
| 🥇 **B · HistGradientBoosting** | 1,920 | 26,3% |
| A · Ridge | 1,958 | 24,9% |
| Persistência (amanhã = hoje) | 2,606 | referência |

### 📌 Promoção: modelo mantido

| | MAE na mesma janela (°C) |
|:--|--:|
| Modelo vigente | 1,922 |
| Vencedor desta execução (B · HistGradientBoosting) | 1,920 |
| **Melhora** (o limiar é 2%) | **0,1%** |

_Melhora de 0,1% sobre o vigente, abaixo do limiar de 2%._

### 🔮 Previsões do modelo vigente

| Dia | Previsto | Real | Erro |
|:--|--:|--:|--:|
| **30/11/2026** | **24,3 °C** | aguardando | |
| 23/11/2026 | 26,3 °C | 25,0 °C | +1,3 °C |
| 22/11/2026 | 24,4 °C | 26,7 °C | −2,3 °C |
| 21/11/2026 | 26,4 °C | 30,9 °C | −4,5 °C |

O valor real chega com uns 7 dias de atraso. No teste (últimos 30 dias) o vigente errou 1,75 °C em média, contra 2,28 °C da persistência.

### 🟢 Drift: sem alerta

| Sinal | Valor | Alarme acima de |
|:--|--:|--:|
| Maior PSI sazonal (`radiacao`) | 0,29 | 1,0 |
| Erro do último mês ÷ mesmas datas do ano anterior | 0,68 | 1,5 |

<details><summary>🔎 Rastreabilidade</summary>

- **Versão dos dados:** `dv-20261123-1bec78a5` (6.171 dias, de 01/01/2010 a 23/11/2026)
- **Dado provisório:** de 24/11/2026 a 29/11/2026, da API de previsão do Open-Meteo, só na linha da previsão (`evidencias/ciclos/20261201-000855/provisorio.csv`)
- **Janelas:** treino de 07/01/2010 a 23/10/2025 · validação de 24/10/2025 a 23/10/2026 · teste de 24/10/2026 a 22/11/2026
- **Runs no MLflow:** votação `2d5ecd21` · A `ea2e643f` · B `70926295` · decisão `812308c6` · previsões `8a4d84a1` · monitoramento `9c3cccef`
- **Evidências:** [`evidencias/ciclos/20261201-000855/`](https://github.com/zanelladev/n3-mlops-temperatura-jaragua/tree/main/evidencias/ciclos/20261201-000855/)

</details>

<sub>Execução agendada de 30/11/2026 às 21:08 (horário de Brasília) · identificador `20261201-000855`</sub>

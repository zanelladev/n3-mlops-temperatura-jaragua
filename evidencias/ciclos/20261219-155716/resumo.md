# 🌡️ Máxima prevista para 19/12/2026: 28,0 °C

📌 **Modelo vigente mantido** · 🟢 **Sem alerta de drift** · 1 dia novo no ERA5 (12/12/2026)

Previsão feita com os dados até 18/12/2026: ERA5 até 12/12/2026 e, depois, dado provisório da API de previsão do Open-Meteo.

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

### 🏁 Competição A × B: erro médio na validação, de 12/11/2025 a 11/11/2026

| Modelo | MAE (°C) | Erra menos que a persistência |
|:--|--:|--:|
| 🥇 **B · HistGradientBoosting** | 1,894 | 26,5% |
| A · Ridge | 1,949 | 24,3% |
| Persistência (amanhã = hoje) | 2,575 | referência |

### 📌 Promoção: modelo mantido

| | MAE na mesma janela (°C) |
|:--|--:|
| Modelo vigente | 1,904 |
| Vencedor desta execução (B · HistGradientBoosting) | 1,894 |
| **Melhora** (o limiar é 2%) | **0,5%** |

_Melhora de 0,5% sobre o vigente, abaixo do limiar de 2%._

### 🔮 Previsões do modelo vigente

| Dia | Previsto | Real | Erro |
|:--|--:|--:|--:|
| **19/12/2026** | **28,0 °C** | aguardando | |
| 12/12/2026 | 28,8 °C | 22,0 °C | +6,8 °C |
| 11/12/2026 | 30,1 °C | 28,2 °C | +1,9 °C |
| 09/12/2026 | 24,8 °C | 22,7 °C | +2,1 °C |

O valor real chega com uns 7 dias de atraso. No teste (últimos 30 dias) o vigente errou 2,21 °C em média, contra 3,21 °C da persistência.

### 🟢 Drift: sem alerta

| Sinal | Valor | Alarme acima de |
|:--|--:|--:|
| Maior PSI sazonal (`tmin`) | 0,50 | 1,0 |
| Erro do último mês ÷ mesmas datas do ano anterior | 0,89 | 1,5 |

<details><summary>🔎 Rastreabilidade</summary>

- **Versão dos dados:** `dv-20261212-0732ad2d` (6.190 dias, de 01/01/2010 a 12/12/2026)
- **Dado provisório:** de 13/12/2026 a 18/12/2026, da API de previsão do Open-Meteo, só na linha da previsão (`evidencias/ciclos/20261219-155716/provisorio.csv`)
- **Janelas:** treino de 07/01/2010 a 11/11/2025 · validação de 12/11/2025 a 11/11/2026 · teste de 12/11/2026 a 11/12/2026
- **Runs no MLflow:** votação `49c2c2e4` · A `be0f4884` · B `2efaaa98` · decisão `3cb0e3e0` · previsões `1351088f` · monitoramento `3db9f90f`
- **Evidências:** [`evidencias/ciclos/20261219-155716/`](https://github.com/zanelladev/n3-mlops-temperatura-jaragua/tree/main/evidencias/ciclos/20261219-155716/)

</details>

<sub>Execução agendada de 19/12/2026 às 12:57 (horário de Brasília) · identificador `20261219-155716`</sub>

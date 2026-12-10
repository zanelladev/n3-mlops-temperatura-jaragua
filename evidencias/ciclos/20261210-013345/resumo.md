# 🌡️ Máxima prevista para 09/12/2026: 24,8 °C

📌 **Modelo vigente mantido** · 🟢 **Sem alerta de drift** · 2 dias novos no ERA5 (02/12/2026 a 03/12/2026)

Previsão feita com os dados até 08/12/2026: ERA5 até 03/12/2026 e, depois, dado provisório da API de previsão do Open-Meteo.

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

### 🏁 Competição A × B: erro médio na validação, de 03/11/2025 a 02/11/2026

| Modelo | MAE (°C) | Erra menos que a persistência |
|:--|--:|--:|
| 🥇 **B · HistGradientBoosting** | 1,935 | 25,4% |
| A · Ridge | 1,971 | 24,0% |
| Persistência (amanhã = hoje) | 2,593 | referência |

### 📌 Promoção: modelo mantido

| | MAE na mesma janela (°C) |
|:--|--:|
| Modelo vigente | 1,923 |
| Vencedor desta execução (B · HistGradientBoosting) | 1,935 |
| **Melhora** (o limiar é 2%) | **−0,6%** |

_Melhora de -0,6% sobre o vigente, abaixo do limiar de 2%._

### 🔮 Previsões do modelo vigente

| Dia | Previsto | Real | Erro |
|:--|--:|--:|--:|
| **09/12/2026** | **24,8 °C** | aguardando | |
| 03/12/2026 | 23,8 °C | 21,3 °C | +2,5 °C |
| 02/12/2026 | 29,1 °C | 30,5 °C | −1,4 °C |
| 30/11/2026 | 24,3 °C | 24,7 °C | −0,4 °C |

O valor real chega com uns 7 dias de atraso. No teste (últimos 30 dias) o vigente errou 1,75 °C em média, contra 2,81 °C da persistência.

### 🟢 Drift: sem alerta

| Sinal | Valor | Alarme acima de |
|:--|--:|--:|
| Maior PSI sazonal (`radiacao`) | 0,71 | 1,0 |
| Erro do último mês ÷ mesmas datas do ano anterior | 0,68 | 1,5 |

<details><summary>🔎 Rastreabilidade</summary>

- **Versão dos dados:** `dv-20261203-276bd18a` (6.181 dias, de 01/01/2010 a 03/12/2026)
- **Dado provisório:** de 04/12/2026 a 08/12/2026, da API de previsão do Open-Meteo, só na linha da previsão (`evidencias/ciclos/20261210-013345/provisorio.csv`)
- **Janelas:** treino de 07/01/2010 a 02/11/2025 · validação de 03/11/2025 a 02/11/2026 · teste de 03/11/2026 a 02/12/2026
- **Runs no MLflow:** votação `b670cf5e` · A `93699914` · B `322da90c` · decisão `6387d53a` · previsões `ba9dbea8` · monitoramento `d3e29949`
- **Evidências:** [`evidencias/ciclos/20261210-013345/`](https://github.com/zanelladev/n3-mlops-temperatura-jaragua/tree/main/evidencias/ciclos/20261210-013345/)

</details>

<sub>Execução agendada de 09/12/2026 às 22:33 (horário de Brasília) · identificador `20261210-013345`</sub>

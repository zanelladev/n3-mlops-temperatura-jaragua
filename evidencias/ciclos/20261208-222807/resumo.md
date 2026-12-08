# 🌡️ Máxima prevista para 08/12/2026: 24,4 °C

📌 **Modelo vigente mantido** · 🟢 **Sem alerta de drift** · 1 dia novo no ERA5 (01/12/2026)

Previsão feita com os dados até 07/12/2026: ERA5 até 01/12/2026 e, depois, dado provisório da API de previsão do Open-Meteo.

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

### 🏁 Competição A × B: erro médio na validação, de 01/11/2025 a 31/10/2026

| Modelo | MAE (°C) | Erra menos que a persistência |
|:--|--:|--:|
| 🥇 **B · HistGradientBoosting** | 1,933 | 25,5% |
| A · Ridge | 1,976 | 23,8% |
| Persistência (amanhã = hoje) | 2,593 | referência |

### 📌 Promoção: modelo mantido

| | MAE na mesma janela (°C) |
|:--|--:|
| Modelo vigente | 1,930 |
| Vencedor desta execução (B · HistGradientBoosting) | 1,933 |
| **Melhora** (o limiar é 2%) | **−0,2%** |

_Melhora de -0,2% sobre o vigente, abaixo do limiar de 2%._

### 🔮 Previsões do modelo vigente

| Dia | Previsto | Real | Erro |
|:--|--:|--:|--:|
| **08/12/2026** | **24,4 °C** | aguardando | |
| 30/11/2026 | 24,3 °C | 24,7 °C | −0,4 °C |
| 29/11/2026 | 25,4 °C | 22,0 °C | +3,4 °C |
| 28/11/2026 | 26,5 °C | 19,6 °C | +6,9 °C |

O valor real chega com uns 7 dias de atraso. No teste (últimos 30 dias) o vigente errou 1,68 °C em média, contra 2,54 °C da persistência.

### 🟢 Drift: sem alerta

| Sinal | Valor | Alarme acima de |
|:--|--:|--:|
| Maior PSI sazonal (`radiacao`) | 0,65 | 1,0 |
| Erro do último mês ÷ mesmas datas do ano anterior | 0,66 | 1,5 |

<details><summary>🔎 Rastreabilidade</summary>

- **Versão dos dados:** `dv-20261201-9328c844` (6.179 dias, de 01/01/2010 a 01/12/2026)
- **Dado provisório:** de 02/12/2026 a 07/12/2026, da API de previsão do Open-Meteo, só na linha da previsão (`evidencias/ciclos/20261208-222807/provisorio.csv`)
- **Janelas:** treino de 07/01/2010 a 31/10/2025 · validação de 01/11/2025 a 31/10/2026 · teste de 01/11/2026 a 30/11/2026
- **Runs no MLflow:** votação `779e4fc6` · A `595fec25` · B `1c47666f` · decisão `fb0c44c6` · previsões `c51ba294` · monitoramento `88299199`
- **Evidências:** [`evidencias/ciclos/20261208-222807/`](https://github.com/zanelladev/n3-mlops-temperatura-jaragua/tree/main/evidencias/ciclos/20261208-222807/)

</details>

<sub>Execução agendada de 08/12/2026 às 19:28 (horário de Brasília) · identificador `20261208-222807`</sub>

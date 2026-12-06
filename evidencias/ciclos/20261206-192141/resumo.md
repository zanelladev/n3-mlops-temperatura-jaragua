# 🌡️ Máxima prevista para 06/12/2026: 27,1 °C

📌 **Modelo vigente mantido** · 🟢 **Sem alerta de drift** · 1 dia novo no ERA5 (29/11/2026)

Previsão feita com os dados até 05/12/2026: ERA5 até 29/11/2026 e, depois, dado provisório da API de previsão do Open-Meteo.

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

### 🏁 Competição A × B: erro médio na validação, de 30/10/2025 a 29/10/2026

| Modelo | MAE (°C) | Erra menos que a persistência |
|:--|--:|--:|
| 🥇 **B · HistGradientBoosting** | 1,924 | 26,0% |
| A · Ridge | 1,976 | 24,0% |
| Persistência (amanhã = hoje) | 2,600 | referência |

### 📌 Promoção: modelo mantido

| | MAE na mesma janela (°C) |
|:--|--:|
| Modelo vigente | 1,929 |
| Vencedor desta execução (B · HistGradientBoosting) | 1,924 |
| **Melhora** (o limiar é 2%) | **0,2%** |

_Melhora de 0,2% sobre o vigente, abaixo do limiar de 2%._

### 🔮 Previsões do modelo vigente

| Dia | Previsto | Real | Erro |
|:--|--:|--:|--:|
| **06/12/2026** | **27,1 °C** | aguardando | |
| 29/11/2026 | 25,4 °C | 22,0 °C | +3,4 °C |
| 28/11/2026 | 26,5 °C | 19,6 °C | +6,9 °C |
| 27/11/2026 | 24,9 °C | 23,6 °C | +1,3 °C |

O valor real chega com uns 7 dias de atraso. No teste (últimos 30 dias) o vigente errou 1,75 °C em média, contra 2,53 °C da persistência.

### 🟢 Drift: sem alerta

| Sinal | Valor | Alarme acima de |
|:--|--:|--:|
| Maior PSI sazonal (`radiacao`) | 0,72 | 1,0 |
| Erro do último mês ÷ mesmas datas do ano anterior | 0,71 | 1,5 |

<details><summary>🔎 Rastreabilidade</summary>

- **Versão dos dados:** `dv-20261129-0a43f3c7` (6.177 dias, de 01/01/2010 a 29/11/2026)
- **Dado provisório:** de 30/11/2026 a 05/12/2026, da API de previsão do Open-Meteo, só na linha da previsão (`evidencias/ciclos/20261206-192141/provisorio.csv`)
- **Janelas:** treino de 07/01/2010 a 29/10/2025 · validação de 30/10/2025 a 29/10/2026 · teste de 30/10/2026 a 28/11/2026
- **Runs no MLflow:** votação `681c8e79` · A `33b4eafe` · B `97adbf1e` · decisão `57f3d2ec` · previsões `6e683356` · monitoramento `12611fa5`
- **Evidências:** [`evidencias/ciclos/20261206-192141/`](https://github.com/zanelladev/n3-mlops-temperatura-jaragua/tree/main/evidencias/ciclos/20261206-192141/)

</details>

<sub>Execução agendada de 06/12/2026 às 16:21 (horário de Brasília) · identificador `20261206-192141`</sub>

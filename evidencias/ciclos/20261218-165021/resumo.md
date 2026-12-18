# 🌡️ Máxima prevista para 18/12/2026: 29,7 °C

📌 **Modelo vigente mantido** · 🟢 **Sem alerta de drift** · 1 dia novo no ERA5 (11/12/2026)

Previsão feita com os dados até 17/12/2026: ERA5 até 11/12/2026 e, depois, dado provisório da API de previsão do Open-Meteo.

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

### 🏁 Competição A × B: erro médio na validação, de 11/11/2025 a 10/11/2026

| Modelo | MAE (°C) | Erra menos que a persistência |
|:--|--:|--:|
| 🥇 **B · HistGradientBoosting** | 1,914 | 25,6% |
| A · Ridge | 1,951 | 24,2% |
| Persistência (amanhã = hoje) | 2,573 | referência |

### 📌 Promoção: modelo mantido

| | MAE na mesma janela (°C) |
|:--|--:|
| Modelo vigente | 1,905 |
| Vencedor desta execução (B · HistGradientBoosting) | 1,914 |
| **Melhora** (o limiar é 2%) | **−0,5%** |

_Melhora de -0,5% sobre o vigente, abaixo do limiar de 2%._

### 🔮 Previsões do modelo vigente

| Dia | Previsto | Real | Erro |
|:--|--:|--:|--:|
| **18/12/2026** | **29,7 °C** | aguardando | |
| 11/12/2026 | 30,1 °C | 28,2 °C | +1,9 °C |
| 09/12/2026 | 24,8 °C | 22,7 °C | +2,1 °C |
| 08/12/2026 | 24,4 °C | 27,3 °C | −2,9 °C |

O valor real chega com uns 7 dias de atraso. No teste (últimos 30 dias) o vigente errou 2,05 °C em média, contra 3,07 °C da persistência.

### 🟢 Drift: sem alerta

| Sinal | Valor | Alarme acima de |
|:--|--:|--:|
| Maior PSI sazonal (`tmin`) | 0,53 | 1,0 |
| Erro do último mês ÷ mesmas datas do ano anterior | 0,86 | 1,5 |

<details><summary>🔎 Rastreabilidade</summary>

- **Versão dos dados:** `dv-20261211-cd4050f6` (6.189 dias, de 01/01/2010 a 11/12/2026)
- **Dado provisório:** de 12/12/2026 a 17/12/2026, da API de previsão do Open-Meteo, só na linha da previsão (`evidencias/ciclos/20261218-165021/provisorio.csv`)
- **Janelas:** treino de 07/01/2010 a 10/11/2025 · validação de 11/11/2025 a 10/11/2026 · teste de 11/11/2026 a 10/12/2026
- **Runs no MLflow:** votação `75b77d3f` · A `9cda1236` · B `36673584` · decisão `7b6300ef` · previsões `15e0db54` · monitoramento `c79bbde5`
- **Evidências:** [`evidencias/ciclos/20261218-165021/`](https://github.com/zanelladev/n3-mlops-temperatura-jaragua/tree/main/evidencias/ciclos/20261218-165021/)

</details>

<sub>Execução agendada de 18/12/2026 às 13:50 (horário de Brasília) · identificador `20261218-165021`</sub>

# 🌡️ Máxima prevista para 21/12/2026: 29,5 °C

📌 **Modelo vigente mantido** · 🟢 **Sem alerta de drift** · 1 dia novo no ERA5 (14/12/2026)

Previsão feita com os dados até 20/12/2026: ERA5 até 14/12/2026 e, depois, dado provisório da API de previsão do Open-Meteo.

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

### 🏁 Competição A × B: erro médio na validação, de 14/11/2025 a 13/11/2026

| Modelo | MAE (°C) | Erra menos que a persistência |
|:--|--:|--:|
| 🥇 **B · HistGradientBoosting** | 1,903 | 25,9% |
| A · Ridge | 1,944 | 24,3% |
| Persistência (amanhã = hoje) | 2,569 | referência |

### 📌 Promoção: modelo mantido

| | MAE na mesma janela (°C) |
|:--|--:|
| Modelo vigente | 1,898 |
| Vencedor desta execução (B · HistGradientBoosting) | 1,903 |
| **Melhora** (o limiar é 2%) | **−0,3%** |

_Melhora de -0,3% sobre o vigente, abaixo do limiar de 2%._

### 🔮 Previsões do modelo vigente

| Dia | Previsto | Real | Erro |
|:--|--:|--:|--:|
| **21/12/2026** | **29,5 °C** | aguardando | |
| 13/12/2026 | 26,5 °C | 28,7 °C | −2,2 °C |
| 12/12/2026 | 28,8 °C | 22,0 °C | +6,8 °C |
| 11/12/2026 | 30,1 °C | 28,2 °C | +1,9 °C |

O valor real chega com uns 7 dias de atraso. No teste (últimos 30 dias) o vigente errou 2,33 °C em média, contra 3,48 °C da persistência.

### 🟢 Drift: sem alerta

| Sinal | Valor | Alarme acima de |
|:--|--:|--:|
| Maior PSI sazonal (`tmin`) | 0,51 | 1,0 |
| Erro do último mês ÷ mesmas datas do ano anterior | 0,97 | 1,5 |

<details><summary>🔎 Rastreabilidade</summary>

- **Versão dos dados:** `dv-20261214-00608264` (6.192 dias, de 01/01/2010 a 14/12/2026)
- **Dado provisório:** de 15/12/2026 a 20/12/2026, da API de previsão do Open-Meteo, só na linha da previsão (`evidencias/ciclos/20261221-201754/provisorio.csv`)
- **Janelas:** treino de 07/01/2010 a 13/11/2025 · validação de 14/11/2025 a 13/11/2026 · teste de 14/11/2026 a 13/12/2026
- **Runs no MLflow:** votação `a1bd3453` · A `66b7dec9` · B `a3f69215` · decisão `74fc8eb1` · previsões `8045a4c0` · monitoramento `b6d5e5d9`
- **Evidências:** [`evidencias/ciclos/20261221-201754/`](https://github.com/zanelladev/n3-mlops-temperatura-jaragua/tree/main/evidencias/ciclos/20261221-201754/)

</details>

<sub>Execução agendada de 21/12/2026 às 17:17 (horário de Brasília) · identificador `20261221-201754`</sub>

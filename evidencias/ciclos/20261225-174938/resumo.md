# 🌡️ Máxima prevista para 25/12/2026: 28,8 °C

📌 **Modelo vigente mantido** · 🟢 **Sem alerta de drift** · 1 dia novo no ERA5 (18/12/2026)

Previsão feita com os dados até 24/12/2026: ERA5 até 18/12/2026 e, depois, dado provisório da API de previsão do Open-Meteo.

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

### 🏁 Competição A × B: erro médio na validação, de 18/11/2025 a 17/11/2026

| Modelo | MAE (°C) | Erra menos que a persistência |
|:--|--:|--:|
| 🥇 **B · HistGradientBoosting** | 1,887 | 26,2% |
| A · Ridge | 1,928 | 24,6% |
| Persistência (amanhã = hoje) | 2,558 | referência |

### 📌 Promoção: modelo mantido

| | MAE na mesma janela (°C) |
|:--|--:|
| Modelo vigente | 1,880 |
| Vencedor desta execução (B · HistGradientBoosting) | 1,887 |
| **Melhora** (o limiar é 2%) | **−0,4%** |

_Melhora de -0,4% sobre o vigente, abaixo do limiar de 2%._

### 🔮 Previsões do modelo vigente

| Dia | Previsto | Real | Erro |
|:--|--:|--:|--:|
| **25/12/2026** | **28,8 °C** | aguardando | |
| 18/12/2026 | 29,7 °C | 30,0 °C | −0,3 °C |
| 17/12/2026 | 27,6 °C | 26,8 °C | +0,8 °C |
| 16/12/2026 | 28,4 °C | 26,6 °C | +1,8 °C |

O valor real chega com uns 7 dias de atraso. No teste (últimos 30 dias) o vigente errou 2,40 °C em média, contra 3,62 °C da persistência.

### 🟢 Drift: sem alerta

| Sinal | Valor | Alarme acima de |
|:--|--:|--:|
| Maior PSI sazonal (`tmin`) | 0,68 | 1,0 |
| Erro do último mês ÷ mesmas datas do ano anterior | 1,05 | 1,5 |

<details><summary>🔎 Rastreabilidade</summary>

- **Versão dos dados:** `dv-20261218-5f4f6cbe` (6.196 dias, de 01/01/2010 a 18/12/2026)
- **Dado provisório:** de 19/12/2026 a 24/12/2026, da API de previsão do Open-Meteo, só na linha da previsão (`evidencias/ciclos/20261225-174938/provisorio.csv`)
- **Janelas:** treino de 07/01/2010 a 17/11/2025 · validação de 18/11/2025 a 17/11/2026 · teste de 18/11/2026 a 17/12/2026
- **Runs no MLflow:** votação `1b23eb4e` · A `2e769ba1` · B `4c5fcd7c` · decisão `213a0da2` · previsões `07f39a39` · monitoramento `6196993f`
- **Evidências:** [`evidencias/ciclos/20261225-174938/`](https://github.com/zanelladev/n3-mlops-temperatura-jaragua/tree/main/evidencias/ciclos/20261225-174938/)

</details>

<sub>Execução agendada de 25/12/2026 às 14:49 (horário de Brasília) · identificador `20261225-174938`</sub>

# 🌡️ Máxima prevista para 30/12/2026: 29,6 °C

📌 **Modelo vigente mantido** · 🟢 **Sem alerta de drift** · 1 dia novo no ERA5 (23/12/2026)

Previsão feita com os dados até 29/12/2026: ERA5 até 23/12/2026 e, depois, dado provisório da API de previsão do Open-Meteo.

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

### 🏁 Competição A × B: erro médio na validação, de 23/11/2025 a 22/11/2026

| Modelo | MAE (°C) | Erra menos que a persistência |
|:--|--:|--:|
| 🥇 **B · HistGradientBoosting** | 1,847 | 27,1% |
| A · Ridge | 1,911 | 24,5% |
| Persistência (amanhã = hoje) | 2,532 | referência |

### 📌 Promoção: modelo mantido

| | MAE na mesma janela (°C) |
|:--|--:|
| Modelo vigente | 1,854 |
| Vencedor desta execução (B · HistGradientBoosting) | 1,847 |
| **Melhora** (o limiar é 2%) | **0,4%** |

_Melhora de 0,4% sobre o vigente, abaixo do limiar de 2%._

### 🔮 Previsões do modelo vigente

| Dia | Previsto | Real | Erro |
|:--|--:|--:|--:|
| **30/12/2026** | **29,6 °C** | aguardando | |
| 23/12/2026 | 29,2 °C | 36,4 °C | −7,2 °C |
| 22/12/2026 | 31,4 °C | 32,4 °C | −1,0 °C |
| 21/12/2026 | 29,5 °C | 30,8 °C | −1,3 °C |

O valor real chega com uns 7 dias de atraso. No teste (últimos 30 dias) o vigente errou 2,50 °C em média, contra 3,47 °C da persistência.

### 🟢 Drift: sem alerta

| Sinal | Valor | Alarme acima de |
|:--|--:|--:|
| Maior PSI sazonal (`vento_dir_cos`) | 0,53 | 1,0 |
| Erro do último mês ÷ mesmas datas do ano anterior | 1,25 | 1,5 |

<details><summary>🔎 Rastreabilidade</summary>

- **Versão dos dados:** `dv-20261223-bf094606` (6.201 dias, de 01/01/2010 a 23/12/2026)
- **Dado provisório:** de 24/12/2026 a 29/12/2026, da API de previsão do Open-Meteo, só na linha da previsão (`evidencias/ciclos/20261230-231524/provisorio.csv`)
- **Janelas:** treino de 07/01/2010 a 22/11/2025 · validação de 23/11/2025 a 22/11/2026 · teste de 23/11/2026 a 22/12/2026
- **Runs no MLflow:** votação `3fff7951` · A `8ce10364` · B `85d1673d` · decisão `9ea14bde` · previsões `9fc76b8b` · monitoramento `0db612ef`
- **Evidências:** [`evidencias/ciclos/20261230-231524/`](https://github.com/zanelladev/n3-mlops-temperatura-jaragua/tree/main/evidencias/ciclos/20261230-231524/)

</details>

<sub>Execução agendada de 30/12/2026 às 20:15 (horário de Brasília) · identificador `20261230-231524`</sub>

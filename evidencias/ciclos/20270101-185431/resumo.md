# 🌡️ Máxima prevista para 01/01/2027: 29,4 °C

📌 **Modelo vigente mantido** · 🟢 **Sem alerta de drift** · 1 dia novo no ERA5 (25/12/2026)

Previsão feita com os dados até 31/12/2026: ERA5 até 25/12/2026 e, depois, dado provisório da API de previsão do Open-Meteo.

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
| `umidade_delta` |  |  |  | 0 |
| `chuva_3d` |  |  |  | 0 |
| `vento_max` |  |  |  | 0 |

</details>

### 🏁 Competição A × B: erro médio na validação, de 25/11/2025 a 24/11/2026

| Modelo | MAE (°C) | Erra menos que a persistência |
|:--|--:|--:|
| 🥇 **B · HistGradientBoosting** | 1,847 | 26,9% |
| A · Ridge | 1,905 | 24,6% |
| Persistência (amanhã = hoje) | 2,527 | referência |

### 📌 Promoção: modelo mantido

| | MAE na mesma janela (°C) |
|:--|--:|
| Modelo vigente | 1,851 |
| Vencedor desta execução (B · HistGradientBoosting) | 1,847 |
| **Melhora** (o limiar é 2%) | **0,2%** |

_Melhora de 0,2% sobre o vigente, abaixo do limiar de 2%._

### 🔮 Previsões do modelo vigente

| Dia | Previsto | Real | Erro |
|:--|--:|--:|--:|
| **01/01/2027** | **29,4 °C** | aguardando | |
| 25/12/2026 | 28,8 °C | 33,7 °C | −4,9 °C |
| 24/12/2026 | 32,3 °C | 37,3 °C | −5,0 °C |
| 23/12/2026 | 29,2 °C | 36,4 °C | −7,2 °C |

O valor real chega com uns 7 dias de atraso. No teste (últimos 30 dias) o vigente errou 2,62 °C em média, contra 3,49 °C da persistência.

### 🟢 Drift: sem alerta

| Sinal | Valor | Alarme acima de |
|:--|--:|--:|
| Maior PSI sazonal (`vento_dir_cos`) | 0,54 | 1,0 |
| Erro do último mês ÷ mesmas datas do ano anterior | 1,34 | 1,5 |

<details><summary>🔎 Rastreabilidade</summary>

- **Versão dos dados:** `dv-20261225-53fc6a56` (6.203 dias, de 01/01/2010 a 25/12/2026)
- **Dado provisório:** de 26/12/2026 a 31/12/2026, da API de previsão do Open-Meteo, só na linha da previsão (`evidencias/ciclos/20270101-185431/provisorio.csv`)
- **Janelas:** treino de 07/01/2010 a 24/11/2025 · validação de 25/11/2025 a 24/11/2026 · teste de 25/11/2026 a 24/12/2026
- **Runs no MLflow:** votação `fb5b203f` · A `96218ab2` · B `0a6f5c65` · decisão `96b85add` · previsões `9c075f71` · monitoramento `627e37d2`
- **Evidências:** [`evidencias/ciclos/20270101-185431/`](https://github.com/zanelladev/n3-mlops-temperatura-jaragua/tree/main/evidencias/ciclos/20270101-185431/)

</details>

<sub>Execução agendada de 01/01/2027 às 15:54 (horário de Brasília) · identificador `20270101-185431`</sub>

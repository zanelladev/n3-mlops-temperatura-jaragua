# 🌡️ Máxima prevista para 03/12/2026: 23,8 °C

📌 **Modelo vigente mantido** · 🟢 **Sem alerta de drift** · 1 dia novo no ERA5 (26/11/2026)

Previsão feita com os dados até 02/12/2026: ERA5 até 26/11/2026 e, depois, dado provisório da API de previsão do Open-Meteo.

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

### 🏁 Competição A × B: erro médio na validação, de 27/10/2025 a 26/10/2026

| Modelo | MAE (°C) | Erra menos que a persistência |
|:--|--:|--:|
| 🥇 **B · HistGradientBoosting** | 1,925 | 25,6% |
| A · Ridge | 1,969 | 24,0% |
| Persistência (amanhã = hoje) | 2,589 | referência |

### 📌 Promoção: modelo mantido

| | MAE na mesma janela (°C) |
|:--|--:|
| Modelo vigente | 1,922 |
| Vencedor desta execução (B · HistGradientBoosting) | 1,925 |
| **Melhora** (o limiar é 2%) | **−0,2%** |

_Melhora de -0,2% sobre o vigente, abaixo do limiar de 2%._

### 🔮 Previsões do modelo vigente

| Dia | Previsto | Real | Erro |
|:--|--:|--:|--:|
| **03/12/2026** | **23,8 °C** | aguardando | |
| 26/11/2026 | 28,6 °C | 22,1 °C | +6,5 °C |
| 25/11/2026 | 26,5 °C | 27,6 °C | −1,1 °C |
| 24/11/2026 | 26,5 °C | 28,3 °C | −1,8 °C |

O valor real chega com uns 7 dias de atraso. No teste (últimos 30 dias) o vigente errou 1,74 °C em média, contra 2,52 °C da persistência.

### 🟢 Drift: sem alerta

| Sinal | Valor | Alarme acima de |
|:--|--:|--:|
| Maior PSI sazonal (`radiacao`) | 0,29 | 1,0 |
| Erro do último mês ÷ mesmas datas do ano anterior | 0,70 | 1,5 |

<details><summary>🔎 Rastreabilidade</summary>

- **Versão dos dados:** `dv-20261126-f4111a98` (6.174 dias, de 01/01/2010 a 26/11/2026)
- **Dado provisório:** de 27/11/2026 a 02/12/2026, da API de previsão do Open-Meteo, só na linha da previsão (`evidencias/ciclos/20261203-133336/provisorio.csv`)
- **Janelas:** treino de 07/01/2010 a 26/10/2025 · validação de 27/10/2025 a 26/10/2026 · teste de 27/10/2026 a 25/11/2026
- **Runs no MLflow:** votação `4abbbaae` · A `d6fe1088` · B `9bfc9e25` · decisão `0a6fbd7f` · previsões `fedaf8ba` · monitoramento `26b361c0`
- **Evidências:** [`evidencias/ciclos/20261203-133336/`](https://github.com/zanelladev/n3-mlops-temperatura-jaragua/tree/main/evidencias/ciclos/20261203-133336/)

</details>

<sub>Execução agendada de 03/12/2026 às 10:33 (horário de Brasília) · identificador `20261203-133336`</sub>

# 🌡️ Máxima prevista para 24/12/2026: 32,3 °C

📌 **Modelo vigente mantido** · 🟢 **Sem alerta de drift** · 1 dia novo no ERA5 (17/12/2026)

Previsão feita com os dados até 23/12/2026: ERA5 até 17/12/2026 e, depois, dado provisório da API de previsão do Open-Meteo.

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

### 🏁 Competição A × B: erro médio na validação, de 17/11/2025 a 16/11/2026

| Modelo | MAE (°C) | Erra menos que a persistência |
|:--|--:|--:|
| 🥇 **B · HistGradientBoosting** | 1,883 | 26,3% |
| A · Ridge | 1,930 | 24,4% |
| Persistência (amanhã = hoje) | 2,555 | referência |

### 📌 Promoção: modelo mantido

| | MAE na mesma janela (°C) |
|:--|--:|
| Modelo vigente | 1,885 |
| Vencedor desta execução (B · HistGradientBoosting) | 1,883 |
| **Melhora** (o limiar é 2%) | **0,1%** |

_Melhora de 0,1% sobre o vigente, abaixo do limiar de 2%._

### 🔮 Previsões do modelo vigente

| Dia | Previsto | Real | Erro |
|:--|--:|--:|--:|
| **24/12/2026** | **32,3 °C** | aguardando | |
| 17/12/2026 | 27,6 °C | 26,8 °C | +0,8 °C |
| 16/12/2026 | 28,4 °C | 26,6 °C | +1,8 °C |
| 15/12/2026 | 28,2 °C | 30,9 °C | −2,7 °C |

O valor real chega com uns 7 dias de atraso. No teste (últimos 30 dias) o vigente errou 2,39 °C em média, contra 3,57 °C da persistência.

### 🟢 Drift: sem alerta

| Sinal | Valor | Alarme acima de |
|:--|--:|--:|
| Maior PSI sazonal (`tmin`) | 0,70 | 1,0 |
| Erro do último mês ÷ mesmas datas do ano anterior | 1,03 | 1,5 |

<details><summary>🔎 Rastreabilidade</summary>

- **Versão dos dados:** `dv-20261217-1fd0712c` (6.195 dias, de 01/01/2010 a 17/12/2026)
- **Dado provisório:** de 18/12/2026 a 23/12/2026, da API de previsão do Open-Meteo, só na linha da previsão (`evidencias/ciclos/20261224-174819/provisorio.csv`)
- **Janelas:** treino de 07/01/2010 a 16/11/2025 · validação de 17/11/2025 a 16/11/2026 · teste de 17/11/2026 a 16/12/2026
- **Runs no MLflow:** votação `8c9051d7` · A `770f7307` · B `3f70cb05` · decisão `e5ad52eb` · previsões `f7f4cf65` · monitoramento `242395df`
- **Evidências:** [`evidencias/ciclos/20261224-174819/`](https://github.com/zanelladev/n3-mlops-temperatura-jaragua/tree/main/evidencias/ciclos/20261224-174819/)

</details>

<sub>Execução agendada de 24/12/2026 às 14:48 (horário de Brasília) · identificador `20261224-174819`</sub>

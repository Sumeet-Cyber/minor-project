# Model Evaluation (`models/evaluation.json`)

## Forecast Model (LSTM)

| Target         | Model MAE | Baseline MAE | Improvement over Baseline | Model RMSE |
| :------------- | :-------: | :----------: | ------------------------- | :--------: |
| `cpu_util_pct` |   5.07    |     6.22     | 18.5% better              |    7.15    |
| `mem_used_pct` |   1.45    |     1.89     | 23.3% better              |    1.96    |
| `net_rx_bytes` |  793.65   |    761.64    | -4.2% (worse)             |  1230.75   |
| `net_tx_bytes` |  632.35   |    813.62    | 22.3% better              |   908.22   |

## Anomaly Detection Model (Isolation Forest)

| Metric | Value |
| :--- | :---: |
| `test_anomaly_fraction` | 0.0324 |
| `test_fault_count` | 0 |


### Calculation of parameters of lstm:

| Layer                       | Calculation               | Parameters |
| --------------------------- | ------------------------- | ---------- |
| LSTM(64), input 16 features | 4 × (64 × (16 + 64) + 64) | 20,736     |
| LSTM(32), input 64          | 4 × (32 × (64 + 32) + 32) | 12,416     |
| Dense(80), input 32         | 32 × 80 + 80              | 2,640      |
| **Total**                   |                           | **35,792** |
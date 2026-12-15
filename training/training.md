# Coupled PINN Calibration: DHT11 to BME280 (`training.md`)
## 1. Objective & Model Formulation
This document summarizes the Physics-Informed Neural Network (PINN) workflow for calibrating coupled temperature and relative humidity measurements from a DHT11 sensor toward a BME280 sensor:

- **Inputs:** $(T_D, RH_D)$ (`dht11_temp_c`, `dht11_hum_pct`)
- **Outputs:** $(\widehat{T}_B, \widehat{RH}_B)$ (calibrated BME280 temperature in °C and relative humidity in %)
- **Model Architecture:** Compact MLP (`2 -> 32 -> 32 -> 2`, 1,218 parameters; ~4,872 bytes in `float32`, ~8,401 bytes in a PyTorch checkpoint) with `SiLU` activations and `100.0 * sigmoid(...)` bounding on $\widehat{RH}_B$ so humidity stays within $(0, 100)\%$.

## 2. Physics Constraint (Magnus Water Vapor Pressure)
Relative humidity relates to saturation vapor pressure $e_s(T)$ (hPa) and actual water vapor partial pressure $e$ (hPa) via the Magnus approximation:

$$e_s(T) = 6.112 \exp\left(\frac{17.67\,T}{T + 243.5}\right)$$

$$e = \frac{RH}{100}\,e_s(T)$$

Assuming both sensors sample air with approximately equal water vapor partial pressure ($e_D \approx e_B$), the training loss combines supervised data losses with a physics consistency term:

$$\mathcal{L} = \lambda_T \mathcal{L}_T + \lambda_H \mathcal{L}_H + \lambda_P \mathcal{L}_{\text{physics}}$$

where $\mathcal{L}_T$ and $\mathcal{L}_H$ are MSE losses against `bme280_temp_c` and `bme280_hum_pct`, and:

$$\mathcal{L}_{\text{physics}} = \frac{1}{N}\sum_{i=1}^{N} (e_{D,i} - e_{B,i})^2$$

## 3. Dataset & Training Pipeline
- **Dataset (`data.csv`):** 106 paired rows with no missing values (`timestamp_s`, `dht11_temp_c`, `dht11_hum_pct`, `bme280_temp_c`, `bme280_hum_pct`).
- **Preprocessing:** Inputs are fit on the training split using `StandardScaler` while keeping raw °C and % values for the Magnus physics loss.
- **Google Drive Persistence:** Mount Drive (`drive.mount("/content/drive")`) and save the checkpoint (`model_state_dict`, `scaler_mean`, `scaler_scale`) under `/content/drive/MyDrive/...` rather than relying solely on ephemeral `/content` storage.

## 4. Observed Validation Results & Diagnostics
From the initial validation run (`LAMBDA_T = 1.0`, `LAMBDA_H = 1.0`, `LAMBDA_P = 0.5`, `lr = 1e-2`, `1500` epochs):

| Metric | Raw DHT11 | PINN Calibrated | Change |
| :--- | :---: | :---: | :---: |
| Temperature MAE (°C) | 1.351 | 0.364 | -73.1% |
| Temperature RMSE (°C) | 1.418 | 0.427 | -69.9% |
| Humidity MAE (%) | 1.591 | 1.930 | +21.3% |
| Humidity RMSE (%) | 1.884 | 2.207 | +17.1% |

### Key Takeaways & Next Steps
1. **Temperature improved substantially**, while **humidity degraded slightly**—lowering $\widehat{T}_B$ raises $e_s(\widehat{T}_B)$, so enforcing $e_D \approx e_B$ can push $\widehat{RH}_B$ upward.
2. **Loss spikes** in the training/validation curves point to a high learning rate (`1e-2`) or steep gradients through the exponential term; try lowering the learning rate (e.g., `3e-3`), tuning `LAMBDA_P` (e.g., `0.05`–`0.1`) or `LAMBDA_H`, checkpointing the best validation loss, and evaluating with cross-validation given the 106-row dataset size.

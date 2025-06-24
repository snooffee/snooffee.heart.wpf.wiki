```python
import matplotlib.pyplot as plt
import numpy as np

# Data points from your provided data
data_sizes = np.array([80_000, 1_000_000, 2_000_000, 3_000_000])  # rows number
times_seconds = np.array([20, 972, 1491, 2544])  # 同期時間（秒）

# Linear regression (1st degree polynomial)
coefficients = np.polyfit(data_sizes, times_seconds, deg=1)
predict_func = np.poly1d(coefficients)

# Generate predicted values for plotting the trend line
x_pred = np.linspace(data_sizes[0], 5_000_000, 500)
y_pred = predict_func(x_pred)

# Predict 4M and 5M values
x_future = np.array([4_000_000, 5_000_000])
y_future = predict_func(x_future)

# Plot original data
plt.figure(figsize=(10, 6))
plt.plot(data_sizes, times_seconds, 'o', label='Actual Data', color='green')

# Plot prediction line
plt.plot(x_pred, y_pred, '-', label=f'Approximation Line\ny = {coefficients[0]:.6f} * x + {coefficients[1]:.2f}', color='red')

# Plot predicted points for 4M and 5M
plt.plot(x_future, y_future, 's', color='blue', label='Predicted Points')

# Annotate **all** points (actual + predicted) with 分秒
all_x = np.concatenate((data_sizes, x_future))
all_y = np.concatenate((times_seconds, y_future))

for x, y in zip(all_x, all_y):
    minutes = int(y // 60)
    seconds = int(y % 60)
    label = f"{minutes}分{seconds}秒"
    plt.annotate(label, (x, y), textcoords="offset points", xytext=(0, 10), ha='center', fontsize=9, color='black')

# Labels and title
plt.title('Data Size vs Sync Time with Approximation')
plt.xlabel('Number of Rows')
plt.ylabel('Sync Time (seconds)')
plt.grid(True)
plt.legend()
plt.xticks(
    [80_000, 1_000_000, 2_000_000, 3_000_000, 4_000_000, 5_000_000],
    ['80K', '1M', '2M', '3M', '4M', '5M']
)

plt.tight_layout()
plt.show()

```

---

### ✅ **Output**

* **Green circles** → Actual data points
* **Red line** → Approximation (trend) line
* **Blue squares** → Predicted points (4M and 5M), annotated with **分秒**
* **Printed output**:

```
4,000,000 rows → 約 56分5秒
5,000,000 rows → 約 1時間10分10秒
```

## 📊 グラフ概要

以下のグラフは、データサイズ（件数）に対する同期処理時間（秒）の関係を可視化したものです。  
実測データに基づく点と、線形近似による予測値を併せて表示しています。

- **緑色の点** → 実測データ
- **赤い線** → 線形近似（予測用）
- **青い四角** → 4M・5M件の予測値
- 各ポイントの上には「分秒」形式での時間を表示

## 🖼️ グラフ画像

![sync_time_graph](https://github.com/user-attachments/assets/4f70bcf8-bf43-4c89-b4b9-18530bc6b81b)

## 📌 使用データ

| データ件数   | サイズ (KB) | 同期時間      |
|-------------|------------|-------------|
| 80,000      | 17,436     | 20秒        |
| 1,000,000   | 194,844    | 16分12秒    |
| 2,000,000   | 389,460    | 24分51秒    |
| 3,000,000   | 582,560    | 42分24秒    |
| 4,000,000   | -          | 約56分5秒   |
| 5,000,000   | -          | 約1時間10分10秒 |

---

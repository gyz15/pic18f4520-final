# PIC18F4520 TinyML Handwritten Digit Recognition (LCD Integration)

在 8 位元微控制器 **PIC18F4520**（32 KB Flash、1.5 KB SRAM、無 FPU）上實作純整數 **INT8 量化多層感知器（MLP）**，整合 TFT LCD、Touch、七段顯示器及實體按鈕，完成 0–9 手寫數字辨識。

本版本延續原本 UART Demo 的 MLP 模型，將手寫輸入、影像前處理及神經網路推論整合至 PIC18F4520，使系統不需要依賴電腦即可完成辨識。

## 專案特色

- **極輕量模型架構**：`64 → 16 → 10` 全連接網路，輸入為 8×8 灰階影像（數值 `0–16`）。
- **零浮點推論**：權重以 `const int8_t` 存放於 Flash，推論使用整數乘加與位元右移（`L1_SHIFT = 7`）。
- **高量化保真度**：於 `scikit-learn digits` 測試集上，INT8 純整數推論正確率達 **98.22%**，與 FP32 模型測試結果一致。
- **LCD 觸控手寫**：使用 ILI9341 TFT LCD 與 XPT2046 Touch Controller 完成手寫輸入。
- **低記憶體影像儲存**：使用 64×64 的 1-bit Bitmap 記錄筆跡，僅需 512 Bytes SRAM。
- **影像前處理**：在 PIC18F4520 上完成 Bounding Box、裁切、置中及 Area Averaging。
- **多尺度辨識**：使用三種 Margin 進行 MLP 推論，根據輸出分數差距選擇辨識結果。
- **獨立運作**：透過實體按鈕執行辨識及清除，七段顯示器顯示辨識結果。
- **UART 除錯介面**：透過 PuTTY 顯示 8×8 灰階矩陣、辨識結果及系統狀態。

> 98.22% 為原始資料集測試正確率，並非實際 LCD 手寫辨識正確率。

## 目錄結構

```text
pic18f4520-final/
├── firmware/
│   ├── main.c              # 硬體控制與系統流程
│   ├── ink_map.c           # Bitmap 筆跡記錄
│   ├── ink_map.h           # Bitmap 函式宣告
│   ├── img_prep.c          # 影像前處理
│   ├── img_prep.h          # 影像前處理函式宣告
│   ├── mlp_run.c           # INT8 MLP 推論
│   ├── mlp_run.h           # MLP 函式宣告
│   └── weights.h           # INT8 權重與 Bias
├── pc_client/
│   ├── pc_demo.py          # 原始 Python Tkinter 手寫介面
│   └── requirements.txt    # Python 相依套件
├── training/
│   └── train_export.py     # 模型訓練與 INT8 量化
├── image.png               # 原始 UART Demo 接線圖
├── .gitignore
└── README.md
```

`pc_client` 與 `training` 保留原始版本的程式。

目前 LCD Integration 版本不使用 `pc_demo.py` 傳送影像，若需要執行原本的 UART Demo，請切換至 `master` 分支。

## 硬體規格

| 項目 | 規格 |
| :--- | :--- |
| MCU | PIC18F4520 |
| Clock | 8 MHz Internal Oscillator |
| Flash | 32 KB |
| SRAM | 1.5 KB |
| LCD | 2.4 吋 TFT LCD |
| LCD Controller | ILI9341 |
| LCD Resolution | 240 × 320 |
| Touch Controller | XPT2046 |
| SPI | Software SPI |
| UART | 9600 bps、8N1 |
| Seven Segment Display | 共陽極 |
| 紅色按鈕 | Predict |
| 黑色按鈕 | Clear |
| Programmer | PICkit 4 |

## 硬體接線（PIC18F4520 40-pin PDIP）

### 1. LCD 與 Touch

LCD 與 Touch 共用 SPI 訊號，透過不同的 CS 控制通訊。

| 外部裝置 | 裝置腳位 | PIC18F4520 腳位 |
| :--- | :--- | :--- |
| LCD | CS | Pin 19（RD0） |
| LCD | RESET | Pin 20（RD1） |
| LCD | DC | Pin 21（RD2） |
| LCD | SCK | Pin 18（RC3） |
| LCD | MOSI / SDI | Pin 24（RC5） |
| Touch | T_CS | Pin 22（RD3） |
| Touch | T_CLK | Pin 18（RC3） |
| Touch | T_DIN | Pin 24（RC5） |
| Touch | T_DO | Pin 23（RC4） |
| Touch | T_IRQ | Pin 33（RB0） |
| LCD / Touch | GND | GND |

PIC18F4520 使用 5V 邏輯，LCD 與 Touch 使用 3.3V 邏輯訊號。

目前 PIC 輸出至 LCD / Touch 的訊號使用 1 kΩ 與 2 kΩ 電阻分壓，Touch 回傳訊號使用 HCT245 進行電位轉換。

實際供電電壓需依 LCD 模組規格確認，不能將 5V 邏輯訊號直接接入不支援 5V 的訊號腳位。

### 2. 實體按鈕

| 按鈕 | PIC18F4520 腳位 | 功能 |
| :--- | :--- | :--- |
| 黑色按鈕 | Pin 34（RB1） | Clear |
| 紅色按鈕 | Pin 35（RB2） | Predict |

按鈕使用 PORTB Internal Pull-up，按下時接地（Active Low），透過 Polling 及 20 ms Debounce 偵測按鈕狀態。

### 3. 七段顯示器

使用共陽極七段顯示器，輸出 Low 時點亮對應 Segment。

| Segment | PIC18F4520 腳位 |
| :--- | :--- |
| a | Pin 27（RD4） |
| b | Pin 28（RD5） |
| c | Pin 29（RD6） |
| d | Pin 30（RD7） |
| e | Pin 36（RB3） |
| f | Pin 37（RB4） |
| g | Pin 38（RB5） |

各 Segment 應串接適當的限流電阻。

### 4. USB-to-TTL

| 裝置腳位 | PIC18F4520 腳位 | 說明 |
| :--- | :--- | :--- |
| RXD | Pin 25（RC6 / TX） | 接收 PIC 輸出 |
| TXD | Pin 26（RC7 / RX） | UART 接收腳位，目前辨識流程未使用 |
| GND | Pin 12 / 31（VSS） | 共地 |

### 5. PICkit 4

| PICkit 4 腳位 | PIC18F4520 腳位 |
| :--- | :--- |
| Pin 1（MCLR / VPP） | Pin 1（MCLR / VPP） |
| Pin 2（VDD） | Pin 11 / 32（VDD） |
| Pin 3（VSS） | Pin 12 / 31（VSS） |
| Pin 4（PGD） | Pin 40（RB7） |
| Pin 5（PGC） | Pin 39（RB6） |

> **供電提醒**：PICkit 4 與 USB-to-TTL 若皆具備 5V 供電功能，應擇一供電，所有裝置需共地。

## 系統架構

```mermaid
flowchart TD
    A[Touch Input] --> B[LCD Drawing]
    B --> C[64x64 Bitmap]
    C --> D[Bounding Box]
    D --> E[Crop and Center]
    E --> F1[Margin 1/8]
    E --> F2[Margin 1/16]
    E --> F3[No Margin]
    F1 --> G[8x8 Grayscale]
    F2 --> G
    F3 --> G
    G --> H[Rotate 180]
    H --> I[INT8 MLP]
    I --> J[Score and Gap]
    J --> K[Select Maximum Gap]
    K --> L[Seven Segment Display]
    K --> M[UART / PuTTY]
```

## 影像前處理（Image Preprocessing）

### 1. Bitmap

LCD 解析度為 240×320，若直接儲存完整影像，將超過 PIC18F4520 的 SRAM 容量。

因此將手寫筆跡同步記錄至 64×64 的 1-bit Bitmap。

```text
64 × 64 = 4096 bits
4096 / 8 = 512 Bytes
```

- `0`：背景
- `1`：筆跡

LCD 使用 5×5 筆刷，透過 Bresenham Algorithm 連接觸控座標，減少快速移動觸控筆時的筆跡中斷。

清除畫面時只清除曾經繪製的區域（Dirty Rectangle），縮短 LCD 清除時間。

### 2. Bounding Box

掃描 Bitmap，找出筆跡的最小外接矩形：

- X min
- X max
- Y min
- Y max

根據 Bounding Box 的寬度與高度，建立正方形裁切範圍，保留原始數字長寬比例。

### 3. Margin

目前使用三種留白比例：

| Mode | Margin |
| :--- | :--- |
| 0 | 最長邊的 1/8 |
| 1 | 最長邊的 1/16 |
| 2 | No Margin |

No Margin 代表不額外增加留白，仍可能因正方形裁切及邊長對齊而保留部分空白。

### 4. Area Averaging

將裁切後的影像分為 8×8 個區域，根據各區域內的筆跡像素比例計算灰階值。

```text
Grayscale = Ink Pixels / Total Pixels × 16
```

實際程式使用整數運算。

輸出影像包含 64 個像素，每個像素的灰階範圍為 `0–16`。

### 5. Rotate 180

目前將 8×8 影像旋轉 180° 後再輸入 MLP。

此設定為先前影像方向測試後採用的版本。

目前未使用灰階正規化、影像膨脹或筆跡空隙修補。

## 神經網路模型（MLP）

目前沿用原始版本訓練完成的模型。

| 項目 | 規格 |
| :--- | :--- |
| Dataset | scikit-learn digits |
| Dataset Size | 1797 |
| Test Samples | 450 |
| Input Layer | 64 neurons |
| Hidden Layer | 16 neurons |
| Output Layer | 10 neurons |
| Activation Function | ReLU |
| Quantization | INT8 |
| L1_SHIFT | 7 |
| FP32 Test Accuracy | 98.22% |
| INT8 Test Accuracy | 98.22% |

### 模型架構

```text
8x8 Grayscale Image
        |
        v
Input Layer (64)
        |
        v
Hidden Layer (16)
        |
       ReLU
        |
        v
Output Layer (10)
        |
        v
Prediction (0-9)
```

模型使用 INT8 權重及整數乘加運算，輸出 0–9 各數字的 Score，並找出分數最高的數字。

## 多尺度辨識（Multi-scale Inference）

不同手寫數字在不同 Margin 下可能有不同的辨識結果，因此目前不固定使用單一 Margin。

每次按下 Predict 按鈕時，使用同一張 Bitmap 分別執行：

```c
Img_PrepareMargin(img, 8);
Img_PrepareMargin(img, 16);
Img_PrepareMargin(img, 0);
```

以上為三種模式的呼叫方式示意，實際程式會逐次進行影像旋轉及 MLP 推論。

每次推論取得 10 個 Score，計算第一名與第二名的分差：

```text
Gap = Best Score - Second Score
```

最後選擇 Gap 最大的模式，將該模式的辨識結果顯示於七段顯示器，並透過 UART 輸出對應的 8×8 影像。

Gap 為 MLP 原始輸出分數的差距，並非辨識機率。

目前此方法在初步手寫測試中有改善辨識效果，但尚未進行大量樣本的正式正確率統計。

## 實驗結果

### 1. 影像方向

曾測試以下影像轉換：

- Original
- Flip X
- Flip Y
- Rotate 90
- Rotate 180
- Rotate 270
- Transpose
- Anti-transpose

目前保留 Rotate 180。

### 2. 灰階正規化（Normalization）

曾嘗試將影像最大灰階值等比例放大至 16。

| Mode | Correct | Accuracy |
| :--- | :---: | :---: |
| Original | 8/10 | 80% |
| Normalized | 7/10 | 70% |

灰階正規化未改善本輪辨識結果，因此目前已取消。

### 3. Margin 比較

| 手寫數字 | Margin 1/8 | Margin 1/16 | No Margin |
| :---: | :---: | :---: | :---: |
| 0 | 4 | 0 | 0 |
| 1 | 1 | 1 | 3 |
| 2 | 2 | 2 | 2 |
| 3 | 5 | 3 | 3 |
| 4 | 4 | 4 | 4 |
| 5 | 5 | 5 | 5 |
| 6 | 0 | 0 | 6 |
| 7 | 7 | 0 | 5 |
| 8 | 4 | 8 | 8 |
| 9 | 9 | 9 | 9 |
| Correct | 6/10 | 8/10 | 8/10 |
| Accuracy | 60% | 80% | 80% |

不同 Margin 對不同數字有不同的辨識效果。

例如：

- 數字 6 在 No Margin 下辨識正確。
- 數字 7 在 Margin 1/8 下辨識正確。
- 數字 8 在減少 Margin 後辨識正確。

因此後續採用 Multi-scale Inference，透過 Gap 選擇最終辨識結果。

> 以上為開發過程中的少量手寫樣本測試，不代表模型在所有實際手寫情況下的正確率。

## 記憶體使用量

目前整合版本的編譯紀錄如下：

| Memory | Used | Available | Usage |
| :--- | ---: | ---: | ---: |
| Flash | 10886 Bytes | 32768 Bytes | 33.2% |
| SRAM | 755 Bytes | 1536 Bytes | 49.2% |

主要資料緩衝區：

| 項目 | Size |
| :--- | ---: |
| 64×64 Bitmap | 512 Bytes |
| 8×8 Grayscale Image | 64 Bytes |
| Hidden Layer | 16 Bytes |
| MLP Score Array | 40 Bytes |

上述記憶體使用量來自 Step 17.1 的既有 XC8 編譯紀錄，重新編譯後應以最新 Memory Summary 為準。

## UART 通訊設定

- Baud Rate：`9600 bps`
- Data Bits：`8`
- Stop Bits：`1`
- Parity：`None`
- Flow Control：`None`
- Clock：`8 MHz`
- BRGH：`1`
- SPBRG：`51`

本版本 UART 主要用於輸出系統狀態、8×8 灰階矩陣及辨識結果，不再使用原始 UART Demo 的影像接收協定。

## 快速開始

### 1. 燒錄韌體（MPLAB X + XC8）

1. 在 MPLAB X 建立 PIC18F4520 專案。
2. 選擇 XC8 Compiler。
3. 將 `firmware/` 內的所有 `.c` 加入 Source Files。
4. 將 `firmware/` 內的所有 `.h` 加入 Header Files。
5. 選擇 PICkit 4。
6. 執行 Clean and Build。
7. 將程式燒錄至 PIC18F4520。

### 2. 開啟 PuTTY

確認 USB-to-TTL 對應的 COM Port，並使用以下設定：

```text
Connection Type : Serial
Serial Line     : COMx
Speed           : 9600
Data Bits       : 8
Stop Bits       : 1
Parity          : None
Flow Control    : None
```

開機後顯示：

```text
================================
 Handwritten Digit Recognition
================================
 MCU   : PIC18F4520
 Model : INT8 MLP
 Input : 8x8 Grayscale

 Red Button   : Predict
 Black Button : Clear
================================
Initializing...
System Ready
```

### 3. 手寫數字辨識

1. 使用觸控筆在 LCD 上書寫 0–9。
2. 按下紅色按鈕執行辨識。
3. 七段顯示器顯示辨識數字。
4. PuTTY 顯示 8×8 灰階矩陣及 Prediction。

輸出格式範例：

```text
IMAGE 8x8
 0  0  0  0  0  0  0  0
 0  0  3  6  4  0  0  0
 0  0  7  0  0  0  0  0
 0  0  8  6  5  0  0  0
 0  0  7  0  0  7  0  0
 0  0  6  0  0  8  0  0
 0  0  2  7  6  3  0  0
 0  0  0  0  0  0  0  0
Prediction = 6
```

### 4. 清除畫面

按下黑色按鈕後：

- 清除 LCD 筆跡。
- 清除 Bitmap。
- 熄滅七段顯示器。
- 清除 PuTTY 上一筆辨識畫面。
- 重新顯示專題標題及系統狀態。

```text
Clearing...
Ready
```

清除完成後即可書寫下一個數字。


## 後續開發方向

目前主要功能已完成整合，後續以提高實際手寫辨識正確率為主。

### 1. 蒐集實際 LCD 手寫資料

目前模型使用 scikit-learn digits 訓練，資料集影像與實際 LCD 手寫影像可能存在筆跡形狀、灰階分布及留白比例的差異。

建議：

- 每個數字至少蒐集 30–50 張實際手寫影像。
- 由不同組員書寫，增加筆跡多樣性。
- 儲存原始 64×64 Bitmap 及實際數字標籤。
- 同時儲存三種 Margin 的 8×8 灰階影像。
- 建立 Training、Validation 及 Test Dataset。
- 避免將同一筆筆跡的不同 Margin 版本分散至不同資料集。

相關檔案：

- `main.c`
- `ink_map.c`
- `img_prep.c`

可另外建立 Python 資料接收程式，透過 UART 儲存實際手寫資料。

### 2. 重新訓練 MLP

將實際 LCD 手寫資料加入原始訓練資料，改善模型對實際輸入影像的適應能力。

建議先維持原本的模型架構：

```text
64 → 16 → 10
```

確認重新訓練是否能提升辨識率，再考慮增加 Hidden Layer 的 neurons。

相關檔案：

- `training/train_export.py`
- `firmware/weights.h`
- `firmware/mlp_run.c`
- `firmware/mlp_run.h`

重新訓練後需確認 INT8 量化參數、Bias、Shift 及整數推論方式是否一致，並比較 Python 與 PIC 的推論結果。

### 3. Data Augmentation

透過資料增強增加模型對不同手寫方式的適應能力。

可嘗試：

- 小幅度平移
- 小角度旋轉
- 等比例縮放
- 不同留白比例
- 輕微傾斜
- 合理的灰階變化

應盡量模擬實際 LCD 手寫影像的特徵。

不建議任意翻轉或旋轉 180°，避免改變數字本身的意義，例如 6 與 9。

### 4. 改善 Image Preprocessing

目前影像前處理仍有最佳化空間，可比較：

- Bounding Box 裁切方式
- Margin 比例
- 幾何中心置中
- 灰階重心置中
- Area Averaging
- 非整數比例縮放
- 正方形裁切範圍及邊長對齊方式

主要修改檔案：

- `img_prep.c`
- `img_prep.h`

應保留原始筆跡形狀及數字長寬比例。

不要任意修補筆跡空隙或填補空洞，因為空白區域也是數字辨識的重要特徵。

### 5. 改善 Multi-scale Inference

目前採用 Maximum Gap 選擇辨識結果，但 Gap 最大不一定代表辨識正確。

後續可比較：

- Average Score。
- Weighted Score。
- Score Fusion。
- Voting。
- Confidence Threshold。
- Low-confidence Rejection。

主要修改檔案：

- `main.c`
- `mlp_run.c`
- `mlp_run.h`

建議使用同一批實際手寫資料比較各種方法，並透過 Validation Dataset 決定權重及判斷門檻。

### 6. 增加模型容量

目前 Flash 與 SRAM 尚有部分剩餘空間，可以評估增加 Hidden Layer 的 neurons。

| Model | INT8 Weights | MACs / Inference |
| :--- | ---: | ---: |
| 64 → 16 → 10 | 1184 Bytes | 1184 |
| 64 → 24 → 10 | 1776 Bytes | 1776 |
| 64 → 32 → 10 | 2368 Bytes | 2368 |
| 64 → 64 → 10 | 4736 Bytes | 4736 |

以上僅計算權重及主要乘加次數，不包含 Bias、其他變數與程式空間。

增加模型大小後需確認：

- Flash Usage。
- SRAM Usage。
- Inference Time。
- Quantization Error。
- Integer Overflow。
- 實際硬體運作穩定性。

建議先改善訓練資料及影像前處理，再考慮增加模型容量。

### 7. 建立正式正確率測試

建議由至少 3 位不同書寫者，每人書寫每個數字 10 次，共 300 張樣本。

記錄：

- Actual Digit。
- Predicted Digit。
- 各 Margin 的 Prediction。
- 各 Margin 的 Gap。
- Selected Mode。
- Inference Time。

根據測試結果計算：

- Overall Accuracy。
- Per-class Accuracy。
- Confusion Matrix。
- Average Inference Time。

保留目前版本作為 Baseline，後續所有最佳化方法應使用相同測試資料進行比較。

## 開發注意事項

目前 LCD、Touch、Bitmap、MLP、按鈕、七段顯示器及 UART 已完成程式整合。

後續改善辨識率時，建議優先修改：

- `img_prep.c`
- `mlp_run.c`
- `weights.h`
- `training/train_export.py`
- `main.c` 中的 Predict_Task

除非有明確必要，請保留目前已整合的硬體控制及操作流程。

建議建立新的 Git Branch 進行最佳化，保留 LCD-Integration 作為比較基準。


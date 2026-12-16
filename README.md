# PhishGuard AI [Project Status: Learning Project / Preliminary Research (PoC)]

### AI-Based Phishing URL Detection with Hierarchical Evidence Fusion

`Python` `PyTorch` `LSTM` `Cybersecurity` `RDAP` `Domain Shift`

## 研究目的｜Overview

本專案建立一套結合 LSTM、網域資訊及外部威脅情資的釣魚網址預警系統，探討資料分布偏移對模型泛化能力的影響，並提出階層式證據融合方法，以補強單一模型的辨識限制。

## 提出方法｜Proposed Method

| 模組 | 功能 |
|---|---|
| LSTM | 主要網址辨識 |
| RDAP | 網域資訊與輔助提醒 |
| Threat Intelligence | 威脅情資比對與風險分級 |
| Hierarchical Fusion | 多來源證據整合 |

```mermaid
flowchart TD
    A[Input URL] --> B[LSTM]
    A --> C[RDAP]
    A --> D[Threat Intelligence]
    B --> E[Hierarchical Evidence Fusion]
    C --> E
    D --> E
    E --> F[AI Classification]
    E --> G[Risk Level and Warning]
```

## 資料分布偏移｜Domain Shift

透過交換 PhiUSIIL 與 PhreshPhish 的訓練及測試角色，進行雙向跨資料集驗證。

| 訓練集 | 測試集 | Accuracy | F1-score |
|---|---|---:|---:|
| PhiUSIIL | PhiUSIIL | 99.83% | 99.79% |
| PhiUSIIL | PhreshPhish | 40.26% | 57.40% |
| PhreshPhish | PhreshPhish | 93.46% | 92.44% |
| PhreshPhish | PhiUSIIL | 61.41% | 65.10% |

雙向外部驗證均出現明顯效能下降，提供支持資料分布偏移假設的實驗證據。

本研究選擇 PhreshPhish 訓練版本作為後續融合實驗的主要模型，其外部測試 ROC-AUC 達到 **90.78%**。

## 主要成果｜Experimental Results

使用 PhreshPhish 訓練的 LSTM，於 31,939 筆 PhiUSIIL 外部資料進行融合驗證。

| Metric | LSTM | OR Fusion | Proposed Method |
|---|---:|---:|---:|
| Accuracy | 61.4077% | 61.4734% | **61.4797%** |
| Precision | 49.7425% | 49.7883% | **49.7926%** |
| Recall | 94.1591% | 94.3885% | **94.3885%** |
| F1-score | 65.0960% | 65.1900% | **65.1937%** |
| Rescued Samples | 0 | 28 | **28** |
| Extra False Positives | 0 | 7 | 5 |

## 實驗成果圖｜Experimental Visualizations

### 雙向跨資料集驗證

![Bidirectional Validation](results/bidirectional_comparison.png)

### 階層式融合效能比較

![Fusion Comparison](results/B2_fusion_comparison.png)

### 漏檢與誤報分析

![Error Analysis](results/B2_error_comparison.png)
### Key Achievements

- 成功救援 **28 筆**原始漏檢樣本。
- 漏檢救援率達 **3.93%**。
- 僅新增 **5 筆**主要警示誤報。
- 相較 OR Fusion，額外主要警示誤報降低 **28.57%**。
- 保留原始 AI 分類，並提供階層式風險提醒。

救援能力主要來自威脅情資，而階層式融合負責區分輔助提醒與主要安全警示。

## 研究結論｜Conclusion

實驗結果顯示，資料分布偏移會限制模型的跨資料集泛化能力，而階層式證據融合具有初步的漏檢補強與警示分級價值。

目前整體誤報率仍偏高，RDAP 資訊覆蓋率僅為 1.64%，威脅情資與測試標籤的來源獨立性亦待確認，因此本系統尚未達到實際部署所需的可靠性。

## 未來方向｜Future Work

- 混合資料集訓練與領域適應
- 模型信心校準
- 雙向證據融合與誤報抑制
- 改善網域資訊覆蓋率

---

**Project Status:** Preliminary Research / Proof of Concept (PoC)

This project is intended for educational and research purposes only.

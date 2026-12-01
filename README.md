# General Binary Classification Model

**國立成功大學 資料科學導論（113 學年度上學期）預測競賽｜66 組參賽隊伍第 2 名（不含助教 baseline）**

## 競賽任務與核心挑戰

官方提供**多個特徵匿名、資料分佈各自不同的獨立資料集**，同時包含連續型與類別型特徵。
最終排名以模型在「所有資料集上預測 AUC 的加權平均」為準，因此重點不在單一資料集的調參，
而在於建立一套能適應不同分佈、泛化能力穩定的機器學習 pipeline。

## 競賽成果

* **最終排名**：66 組參賽隊伍中第 2 名（不含助教 baseline）。
* **評估指標**：ROC-AUC。

排行榜前段組別（取自課程公布的成績）：

| 組別 | Public AUC | Private AUC | Public → Private 衰退 |
|---|---|---|---|
| 助教 baseline | 0.87786 | 0.864254 | 0.0136 |
| 第 1 名 | 0.890892 | 0.861856 | 0.0290 |
| **本組（第 2 名）** | 0.87476 | **0.861731** | **0.0130** |

觀察：

* 第 1 名的 Public 分數最高，但 Private 衰退 0.029，顯示對公開測試集有調參過度的跡象。
* 本組 Public 分數較低，Private 衰退僅 0.013，與第 1 名的 Private 差距為 0.000125。
* 在 Private 前 12 名中，Public 分數最高的四組（0.876–0.891）衰退介於 0.018–0.029；本組衰退 0.013。
  但本組並非衰退最小者（前 12 名中最小約 0.009），因此不宣稱「最穩定」，僅說明未追高 Public 分數。
* 本組以 5-Fold 交叉驗證評估模型，不以 Public 分數作為調參依據。

## 核心技術與模型架構

* **演算法**：`XGBoost`、`LightGBM`、`CatBoost`、`RandomForest`
* **模型集成**：以 `Soft Voting Classifier` 融合多個梯度提升樹（GBDT）模型，
  權重為 XGBoost : CatBoost : LightGBM = 1.5 : 1.5 : 1
* **驗證策略**：`5-Fold Stratified K-Fold Cross Validation`，在類別不平衡時維持訓練與驗證集的正負樣本比例
* **超參數優化**：`RandomizedSearchCV`

## 檔案

* `Ensemble_Model_Training.ipynb`：模型訓練與集成流程
* 本 repo 不含競賽資料。

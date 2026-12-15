# JEPA 研究筆記

[架構比較](ARCHITECTURES.md) · [13 篇近期研究對照](RESEARCH-LOG.md#近期研究對照) · [原始論文與程式碼](RESEARCH-LOG.md#論文與程式碼)

聯合嵌入預測架構（Joint Embedding Predictive Architecture，JEPA）讓模型從已知資訊預測目標的特徵。用在機器人控制時，核心問題是模型能否預測動作的後果，並保留足以選出下一步的資訊。

這裡整理表徵學習、視覺控制與模擬轉實機（Sim2Real）的研究。實驗數據來自原作者，尚未獨立重現。

## 從畫面到動作

假設桌上有一塊 T 形積木，機器人要把它推到目標照片中的位置和角度。給定相同的起點和目標，模型可以用兩種方式選擇動作。

| 方法 | 如何決定往哪裡推 | 執行時需要什麼 |
| --- | --- | --- |
| [LeWorldModel](ARCHITECTURES.md#leworldmodel) | 預測多組推法的結果，由規劃器選出最接近目標的一組 | 目前與目標畫面、候選動作、搜尋時間 |
| [INTACT](ARCHITECTURES.md#intact) | 用訓練好的動作網路直接產生一段動作，執行後再觀察 | 目前與目標畫面、近期動作紀錄 |

兩者都用過帶有動作紀錄的訓練資料。INTACT 的 Direct 模式省去部署時的候選搜尋。能否換一台機器人就直接使用，還要看訓練環境、感測器和動作定義是否相符。

## 表徵崩塌與控制能力

如果不同畫面都被編成相同向量，模型就算每次都猜對下一個向量，也無法區分積木的位置。這種現象稱為表徵崩塌（representation collapse）。

[孫俊涵等人提出的 SADL](RESEARCH-LOG.md#供需損失與表徵崩塌) 檢查編碼器保留的樣本差異，避免投影器的批次正規化掩蓋問題。當差異不足時，訓練程序才對編碼器加入額外約束。

即使模型分得出兩張圖，也可能只注意到背景變化。[小物體實驗](RESEARCH-LOG.md#表徵保留了什麼)進一步檢查模型能否察覺動作造成的細微位移。

## 模擬到實機的證據

| 研究 | 訓練時用過哪些資料 | 實機驗證 |
| --- | --- | --- |
| [INTACT，第 IV-F 節](https://arxiv.org/html/2607.26056v2) | 16,000 回合模擬按鈴資料 | 免實機微調，按鈴成功 24 次，共 40 次 |
| [JEPA4R，圖 8](https://arxiv.org/html/2611.19771v1) | 對應機械臂的數位分身 | 用深度相機完成抓物、推方塊和抽取物品。每項展示一次，無法估計成功率 |
| [V-JEPA 2-AC，表 2](https://arxiv.org/html/2506.09985v1) | 包含 DROID 真實機器人軌跡 | 在兩間新實驗室測試跨場域轉移 |

## 研究與實作入口

| 研究問題 | 參考資料 |
| --- | --- |
| 從圖像補缺到影片預測，模型學到了什麼？ | [預測原理](RESEARCH-LOG.md#預測原理) · [I-JEPA 與 V-JEPA](ARCHITECTURES.md#i-jepa) |
| 如何用現成權重測試模擬任務？ | [LeWM 各環境權重](ARCHITECTURES.md#可直接評估的權重) · [SADL 與 INTACT 評估程式](https://github.com/zju3dv/SADL) · [模型與資料集](https://huggingface.co/DavidSunok/SADL) |
| 如何公平比較直接產生動作的方法？ | [INTACT、HIJP 與 WA-JEPA 的實驗條件](RESEARCH-LOG.md#免搜尋控制) |
| 目標距離變遠時，能否沿用現有模型？ | [免再訓練的中繼點規劃](ARCHITECTURES.md#免再訓練的長程規劃) · [技能規劃](ARCHITECTURES.md#遠距目標與技能) |
| 抓取成功率提升來自模型還是規劃設定？ | [V-JEPA 2.1 機械臂實驗](RESEARCH-LOG.md#機械臂實驗) |
| 如何設計自己的實機對照實驗？ | [感測器與訓練資料](ARCHITECTURES.md#相機深度與實機資料) · [待驗假設與量測方法](RESEARCH-LOG.md#待驗假設) |

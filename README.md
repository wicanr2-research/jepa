# JEPA 研究

聯合嵌入預測架構（Joint Embedding Predictive Architecture，JEPA）讓模型從已知資訊預測目標的特徵。目標可以是圖片中被遮住的區域，也可以是機器人執行動作後的觀察。

| 研究問題 | 入口 |
| --- | --- |
| 有哪些研究延伸 SADL 與 INTACT？ | [近期研究與實驗對照](RESEARCH-LOG.md#近期研究對照) |
| 免搜尋、技能規劃和深度相機各適合哪些任務？ | [視覺控制方法](ARCHITECTURES.md#視覺控制方法) |
| 孫俊涵提出的供需機制解決了什麼？ | [SADL 原理與數據](RESEARCH-LOG.md#供需損失與表徵崩塌) |
| 哪個小模型能看目標畫面直接產生動作？ | [INTACT 與實機按鈴](ARCHITECTURES.md#intact) |
| 哪些小模型可用現成權重，從畫面規劃動作？ | [LeWorldModel 與長程規劃](ARCHITECTURES.md#leworldmodel) |
| 哪些架構能直接輸出動作？ | [架構比較](ARCHITECTURES.md) |
| 模型學什麼，如何避免所有輸入得到相同特徵？ | [預測原理](RESEARCH-LOG.md#預測原理) |
| 圖像、影片、語言和機器人有哪些代表工作？ | [論文與程式碼](RESEARCH-LOG.md#論文與程式碼) |
| V-JEPA 2.1 的抓取結果能說明什麼？ | [機械臂實驗](RESEARCH-LOG.md#機械臂實驗) |
| 如何判斷模型能否從模擬轉移到實機？ | [模擬到實機](RESEARCH-LOG.md#模擬到實機) |

## 從畫面到動作

以推動 T 形積木為例，輸入目前畫面和目標畫面。[LeWorldModel](https://le-wm.github.io/) 預測往不同方向推的結果。規劃器選出最接近目標的動作，執行幾步再看一次畫面。這段過程會改變動作選擇，模型權重維持固定。

| 想觀察的能力 | 對應資料 | 適用範圍 |
| --- | --- | --- |
| 看目標畫面直接產生動作 | [INTACT 與 HIJP 的同場比較](RESEARCH-LOG.md#免搜尋控制) | 模擬結果涵蓋四種任務與四種難度 |
| 從數位分身轉移到實體機械臂 | [JEPA4R 程式碼](https://github.com/AIGeeksGroup/JEPA4R) | 使用深度相機，論文展示三項操作 |
| 用現成小模型推積木 | [PushT 權重](https://huggingface.co/quentinll/lewm-pusht) | 約 1,500 萬參數，限對應模擬環境 |
| 不更新權重，完成較遠的目標 | [Short Hops, Long Plans](https://arxiv.org/abs/2612.11606) | 額外使用離線軌跡建立路徑圖 |
| 用目標照片引導實體機械臂 | [V-JEPA 2-AC](https://arxiv.org/abs/2506.09985) | 已用真實機器人軌跡後訓練 |

本站整理原始論文、官方程式碼和權重連結。實驗數據由原作者報告，尚未獨立重現。

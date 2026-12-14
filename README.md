# 互動小說解析引擎 IF Parser Engine

經典文字冒險解析器示範：詞彙表與文法（VERB / VERB NP / VERB NP PREP NP / 方向 / ALL / IT）、同名物件指稱消歧（反問後以形容詞回答）、container/supporter 世界模型與 scope 可見範圍規則（關閉容器內容物不可見）。

## 功能
- 範例世界「霧港燈塔」：4 房間、鑰匙/木盒/金幣/油燈/上鎖的門，可完整通關（點亮燈塔）
- 動作前置條件檢查：鎖、固定物、容器巢狀循環、支撐物 vs 容器
- 即時解析器內部狀態面板；`window.__app` 暴露 createWorld / parseCommand / scopeObjects 供測試

## 免責聲明
非營利教育用途之教學模型／示意工具；範例世界與文法為簡化示意。純本機運算，不上傳資料。

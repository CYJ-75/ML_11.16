# ML_11.16
# HW02 — 棒球薪資對數預測（迴歸樹 vs. 隨機森林）
- **資料與前處理**：讀取 `ball.txt`，移除 `Id`、`Name`、`Salary` 與缺值，文字轉 `factor`，80/20 切分（`set.seed(123)`）。
- **比較模型**：
  - `fit1` / `rf.fit1`：排除 `Team86`、`Pos86`、`Team87`（`ntree = 500`, `nodesize = 5`, `mtry = 6`）
  - `fit2` / `rf.fit2`：納入所有剩餘變數（`ntree = 500`, `nodesize = 5`, `mtry = 7`）
- **評估指標與視覺化**：MSE、RMSE、`rpart.plot`、QQ-plot、`varImpPlot`、四宮格預測對照圖。

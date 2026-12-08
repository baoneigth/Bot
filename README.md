# 即時查詢資料 App（含 LINE Bot 連動）

這是一個可「查詢資料 + 即時更新 + 多端連動」的 MVP 規劃。

## 你要的核心目標

- 可查詢資料（關鍵字、條件篩選）
- 資料更新後可即時推送（不用手動重新整理）
- LINE Bot 與 Web App 同步連動

## 建議架構（MVP）

- 前端：Next.js（Web App）
- 後端：Node.js + Express（API）
- 即時通訊：Socket.IO
- 資料庫：PostgreSQL（建議用 Supabase 或 Neon）
- 通知渠道：LINE Messaging API（Webhook + Push）
- 部署：Vercel（前端）+ Render/Railway（後端）

## 系統流程

1. 使用者在 Web App 或 LINE Bot 發出查詢。
2. 後端 API 查詢 PostgreSQL 並回傳結果。
3. 如果資料有更新（新增/修改），後端會：
   - 透過 Socket.IO 廣播給所有在線 Web 客戶端
   - 透過 LINE Push Message 通知指定使用者或群組
4. 前端收到即時事件後，自動刷新畫面區塊。

## API 設計（範例）

### 1) 查詢資料

`GET /api/items?q=關鍵字&status=active`

回傳：

```json
{
  "items": [
    {
      "id": "a1",
      "name": "商品A",
      "status": "active",
      "updatedAt": "2026-04-19T10:00:00Z"
    }
  ]
}
```

### 2) 更新資料

`PATCH /api/items/:id`

Body：

```json
{
  "status": "inactive"
}
```

更新成功後，後端送出 Socket 事件：

```json
{
  "event": "item.updated",
  "payload": {
    "id": "a1",
    "status": "inactive",
    "updatedAt": "2026-04-19T10:01:00Z"
  }
}
```

## LINE Bot 連動（範例）

- 使用者輸入：`查詢 商品A`
- Bot 回覆：目前狀態、最後更新時間
- 若該筆資料後續有變更，Bot 主動推播更新

### Webhook 指令設計

- `查詢 {keyword}`：回傳查詢結果
- `訂閱 {itemId}`：訂閱指定資料變更通知
- `取消訂閱 {itemId}`：取消通知

## 資料表（簡化）

### items

- id (pk)
- name
- status
- updated_at

### subscriptions

- id (pk)
- user_id（LINE userId 或 App userId）
- item_id
- channel（line / web）

## 開發里程碑（建議 2 週）

### 第 1 週

- 完成資料模型與查詢 API
- 完成 Web 查詢頁（列表 + 篩選）
- 串接 Socket.IO 基本廣播

### 第 2 週

- 串接 LINE Webhook
- 完成訂閱/取消訂閱流程
- 完成資料更新後的雙通道通知（Web + LINE）
- 上線與基本監控（錯誤告警、Log）

## 你可以先決定的 3 件事

1. **查詢的資料類型**：商品、訂單、報價、庫存、客戶資料？
2. **誰會收到即時通知**：所有人、特定群組、個人訂閱？
3. **更新頻率**：秒級、分鐘級，或事件驅動（有異動才推播）？

---

如果你要，我下一步可以直接幫你產出：

1. 可執行的後端專案骨架（Express + Socket.IO + LINE Webhook）
2. Web 前端查詢頁（含即時更新）
3. `.env` 範本與部署步驟

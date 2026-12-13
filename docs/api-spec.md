# API 契约

基础路径：`http://127.0.0.1:8000`
所有请求和响应均为 `application/json`。

## 1. 创建预订

`POST /api/bookings`

### 请求体

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| room | string | 是 | "A" 或 "B" |
| date | string | 是 | YYYY-MM-DD |
| start_time | string | 是 | HH:MM |
| end_time | string | 是 | HH:MM，晚于 start_time |
| booker | string | 是 | 非空，≤20 字符 |
| title | string | 是 | 非空，≤50 字符 |

### 成功响应 201

```json
{
  "id": 1,
  "room": "A",
  "date": "2026-12-13",
  "start_time": "09:00",
  "end_time": "10:00",
  "booker": "张三",
  "title": "周会",
  "created_at": "2026-12-13T08:30:00"
}
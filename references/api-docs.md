# 极趣云平台 (Zectrix Cloud) API 文档

**Base URL**: `https://cloud.zectrix.com/open/v1`

**认证方式**: 所有请求需在 Header 中携带 `X-API-Key`

```
X-API-Key: zt_your_key_here
```

---

## 1. 设备管理

### 1.1 获取设备列表

| 项目 | 说明 |
|------|------|
| **Method** | `GET` |
| **URL** | `/devices` |
| **认证** | 需要 API Key |

**响应示例**:

```json
{
  "code": 0,
  "data": [
    {
      "deviceId": "AA:BB:CC:DD:EE:FF",
      "alias": "我的设备",
      "board": "bread-compact-wifi"
    }
  ]
}
```

**curl 示例**:

```bash
curl \
  "https://cloud.zectrix.com/open/v1/devices" \
  -H "X-API-Key: zt_your_key_here"
```

---

## 2. 待办事项

### 2.1 获取待办列表

| 项目 | 说明 |
|------|------|
| **Method** | `GET` |
| **URL** | `/todos` |

**查询参数**:

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| status | integer | 否 | 过滤状态：0=待完成, 1=已完成 |
| deviceId | string | 否 | 设备ID(MAC地址)，过滤指定设备的待办 |

**响应示例**:

```json
{
  "code": 0,
  "data": [
    {
      "id": 1,
      "title": "买牛奶",
      "description": "",
      "dueDate": "2026-03-20",
      "dueTime": "09:00",
      "repeatType": "none",
      "status": 0,
      "priority": 1,
      "completed": false,
      "deviceId": "AA:BB:CC:DD:EE:FF",
      "deviceName": "我的设备",
      "createDate": "2026-03-18 10:00:00",
      "updateDate": 1742284800
    }
  ]
}
```

**curl 示例**:

```bash
curl \
  "https://cloud.zectrix.com/open/v1/todos?status=0&deviceId=AA:BB:CC:DD:EE:FF" \
  -H "X-API-Key: zt_your_key_here"
```

---

### 2.2 创建待办

| 项目 | 说明 |
|------|------|
| **Method** | `POST` |
| **URL** | `/todos` |
| **Content-Type** | `application/json` |

**请求体参数**:

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| title | string | 是 | 标题 |
| description | string | 否 | 描述 |
| dueDate | string | 否 | 截止日期(yyyy-MM-dd) |
| dueTime | string | 否 | 截止时间(HH:mm) |
| repeatType | string | 否 | 重复类型：daily/weekly/monthly/yearly/none |
| repeatWeekday | integer | 否 | 周几 0-6, 0=周日（weekly用） |
| repeatMonth | integer | 否 | 每年几月 1-12（yearly用） |
| repeatDay | integer | 否 | 每月几号 1-31（monthly/yearly用） |
| priority | integer | 否 | 优先级：0=普通, 1=重要, 2=紧急 |
| deviceId | string | 否 | 设备ID(MAC地址)，为空则为个人待办 |

**响应示例**:

```json
{
  "code": 0,
  "data": {
    "id": 1,
    "title": "买牛奶",
    "status": 0,
    "priority": 1,
    "deviceId": "AA:BB:CC:DD:EE:FF",
    "createDate": "2026-03-18 10:00:00"
  }
}
```

**curl 示例**:

```bash
curl \
  -X POST \
  "https://cloud.zectrix.com/open/v1/todos" \
  -H "X-API-Key: zt_your_key_here" \
  -H "Content-Type: application/json" \
  -d '{"title":"买牛奶","description":"","dueDate":"2026-03-20","dueTime":"09:00","repeatType":"none","priority":1,"deviceId":"AA:BB:CC:DD:EE:FF"}'
```

---

### 2.3 更新待办

| 项目 | 说明 |
|------|------|
| **Method** | `PUT` |
| **URL** | `/todos/{id}` |
| **Content-Type** | `application/json` |

**路径参数**:

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| id | integer | 是 | 待办ID |

**请求体参数**:

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| title | string | 否 | 标题 |
| description | string | 否 | 描述 |
| dueDate | string | 否 | 截止日期(yyyy-MM-dd) |
| dueTime | string | 否 | 截止时间(HH:mm) |
| priority | integer | 否 | 优先级：0=普通, 1=重要, 2=紧急 |

**响应示例**:

```json
{
  "code": 0,
  "data": {
    "id": 1,
    "title": "买牛奶和面包",
    "status": 0,
    "priority": 1
  }
}
```

**curl 示例**:

```bash
curl \
  -X PUT \
  "https://cloud.zectrix.com/open/v1/todos/1" \
  -H "X-API-Key: zt_your_key_here" \
  -H "Content-Type: application/json" \
  -d '{"title":"买牛奶和面包"}'
```

---

### 2.4 标记完成/取消完成

| 项目 | 说明 |
|------|------|
| **Method** | `PUT` |
| **URL** | `/todos/{id}/complete` |

**路径参数**:

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| id | integer | 是 | 待办ID |

**响应示例**:

```json
{ "code": 0, "msg": "success" }
```

**curl 示例**:

```bash
curl \
  -X PUT \
  "https://cloud.zectrix.com/open/v1/todos/1/complete" \
  -H "X-API-Key: zt_your_key_here"
```

---

### 2.5 删除待办

| 项目 | 说明 |
|------|------|
| **Method** | `DELETE` |
| **URL** | `/todos/{id}` |

**路径参数**:

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| id | integer | 是 | 待办ID |

**响应示例**:

```json
{ "code": 0, "msg": "success" }
```

**curl 示例**:

```bash
curl \
  -X DELETE \
  "https://cloud.zectrix.com/open/v1/todos/1" \
  -H "X-API-Key: zt_your_key_here"
```

---

## 3. 显示推送

### 3.1 推送图片到设备

| 项目 | 说明 |
|------|------|
| **Method** | `POST` |
| **URL** | `/devices/{deviceId}/display/image` |
| **Content-Type** | `multipart/form-data` |

**路径参数**:

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| deviceId | string | 是 | 设备ID(MAC地址) |

**表单参数**:

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| images | file | 是 | 图片文件，支持多张(最多5张)，单张不超过2MB |
| dither | boolean | 否 | 是否使用抖动算法(默认true)，关闭则使用硬阈值二值化 |
| pageId | string | 否 | 页面编号(1-5)，指定后会持久化存储 |

**响应示例**:

```json
{
  "code": 0,
  "data": {
    "totalPages": 1,
    "pushedPages": 1,
    "pageId": "1"
  }
}
```

**curl 示例**:

```bash
curl \
  -X POST \
  "https://cloud.zectrix.com/open/v1/devices/20:6E:F1:B4:72:98/display/image" \
  -H "X-API-Key: zt_your_key_here" \
  -F "images=@/path/to/image.png" \
  -F "dither=true" \
  -F "pageId=1"
```

---

### 3.2 推送文本到设备

| 项目 | 说明 |
|------|------|
| **Method** | `POST` |
| **URL** | `/devices/{deviceId}/display/text` |
| **Content-Type** | `application/json` |

**路径参数**:

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| deviceId | string | 是 | 设备ID(MAC地址) |

**请求体参数**:

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| text | string | 是 | 文本内容(最多5000字)，支持换行 |
| fontSize | integer | 否 | 字体大小(12-48，默认20) |
| pageId | string | 否 | 页面编号(1-5)，指定后会持久化存储 |

**响应示例**:

```json
{
  "code": 0,
  "data": {
    "totalPages": 1,
    "pushedPages": 1,
    "pageId": "1"
  }
}
```

**curl 示例**:

```bash
curl \
  -X POST \
  "https://cloud.zectrix.com/open/v1/devices/20:6E:F1:B4:72:98/display/text" \
  -H "X-API-Key: zt_your_key_here" \
  -H "Content-Type: application/json" \
  -d '{"text":"今日天气：晴\\n温度：25°C","fontSize":20,"pageId":"1"}'
```

---

### 3.3 推送标题+正文到设备

| 项目 | 说明 |
|------|------|
| **Method** | `POST` |
| **URL** | `/devices/{deviceId}/display/structured-text` |
| **Content-Type** | `application/json` |

**路径参数**:

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| deviceId | string | 是 | 设备ID(MAC地址) |

**请求体参数**:

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| title | string | 否 | 标题文本(最多200字)，与body至少填一项 |
| body | string | 否 | 正文内容(最多5000字)，支持换行 |
| pageId | string | 否 | 页面编号(1-5)，指定后会持久化存储 |

**响应示例**:

```json
{
  "code": 0,
  "data": {
    "totalPages": 1,
    "pushedPages": 1,
    "pageId": "1"
  }
}
```

**curl 示例**:

```bash
curl \
  -X POST \
  "https://cloud.zectrix.com/open/v1/devices/20:6E:F1:B4:72:98/display/structured-text" \
  -H "X-API-Key: zt_your_key_here" \
  -H "Content-Type: application/json" \
  -d '{"title":"会议提醒","body":"15:00 三楼会议室\\n请带笔记本","pageId":"1"}'
```

---

### 3.4 删除页面

| 项目 | 说明 |
|------|------|
| **Method** | `DELETE` |
| **URL** | `/devices/{deviceId}/display/pages/{pageId}` |

**路径参数**:

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| deviceId | string | 是 | 设备ID(MAC地址) |
| pageId | string | 否 | 页面编号，不传则删除全部页面 |

**响应示例**:

```json
{ "code": 0, "msg": "success" }
```

**curl 示例**:

```bash
curl \
  -X DELETE \
  "https://cloud.zectrix.com/open/v1/devices/20:6E:F1:B4:72:98/display/pages/1" \
  -H "X-API-Key: zt_your_key_here"
```

---

## API 总览

| # | 分类 | 接口名称 | Method | URL |
|---|------|----------|--------|-----|
| 1 | 设备管理 | 获取设备列表 | GET | `/devices` |
| 2 | 待办事项 | 获取待办列表 | GET | `/todos` |
| 3 | 待办事项 | 创建待办 | POST | `/todos` |
| 4 | 待办事项 | 更新待办 | PUT | `/todos/{id}` |
| 5 | 待办事项 | 标记完成/取消完成 | PUT | `/todos/{id}/complete` |
| 6 | 待办事项 | 删除待办 | DELETE | `/todos/{id}` |
| 7 | 显示推送 | 推送图片到设备 | POST | `/devices/{deviceId}/display/image` |
| 8 | 显示推送 | 推送文本到设备 | POST | `/devices/{deviceId}/display/text` |
| 9 | 显示推送 | 推送标题+正文到设备 | POST | `/devices/{deviceId}/display/structured-text` |
| 10 | 显示推送 | 删除页面 | DELETE | `/devices/{deviceId}/display/pages/{pageId}` |

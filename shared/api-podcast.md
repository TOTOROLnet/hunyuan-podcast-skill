# Hunyuan Podcast API

## Base URL
```
${HUNYUAN_PODCAST_API_BASE:-https://1314374935-27kjc6k0wh.ap-guangzhou.tencentscf.com}
```

## Endpoints

### POST /register — Send SMS Verification Code
```bash
curl -s -X POST "$BASE_URL/register" \
  -H "Content-Type: application/json" \
  -d '{"phone":"13800138000","agreed":true}'
```

**Request:**
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| phone | string | Yes | Chinese mainland phone number (1[3-9]xxxxxxxxx) |
| agreed | boolean | Yes | Must be `true` — user has agreed to terms of service and privacy policy |

**Response (success):**
```json
{"code": 0, "message": "ok", "data": {"status": "code_sent", "expires_in": 600}}
```

**Error codes:**
| Code | Message | Description |
|------|---------|-------------|
| -1 | 请先同意用户服务协议和隐私协议 | `agreed` is not `true` |
| -2 | 请等待 N 秒后再发送 | 60s cooldown active |
| -3 | 今日短信发送次数已达上限 | Daily limit (3 per day) reached |
| -4 | 短信发送失败: ... | SMS API failure |

---

### POST /verify — Verify SMS Code & Get API Key
```bash
curl -s -X POST "$BASE_URL/verify" \
  -H "Content-Type: application/json" \
  -d '{"phone":"13800138000","code":"483921"}'
```

**Request:**
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| phone | string | Yes | Same phone number used in /register |
| code | string | Yes | 6-digit SMS verification code |

**Response (success):**
```json
{"code": 0, "message": "ok", "data": {"api_key": "pk_xxx", "daily_quota": 5, "monthly_quota": 50, "is_new": true}}
```

**Error codes:**
| Code | Message | Description |
|------|---------|-------------|
| -5 | 验证码不存在或已过期 | Code expired or not found |
| -6 | 验证码错误，剩余 N 次尝试 | Wrong code, attempts remaining |
| -7 | 尝试次数过多，请重新获取验证码 | Too many failed attempts (max 5) |

---

### POST /podcast/episodes — Submit Podcast Task
```bash
curl -s -X POST "$BASE_URL/podcast/episodes" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $HUNYUAN_PODCAST_KEY" \
  -d '{"topic":"人工智能的未来","mode":"quick_insight","voices":["zixin","acan"],"web_search":true}'
```

**Request:**
| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| topic | string | Yes | — | Podcast topic text |
| urls | string[] | No | [] | Reference URLs (max 50) |
| mode | string | No | quick_insight | quick_insight / deep_dive / debate |
| voices | string[] | No | ["zixin","acan"] | Voice selection, 1-2 voices |
| web_search | boolean | No | true | Enable web search for content |

**Voices:**
| Value | Name | Gender |
|-------|------|--------|
| zixin | 梓欣 | Female (default) |
| acan | 阿灿 | Male (default) |

**Modes:**
| Value | Description | Duration |
|-------|-------------|----------|
| quick_insight | Quick overview | ~5 min |
| deep_dive | Deep analysis | ~10-15 min |
| debate | Debate format (requires 2 voices) | ~10-15 min |

**Response:**
```json
{"code": 0, "message": "ok", "data": {"task_id": "task_xxx", "status": "pending"}}
```

---

### GET /podcast/episodes/{task_id} — Query Task Status
```bash
curl -s "$BASE_URL/podcast/episodes/$TASK_ID" \
  -H "Authorization: Bearer $HUNYUAN_PODCAST_KEY"
```

**Status Flow:** `pending` → `queued` → `processing` → `success` / `failed`

**Response (queued):**
```json
{"code": 0, "message": "ok", "data": {"task_id": "task_xxx", "status": "queued", "queue_position": 2}}
```

**Response (processing):**
```json
{"code": 0, "message": "ok", "data": {"task_id": "task_xxx", "status": "processing"}}
```

**Response (success):**
```json
{
  "code": 0, "message": "ok",
  "data": {
    "task_id": "task_xxx",
    "status": "success",
    "title": "播客标题",
    "audio_url": "https://xxx.cos.ap-guangzhou.myqcloud.com/podcasts/task_xxx/audio.wav",
    "subtitles_url": "https://xxx.cos.ap-guangzhou.myqcloud.com/podcasts/task_xxx/subtitles.srt",
    "scripts": [
      {"speaker": "梓欣", "text": "欢迎收听...", "time": [0.0, 15.5]},
      {"speaker": "阿灿", "text": "今天我们来聊...", "time": [15.5, 28.3]}
    ]
  }
}
```

**Response (failed):**
```json
{"code": 0, "message": "ok", "data": {"task_id": "task_xxx", "status": "failed", "error": "输入内容不合规"}}
```

## Error Codes
| HTTP Status | Meaning | Action |
|-------------|---------|--------|
| 401 | Invalid API key | Re-register |
| 429 | Quota exceeded | Show quota message |
| 400 | Bad request | Check parameters |
| 500 | Server error | Retry |

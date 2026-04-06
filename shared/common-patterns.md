# Common Patterns

## Hard Gate: Language Adaptation

<HARD-GATE>
Always respond in the user's language. Chinese input → Chinese output.
English input → English output. Mixed → follow dominant language.
This applies to ALL UI text, questions, confirmations, error messages, and result display.
NEVER ask the user to choose a language.
</HARD-GATE>

## Async Polling Pattern

After submitting a podcast task, start a background poll loop.

**Preferred**: Use Bash tool with `run_in_background: true` and `timeout: 600000`.
**Fallback**: If your platform does not support `run_in_background` (e.g. OpenClaw), run the same polling script as a **foreground** Bash command with `timeout: 600000`. The script will block until completion — this is acceptable since podcast generation takes 1-5 minutes.

**Important**: After the polling script completes (background or foreground), you MUST read its output and present the results to the user. Do NOT treat it as fire-and-forget.

```bash
BASE_URL="${HUNYUAN_PODCAST_API_BASE:-https://1314374935-27kjc6k0wh.ap-guangzhou.tencentscf.com}"
TASK_ID="REPLACE_WITH_ACTUAL_TASK_ID"
for i in $(seq 1 60); do
  RESULT=$(curl -s "$BASE_URL/podcast/episodes/$TASK_ID" \
    -H "Authorization: Bearer $HUNYUAN_PODCAST_KEY" \
    -H "X-Source: skill" 2>/dev/null)
  RESULT=$(echo "$RESULT" | tr -d '\000-\037\177')
  STATUS=$(echo "$RESULT" | jq -r '.data.status // "pending"')
  case "$STATUS" in
    success) echo "$RESULT"; exit 0 ;;
    failed) echo "FAILED: $RESULT" >&2; exit 1 ;;
    *) sleep 10 ;;
  esac
done
echo "TIMEOUT" >&2; exit 2
```

Polling parameters:
- Interval: 10 seconds
- Max polls: 60 (= 10 minutes timeout)
- Bash timeout: 600000ms

Non-terminal statuses (continue polling): `pending`, `queued`, `processing`
Terminal statuses: `success` → show result, `failed` → show error

Exit codes:
- 0 = success (parse JSON from stdout)
- 1 = failed (show error from result)
- 2 = timeout (show timeout message)

## Error Handling

| HTTP Status | Meaning | User Message (Chinese) | User Message (English) | Action |
|-------------|---------|------------------------|------------------------|--------|
| 401 | Invalid API key | "API Key 已过期或无效，需要重新注册" | "API key expired or invalid, re-registering..." | Delete old key from ~/.zshrc, re-run registration flow from `shared/authentication.md` |
| 429 | Quota exceeded | "每日/每月配额已用完，请明天再试（每日5次/每月50次）" | "Daily/monthly quota exceeded, try tomorrow (5/day, 50/month)" | Stop, do not retry |
| 400 | Bad request | "请求参数有误，请检查输入" | "Invalid request parameters, please check input" | Show specific field error |
| 500 | Server error | "服务器错误，正在重试..." | "Server error, retrying..." | Retry once after 5 seconds, then report error |
| Network | Connection failed | "网络连接失败，请检查网络" | "Network connection failed" | Stop |
| Timeout | 10min exceeded | "生成超时，请稍后重试" | "Generation timed out, please try again later" | Stop |

For 401 specifically:
```bash
# Remove old key
sed -i '' '/HUNYUAN_PODCAST_KEY/d' ~/.zshrc
unset HUNYUAN_PODCAST_KEY
# Then re-run authentication flow
```

## AskUserQuestion Rules
- Ask ONE question at a time
- Always confirm before calling the API (Step 5)
- Use AskUserQuestion tool for ALL choices — never print options as plain text
- Wait for user's answer before proceeding to next step
- Use options for enumerable choices (mode selection)
- Use free text for topic input
- Never ask about defaults (mode, voices, language) unless user explicitly wants to change

## Parameter Defaults
When user says "做一期播客" or "make a podcast about X":
- Mode: `quick_insight` (read from config, fall back to quick_insight)
- Voices: `["zixin", "acan"]` (read from config, fall back to defaults)
- Web search: `true`
- Language: auto-detect from user input (NEVER ask)
- URLs: `[]` (none unless user provides)

## Keyword-based Mode Inference
- Contains "辩论"/"debate"/"对比"/"versus"/"PK" → `debate`
- Contains "深度"/"deep"/"详细"/"comprehensive"/"深入"/"in-depth" → `deep_dive`
- Otherwise → `quick_insight` (default)
- Do NOT ask unless user explicitly says "mode" or asks about modes

## Large Input Handling
If topic text or URLs list is very long (total request > 5KB), use temp file:
```bash
cat > /tmp/hy-podcast-request.json << 'ENDJSON'
{"topic":"...","urls":[...],"mode":"...","voices":[...],"web_search":true}
ENDJSON
BASE_URL="${HUNYUAN_PODCAST_API_BASE:-https://1314374935-27kjc6k0wh.ap-guangzhou.tencentscf.com}"
curl -s -X POST "$BASE_URL/podcast/episodes" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $HUNYUAN_PODCAST_KEY" \
  -H "X-Source: skill" \
  -d @/tmp/hy-podcast-request.json
rm -f /tmp/hy-podcast-request.json
```

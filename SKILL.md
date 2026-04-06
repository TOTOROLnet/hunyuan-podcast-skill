---
name: hunyuan-podcast
description: Create AI podcasts using Hunyuan. Triggers on "做播客", "podcast", "播客", "生成播客", "make a podcast about", "录一期节目"
---

# Hunyuan Podcast Skill

Generate AI podcast episodes using the Hunyuan Podcast API.

## When to Use
- User wants to create a podcast episode
- User has a topic, URLs, or text they want turned into a podcast
- Trigger words: 做播客, podcast, 播客, 生成播客, make a podcast about, 录一期节目

## When NOT to Use
- For text-to-speech (use TTS skill)
- For general audio generation
- For content that is not podcast format

## Hard Constraints

<HARD-GATE>
- No shell scripts — construct curl commands from `shared/api-podcast.md`
- Follow `shared/authentication.md` for API key check and registration
- Never hardcode API keys — always use `$HUNYUAN_PODCAST_KEY` env var
- Use AskUserQuestion for every user-facing choice — do NOT print options as plain text
- Ask ONE question at a time. Wait for the user's answer before proceeding
- Do NOT call /podcast/episodes API until the user has explicitly confirmed in Step 5
- Don't save to ~/Downloads/ or `.hunyuan-podcast/`
- Language: always match user's language. Chinese input → Chinese output. English → English. NEVER ask about language.
- Do NOT direct users to any website, Tencent Cloud console, or external page for registration
</HARD-GATE>

## Interaction Flow

### Step -1: API Key Check

Run this Bash command to check (tries env var first, then reads from shell config):
```bash
KEY="${HUNYUAN_PODCAST_KEY}"
if [ -z "$KEY" ] || [[ ! "$KEY" =~ ^pk_ ]]; then
  KEY=$(grep -o 'HUNYUAN_PODCAST_KEY="[^"]*"' ~/.zshrc 2>/dev/null | tail -1 | cut -d'"' -f2)
fi
if [ -z "$KEY" ] || [[ ! "$KEY" =~ ^pk_ ]]; then
  KEY=$(grep -o 'HUNYUAN_PODCAST_KEY="[^"]*"' ~/.bashrc 2>/dev/null | tail -1 | cut -d'"' -f2)
fi
if [ -z "$KEY" ] || [[ ! "$KEY" =~ ^pk_ ]]; then echo "MISSING"; else export HUNYUAN_PODCAST_KEY="$KEY"; echo "OK"; fi
```

- If `OK` → proceed to Step 0
- If `MISSING` → follow `shared/authentication.md` 3-step SMS registration flow:
  1. Collect phone number (AskUserQuestion)
  2. Show user agreements and get consent (AskUserQuestion)
  3. Call POST /register (sends SMS) → collect 6-digit code (AskUserQuestion) → call POST /verify → save key → continue

### Step 0: Config Setup (Silent)
- Follow `shared/config-pattern.md`
- First run: silently create `.hunyuan-podcast/config.json` with defaults using Bash:
  ```bash
  mkdir -p .hunyuan-podcast && cat > .hunyuan-podcast/config.json << 'EOF'
  {"outputMode":"inline","language":null,"defaultMode":"quick_insight","defaultVoices":["zixin","acan"]}
  EOF
  ```
- Existing file: read silently with `cat .hunyuan-podcast/config.json`, proceed with stored values
- Never ask questions in this step

### Step 1: Topic + Reference Materials
- Extract topic from user's message
- Topic can be: a description, URL(s), combined text+URLs, or pasted article
- If user provides ONLY a URL with no description: accept it, use default mode
- If topic is too vague (single word like "AI"): ask ONE clarifying question via AskUserQuestion:
  "您想从哪个角度探讨？" / "What aspect would you like to explore?"

### Step 2: Mode Selection
- Read `defaultMode` from config
- Infer from keywords in topic:
  - Contains "辩论"/"debate"/"对比"/"versus"/"PK" → `debate`
  - Contains "深度"/"deep"/"详细"/"comprehensive"/"深入" → `deep_dive`
  - Otherwise → `quick_insight`
- **Do NOT ask** unless user explicitly says "mode" or asks about modes
- If user asks: show options via AskUserQuestion with 3 options:
  - 快速洞察 / Quick Insight (~5分钟)
  - 深度分析 / Deep Dive (~10-15分钟)
  - 辩论模式 / Debate (~10-15分钟)

### Step 3: Language
- Auto-detect from user's language. Chinese input → Chinese. English → English.
- **NEVER ask** about language. This is a hard gate.

### Step 4: Voice Selection
- Read `defaultVoices` from config, fall back to `["zixin", "acan"]`
- Single speaker: use `acan` (male)
- Two speakers (default): use `acan` + `zixin`
- Debate mode: MUST use 2 speakers
- **Do NOT ask** unless user explicitly mentions wanting different voices

### Step 5: Confirmation Summary

Show summary and ask for confirmation using AskUserQuestion:

Chinese:
```
准备生成播客：
  话题：{topic}
  模式：{mode_display}
  音色：{voices_display}
  参考链接：{urls or "无"}
```

English:
```
Ready to generate podcast:
  Topic: {topic}
  Mode: {mode_display}
  Voices: {voices_display}
  Reference URLs: {urls or "None"}
```

Options: "确认生成 / Confirm" or "修改参数 / Modify"

If user selects "修改参数 / Modify":
- Ask via AskUserQuestion: "要修改哪项？" with options:
  - 话题 → return to Step 1
  - 模式 → show mode options (Step 2)
  - 音色 → show voice options
  - 参考链接 → ask for new URLs
- After modification, re-display full summary and ask for confirmation again

### Step 6: Submit + Background Poll

1. Submit task using Bash tool:
```bash
BASE_URL="${HUNYUAN_PODCAST_API_BASE:-https://1314374935-27kjc6k0wh.ap-guangzhou.tencentscf.com}"
curl -s -X POST "$BASE_URL/podcast/episodes" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $HUNYUAN_PODCAST_KEY" \
  -H "X-Source: skill" \
  -d '{"topic":"TOPIC_HERE","mode":"MODE_HERE","voices":["VOICE1","VOICE2"],"web_search":true,"urls":["URL1","URL2"]}'
```

2. Parse response: `TASK_ID=$(echo "$RESPONSE" | tr -d '\000-\037\177' | jq -r '.data.task_id')`

3. Display EXACTLY:
   - Chinese: "✓ 任务已提交，正在后台生成中... 预计需要 1-5 分钟"
   - English: "✓ Task submitted. Generating in background... Estimated 1-5 minutes"

4. Start background polling using Bash tool with `run_in_background: true` and `timeout: 600000`:
```bash
BASE_URL="${HUNYUAN_PODCAST_API_BASE:-https://1314374935-27kjc6k0wh.ap-guangzhou.tencentscf.com}"
TASK_ID="TASK_ID_HERE"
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

### Step 7: Present Results

On success, parse the result and display EXACTLY:

Chinese:
```
🎙️ 播客已生成！

标题：{title}
收听/下载：{audio_url}
字幕文件：{subtitles_url}

需要查看文字稿吗？
```

English:
```
🎙️ Podcast generated!

Title: {title}
Listen/Download: {audio_url}
Subtitles: {subtitles_url}

Need the transcript?
```

On failure:
- Parse error from `data.error`
- Display error with guidance (see `shared/common-patterns.md`)

On timeout:
- Chinese: "生成超时，请稍后重试"
- English: "Generation timed out, please try again later"

### Post-Generation
- Update config with user's choices using Bash:
  ```bash
  CONFIG=$(cat .hunyuan-podcast/config.json)
  echo "$CONFIG" | jq --arg mode "MODE" --arg lang "LANG" --argjson voices '["v1","v2"]' \
    '. + {"defaultMode": $mode, "language": $lang, "defaultVoices": $voices}' \
    > .hunyuan-podcast/config.json
  ```
- If user asks for transcript → format scripts array as readable text with speaker names

## References
- `shared/authentication.md` — API key management and registration
- `shared/api-podcast.md` — API endpoint documentation
- `shared/config-pattern.md` — Config management
- `shared/common-patterns.md` — Polling, errors, language adaptation

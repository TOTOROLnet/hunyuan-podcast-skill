# Authentication

## Environment Variable
- **Variable**: `HUNYUAN_PODCAST_KEY`
- **Key prefix**: `pk_`
- **Storage**: `~/.zshrc` (or `~/.bashrc`)

## Base URL
```
${HUNYUAN_PODCAST_API_BASE:-https://1314374935-27kjc6k0wh.ap-guangzhou.tencentscf.com}
```

## Required Headers
```
Authorization: Bearer $HUNYUAN_PODCAST_KEY
Content-Type: application/json
X-Source: skill
```

## Key Check Flow
1. Run in Bash (checks env var first, then reads from shell config file):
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
2. If `OK` → proceed to Step 0
3. If `MISSING` → start registration flow below

## Registration Flow (No Key) — 3-Step SMS Verification

**IMPORTANT: Registration is done entirely via our own API. Do NOT direct users to any website, Tencent Cloud console, or external registration page. The only things needed are: a Chinese phone number, agreement to terms, and SMS verification code.**

When key is not found:

### Interaction 1: Collect Phone Number

1. Tell the user:
   > `HUNYUAN_PODCAST_KEY` 未配置。需要先注册获取 API Key，只需要一个手机号，完全免费。

2. Use `AskUserQuestion` to collect the phone number:
   > 请输入你的手机号（中国大陆11位，如 13800138000）：

3. Validate format — must be 11 digits starting with `1[3-9]`. If not, re-prompt.

### Interaction 2: Agreement Consent

4. Show agreement text and ask for consent using `AskUserQuestion`:
   > 注册前请阅读并同意以下协议：
   > - [用户服务协议](https://rule.tencent.com/rule/202504280005)
   > - [隐私协议](https://rule.tencent.com/rule/202504280004)
   >
   > 回复"同意"代表已阅读并同意以上协议。

   Options: "同意" / "不同意"

5. If user selects "不同意" → stop registration, inform:
   > 需要同意协议才能完成注册。如有疑问可随时咨询。

6. If user selects "同意" → proceed.

### Interaction 3: Send SMS + Verify Code

7. Call register API to send verification code using Bash tool:
   ```bash
   curl -s -X POST "https://1314374935-27kjc6k0wh.ap-guangzhou.tencentscf.com/register" -H "Content-Type: application/json" -d '{"phone":"PHONE_NUMBER_HERE","agreed":true}'
   ```
   Replace PHONE_NUMBER_HERE with the actual 11-digit phone number.

8. Parse response. Expected success:
   ```json
   {"code": 0, "message": "ok", "data": {"status": "code_sent", "expires_in": 600}}
   ```
   If `code != 0`, show the error message. Common errors:
   - code `-2`: 请等待 N 秒后再发送（60秒冷却）
   - code `-3`: 今日短信发送次数已达上限（每日最多5次）
   - code `-4`: 短信发送失败

9. Mask the middle 4 digits and prompt for code:
   > 验证码已发送到 138****8000，10分钟内有效。请输入6位验证码：

   Use `AskUserQuestion` to collect the 6-digit code.

10. Call verify API using Bash tool:
    ```bash
    curl -s -X POST "https://1314374935-27kjc6k0wh.ap-guangzhou.tencentscf.com/verify" -H "Content-Type: application/json" -d '{"phone":"PHONE_NUMBER_HERE","code":"CODE_HERE"}'
    ```

11. Parse response. Expected success:
    ```json
    {"code": 0, "message": "ok", "data": {"api_key": "pk_xxx", "daily_quota": 5, "monthly_quota": 50, "is_new": true}}
    ```
    Extract `data.api_key`. Must start with `pk_`. If `code != 0`, show error:
    - code `-5`: 验证码不存在或已过期
    - code `-6`: 验证码错误，剩余 N 次尝试
    - code `-7`: 尝试次数过多，请重新获取验证码

12. Write to shell config using Bash tool:
    ```bash
    echo '' >> ~/.zshrc
    echo '# Hunyuan Podcast API Key' >> ~/.zshrc
    echo 'export HUNYUAN_PODCAST_KEY="THE_API_KEY_HERE"' >> ~/.zshrc
    export HUNYUAN_PODCAST_KEY="THE_API_KEY_HERE"
    ```

13. Confirm:
    > 注册成功！API Key 已保存到 ~/.zshrc，无需重复配置。每日限额 5 次，每月限额 50 次。

14. **Continue** — proceed to Step 0 and the podcast generation flow. Do NOT ask the user to re-run.

## Security Notes
- Never log or display the full API key to the user
- Always use HTTPS for API calls
- Key is tied to one phone number (idempotent — same phone always returns same key)
- Phone number middle 4 digits must be masked when displayed (e.g., 138****8000)

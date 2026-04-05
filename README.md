# 混元播客 Skill（Hunyuan Podcast）

AI 播客生成 Skill，适用于 Claude Code / OpenClaw。输入话题、网页链接，自动生成双人/单人播客音频。

## 功能

- 🎙️ 支持三种模式：快速洞察 / 深度分析 / 辩论
- 🔍 自动联网搜索补充内容
- 🗣️ 多音色选择（梓欣/阿灿）
- 📝 生成字幕和文字稿
- 🆓 免费使用，手机号注册即可

## 安装

### 一键安装（推荐）

```bash
git clone https://github.com/TOTOROLnet/hunyuan-podcast-skill.git ~/.claude/skills/hunyuan-podcast
```

### 手动安装

1. 下载本仓库
2. 将文件放到 `~/.claude/skills/hunyuan-podcast/` 目录下

### 验证安装

重启 Claude Code，输入 `/skills` 查看是否出现 `hunyuan-podcast`。

## 使用

在 Claude Code 或 OpenClaw 中直接说：

```
做一期关于量子计算的播客
```

或：

```
make a podcast about quantum computing
```

### 触发词

中文：`做播客`、`播客`、`生成播客`、`录一期节目`
英文：`podcast`、`make a podcast about`

### 首次使用

会引导你完成注册（手机号 + 短信验证码），全程在终端内完成，无需访问任何网站。

## 目录结构

```
├── SKILL.md                    # Skill 主文件
└── shared/
    ├── authentication.md       # 认证和注册流程
    ├── api-podcast.md          # API 接口文档
    ├── config-pattern.md       # 配置管理
    └── common-patterns.md      # 通用模式（轮询、错误处理等）
```

## 许可

MIT License

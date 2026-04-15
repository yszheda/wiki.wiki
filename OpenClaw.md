* [OpenClaw × Excel 辦公自動化完全指南：AI 報表生成與數據分析](https://www.meta-intelligence.tech/insight-openclaw-excel)
* [OpenClaw Desktop 與 Web UI 完全指南：不用 CLI 也能駕馭 AI 代理](https://www.meta-intelligence.tech/insight-openclaw-desktop)
* [OpenClaw Browser Agent 瀏覽器自動化完全指南：從網頁操作到資料擷取](https://www.meta-intelligence.tech/insight-openclaw-browser-agent)
* [OpenClaw 多 Agent 協作完全指南：SubAgent 與 Agent Teams 實戰](https://www.meta-intelligence.tech/insight-openclaw-multiagent)
* [OpenClaw Subagent 子代理完整指南：任務委派、設定方法與實戰範例](https://www.meta-intelligence.tech/insight-openclaw-subagent)
* [OpenClaw 語音功能指南：ElevenLabs TTS 與 Whisper 語音辨識整合](https://www.meta-intelligence.tech/insight-openclaw-voice)

# channels
## [feishu](https://open.feishu.cn/app)

* https://github.com/m1heng/clawdbot-feishu

## [wecom](https://work.weixin.qq.com/)

* https://github.com/sunnoy/openclaw-plugin-wecom
* [https://zhuanlan.zhihu.com/p/2007918983064613920](openclaw-wechat：给 OpenClaw 加一个企业微信通道)

## wechat-mini-program

* [微信也能用 OpenClaw！腾讯云 IM 手把手教你如何实现](https://mp.weixin.qq.com/s/6iq-w023LGuYr6N9SR_kvw)

# Skills

* https://github.com/VoltAgent/awesome-openclaw-skills
* https://github.com/heilcheng/awesome-agent-skills

* [2026年OpenClaw实时搜索攻略：阿里云+Windows本地部署+搜索引擎深度配置教程](https://developer.aliyun.com/article/1713615)
* [云上OpenClaw的5种正确打开方式，光联网做日报就落后N个版本了](https://www.53ai.com/news/OpenSourceLLM/2026021121649.html)

```
# My skill list
1password
a-stock-analysis
agent-browser
agent-daily-planner
agent-self-reflection
ai-avatar-generation
ai-notes-ofvideo
ai-writing-tropes
aminer-open-academic
architecture-designer
automation-workflows
backtest-expert
baidu-search
blog-writer
brainstorming
clawdefender
clawsec
code
competitor-alternatives
content-strategy
copywriting
creative-thought-partner
critical-article-writer
ddgr
debug-pro
deep-research-pro
deepresearch-conversation
executing-plans
feishu-chat-history
feishu-cron-reminder
feishu-doc
feishu-drive
feishu-perm
feishu-screenshot
feishu-send-file
ffmpeg-video-editor
find-skills
frontend-design
git-essentials
github
http-retry
interview-designer
library-book-monitor
logo-generation
market-research
marketing-ideas
model-usage
multi-search-engine
music-cog
music-generation
office-document-specialist-suite
openai-whisper
openai-whisper-api
ppt-generator
proactive-agent
proposal-writer
research-paper-writer
security-auditor
self-improving
self-improving-agent
seo
seo-audit
seo-content-writer
session-logs
skill-creator
skill-vetter
social-content
social-content-generator
social-media-scheduler
story-cog
summarize
tavily-search
tmux
ui-ux-pro-max
video-frames
voice-reply
writing-assistant
writing-plans
```

## Skill Market
* https://evomap.ai/
* https://openclawmp.cc/

* [又一个神级Agent系统爆火，10分钟登顶ClawHub榜一！](https://javabetter.cn/sidebar/itwanger/ai/evomap-review.html)

# Plugins
* [clawmate](https://github.com/BytePioneer-AI/clawmate)

# ACP Agents
* https://docs.openclaw.ai/tools/acp-agents

## ACP with Claude Code

```
openclaw plugins install @openclaw/acpx

openclaw config set plugins.entries.acpx.enabled true
openclaw config set plugins.entries.acpx.config.permissionMode approve-all
openclaw config set acp.enabled true
openclaw config set acp.dispatch.enabled true
openclaw config set acp.backend acpx
openclaw config set acp.defaultAgent claude

openclaw gateway restart
```

```
/acp doctor
/acp spawn claude --mode persistent --thread auto
```

* [Best way to give OpenClaw agents access to Claude Code / verified skills?](https://www.answeroverflow.com/m/1479945435568406668)

# multiple agents
* [如何在一个OpenClaw中同时养多只龙虾🦞，并打通多个飞书Bot](https://mp.weixin.qq.com/s/3VYLC1Gc2GUfb3MxZ7EZIA)

# Cloud OpenClaw
* [🔥🔥🔥玩转OpenClaw｜云上OpenClaw最全教程合辑](https://cloud.tencent.com/developer/article/2624973)
* [部署OpenClaw（原Moltbot、Clawdbot）镜像](https://help.aliyun.com/zh/simple-application-server/use-cases/quickly-deploy-and-use-openclaw)

# OpenClaw with AI hardware
* https://clawglasses.com/
* [Rokid Glasses 接入 OpenClaw 攻略](https://forum.rokid.com/post/detail/2831)

# other claws...

* https://happyclaw.cc/

## Open source
* [nullclaw: Fastest, smallest, and fully autonomous AI assistant infrastructure written in Zig](https://github.com/nullclaw/nullclaw)
* [MimiClaw: Run OpenClaw on a $5 chip. No OS(Linux). No Node.js. No Mac mini. No Raspberry Pi. No VPS. Hardware agents OS.](https://github.com/memovai/mimiclaw)
* [zeroclaw: Fast, small, and fully autonomous AI assistant infrastructure — deploy anywhere, swap anything 🦀](https://github.com/zeroclaw-labs/zeroclaw)
* ["🐈 nanobot: The Ultra-Lightweight OpenClaw"](https://github.com/HKUDS/nanobot)
* [OpenFang: Open-source Agent OS built in Rust.](https://github.com/RightNow-AI/openfang)
* [maxclaw: OpenClaw-Style Local-First AI Agent in Go - Low-Memory, Private, UI-Ready, Out-of-the-Box](https://github.com/Lichas/maxclaw)
* https://github.com/rcarmo/piclaw

## Commensal 
* [CoPaw by alibaba](https://github.com/agentscope-ai/CoPaw)
* [Kimi Claw](https://kimi-claw.com/)
* [MaxClaw](https://maxclaw.ai/zh/)
* [NVIDIA/NemoClaw](https://github.com/NVIDIA/NemoClaw)
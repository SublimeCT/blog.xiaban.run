---
title: Hermes Agent 初体验
published: 2026-07-22
description: 'Hermes Agent 是由 Nous Research 推出的智能体, 定位是 与你共同成长的智能体'
image: './assets/images/hermes-agent-getting-started/cover.png'
tags: [
  'Hermes',
  'Glm coding plan',
  '配置',
]
category: '教程'
draft: true 
lang: 'zh-CN'
---

## 什么是 Hermes Agent
[Hermes Agent](https://hermes-agent.nousresearch.com/) 是由 `Nous Research` 推出的智能体, 定位是 与你共同成长的智能体

## 安装
```bash
# Linux / macOS / WSL2 / Android (Termux)
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
```

> [!TIP]
> 安装过程中需要使用科学上网, 否则可能安装失败

## 配置 Provider

Provider 指的是大模型的供应商, 例如 `OpenAI` / `Anthropic` / 智谱 或者 中转站

### Glm Coding Plan
因为我只订阅了 `GLM`, 所以这里我们以 [Glm Coding Plan](https://bigmodel.cn/activity/trial-card/XN7FDWQG9S) 为例:

```bash
hermes model

Select provider:
  ↑↓ navigate  ENTER/SPACE select  ESC cancel

   (●) Nous Portal (Everything your agent needs, 300+ models with bundled tool use)
   (○) Fireworks AI (OpenAI-compatible direct model API)
   (○) OpenRouter (Pay-per-use API aggregator)
   (○) Mixture of Agents (named presets; aggregator acts after reference models)
   (○) NovitaAI (Cloud: Model API, Agent Sandbox, GPU Cloud)
   (○) LM Studio (Local desktop app with built-in model server)
   (○) Anthropic (Claude models via API key or Claude Code)
   (○) OpenAI ▸ (Codex CLI or direct OpenAI API)
   (○) Qwen ▸ (Qwen Cloud / DashScope, Coding Plan & Qwen CLI OAuth)
   (○) xAI Grok ▸ (Direct API or SuperGrok / Premium+ OAuth)
   (○) Xiaomi MiMo (MiMo-V2.5 and V2 models: pro, omni, flash)
   (○) Tencent TokenHub (Hy3 Preview via tokenhub.tencentmaas.com)
   (○) NVIDIA NIM (Nemotron models via build.nvidia.com or local NIM)
   (○) GitHub Copilot ▸ (GitHub token API or copilot --acp process)
   (○) Hugging Face Inference Providers
   (○) Google AI Studio (Native Gemini API)
   (○) Google Vertex AI (Gemini via GCP; OAuth2 service account or ADC, GCP billing/quotas)
   (○) DeepSeek (V3, R1, coder, direct API)
 → (○) Z.AI / GLM (Zhipu direct API)
   (○) Kimi / Moonshot ▸ (Coding Plan, Moonshot global & China endpoints)
   (○) StepFun Step Plan (Agent / coding models via Step Plan API)
   (○) MiniMax ▸ (Global, OAuth Coding Plan & China endpoints)
   (○) Ollama Cloud (Cloud-hosted open models, ollama.com)
   (○) Arcee AI (Trinity models, direct API)
   (○) GMI Cloud (Multi-model direct API)
   (○) Kilo Code (Kilo Gateway API)
   (○) OpenCode ▸ (Zen pay-as-you-go or Go subscription)
   (○) AWS Bedrock (Claude, Nova, Llama, DeepSeek; IAM or API key)
   (○) Azure Foundry (OpenAI-style or Anthropic-style endpoint, your Azure AI deployment)
   (○) custom (direct API)
   (○) DeepInfra — 100+ open models, pay-per-use
   (○) Upstage (Solar API)
   (○) Custom endpoint (enter URL manually)
   (○) Configure auxiliary models...
   (○) Leave unchanged

Select Z.AI / GLM endpoint:
  ↑↓ navigate  ENTER/SPACE select  ESC cancel

   (●) Global (https://api.z.ai/api/paas/v4)
   (○) China (https://open.bigmodel.cn/api/paas/v4)
   (○) Global (Coding Plan) (https://api.z.ai/api/coding/paas/v4)
 → (○) China (Coding Plan) (https://open.bigmodel.cn/api/coding/paas/v4)
   (○) Custom proxy URL

Select default model:
  ↑↓ navigate  ENTER/SPACE select  / search  ESC cancel

   (●) glm-4.7
   (○) glm-4.5
   (○) glm-5-turbo
   (○) glm-4.7-flashx
   (○) glm-4.5-air
   (○) glm-4.5-flash
   (○) glm-4.6v
   (○) glm-4.5v
   (○) glm-4.7-flash
 → (○) glm-5.2
   (○) glm-5v-turbo
   (○) glm-5
   (○) glm-5.1
   (○) glm-4.6
   (○) Enter custom model name
   (○) Skip (keep current)
```

选择 `Z.AI / GLM` / `China (Coding Plan)` / `glm-5.2`, 执行 `hermes --tui` 进入:

```bash {1}
hermes --tui                                 (base) 11.2m  三  7月/22 09:36:12 2026

Installing TUI dependencies…

 ██╗  ██╗███████╗██████╗ ███╗   ███╗███████╗███████╗       █████╗  ██████╗ ███████╗███╗   ██╗████████╗
 ██║  ██║██╔════╝██╔══██╗████╗ ████║██╔════╝██╔════╝      ██╔══██╗██╔════╝ ██╔════╝████╗  ██║╚══██╔══╝
 ███████║█████╗  ██████╔╝██╔████╔██║█████╗  ███████╗█████╗███████║██║  ███╗█████╗  ██╔██╗ ██║   ██║
 ██╔══██║██╔══╝  ██╔══██╗██║╚██╔╝██║██╔══╝  ╚════██║╚════╝██╔══██║██║   ██║██╔══╝  ██║╚██╗██║   ██║
 ██║  ██║███████╗██║  ██║██║ ╚═╝ ██║███████╗███████║      ██║  ██║╚██████╔╝███████╗██║ ╚████║   ██║
 ╚═╝  ╚═╝╚══════╝╚═╝  ╚═╝╚═╝     ╚═╝╚══════╝╚══════╝      ╚═╝  ╚═╝ ╚═════╝ ╚══════╝╚═╝  ╚═══╝   ╚═╝
 ⚕ Nous Research · Messenger of the Digital Gods

 ╭─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
 │                                                                                                                                 │
 │  ⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢀⣀⡀⠀⣀⣀⠀⢀⣀⡀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀                                Hermes Agent v0.19.0 (2026.7.20)                                 │
 │  ⠀⠀⠀⠀⠀⠀⢀⣠⣴⣾⣿⣿⣇⠸⣿⣿⠇⣸⣿⣿⣷⣦⣄⡀⠀⠀⠀⠀⠀⠀                                                                                                 │
 │  ⠀⢀⣠⣴⣶⠿⠋⣩⡿⣿⡿⠻⣿⡇⢠⡄⢸⣿⠟⢿⣿⢿⣍⠙⠿⣶⣦⣄⡀⠀                                                                                                 │
 │  ⠀⠀⠉⠉⠁⠶⠟⠋⠀⠉⠀⢀⣈⣁⡈⢁⣈⣁⡀⠀⠉⠀⠙⠻⠶⠈⠉⠉⠀⠀      ▾ Available Tools                                                                          │
 │  ⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣴⣿⡿⠛⢁⡈⠛⢿⣿⣦⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀      browser: browser_back, browser_click, browser_console, browser_get_images, …+6             │
 │  ⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠿⣿⣦⣤⣈⠁⢠⣴⣿⠿⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀      clarify: clarify                                                                           │
 │  ⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠈⠉⠻⢿⣿⣦⡉⠁⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀      code_execution: execute_code                                                               │
 │  ⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠘⢷⣦⣈⠛⠃⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀      cronjob: cronjob                                                                           │
 │  ⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢠⣴⠦⠈⠙⠿⣦⡄⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀      delegation: delegate_task                                                                  │
 │  ⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠸⣿⣤⡈⠁⢤⣿⠇⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀      file: patch, read_file, search_files, write_file                                           │
 │  ⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠉⠛⠷⠄⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀      memory: memory                                                                             │
 │  ⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢀⣀⠑⢶⣄⡀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀      project: project_create, project_list, project_switch                                      │
 │  ⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣿⠁⢰⡆⠈⡿⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀      (and 6 more toolsets…)                                                                     │
 │  ⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠈⠳⠈⣡⠞⠁⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀                                                                                                 │
 │  ⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠈⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀      ▸ Available Skills (73) in 15 categories                                                   │
 │  glm-5.2 · Nous Research             31 tools · 73 skills · /help for commands                                                  │
 │  /Users/xxx/projects/xxx/web         ! 1 commit behind - run hermes update to update                                            │
 │  Session: 69744493                                                                                                              │
 │                                                                                                                                 │
 ╰─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯


 ─ ready │ glm 5.2 │ 50s │ voice off │ 1 session                                                        ─ …xxxx/web (…/taskManagement)
 ❯ Try "refactor the auth module"
```

可以看到已经显示了我们配置的 `glm 5.2`

### 中转站

> [!TIP]
> 由于目前智谱的 `glm coding plan` 只能以 `API` 的形式接入, 但智谱限制了 `API` 并发和调用频率, 在并行处理任务时经常会出现
> ```json
> {"error":{"code":"1305","message":"该模型当前访问量过大，请您稍后再试"}}
> ```
> 所以我们最好还是使用官方的 API 或者中转站, 例如我是用的是 [SevnX](https://www.sevnx.one/register?aff=22UM4L4GBHU3), `1￥ = 1$`, `gpt` 模型 `< 0.1x`
> ![](./assets/images/hermes-agent-getting-started/SevnX-price.png)

由于我使用的 `Agent` 比较多, 这里我直接使用 `CC Switch` 进行设置:

![](./assets/images/hermes-agent-getting-started/SevnX-CC-Switch.png)


## 参考
- [Hermes Agent](https://hermes-agent.nousresearch.com/)
- [Hermes Agent Docs](https://hermes-agent.nousresearch.com/docs/zh-Hans/getting-started/quickstart)

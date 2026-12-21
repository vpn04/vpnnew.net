---
title: "Codex 多模型部署教程｜接入 OpenAI、Claude、Gemini、DeepSeek 和 Qwen"
createTime: 2026/12/21 10:21:00
date: "2026-12-21T10:21:00+08:00"
permalink: /article/codex-model-provider-setup/
tags:
  - Codex
  - Claude
  - Gemini
  - DeepSeek
  - Qwen
  - Ollama
description: "Codex 怎么用 Claude、Gemini、DeepSeek 或 Qwen？提供 OpenAI 登录、DeepSeek 官方直连、OpenRouter 多模型配置和 Ollama 本地部署步骤，附 API Key、模型切换和验证方法。"
keywords: "Codex多模型配置, Codex接入Claude, Codex接入Gemini, Codex接入DeepSeek, Codex Qwen, Codex OpenRouter, Codex Ollama本地部署, Codex config.toml"
head:
  - - meta
    - name: keywords
      content: "Codex多模型配置, Codex接入Claude, Codex接入Gemini, Codex接入DeepSeek, Codex Qwen, Codex OpenRouter, Codex Ollama本地部署, Codex config.toml"
  - - meta
    - property: og:title
      content: "Codex 多模型部署｜Claude、Gemini、DeepSeek 与 Ollama 本地配置"
  - - meta
    - property: og:description
      content: "从 API Key、Responses API 和 config.toml 到模型切换，一步步跑通云端模型或本地 Qwen。"
  - - script
    - type: application/ld+json
    - |
      {
        "@context": "https://schema.org",
        "@type": "FAQPage",
        "mainEntity": [
          {
            "@type": "Question",
            "name": "能把 Claude 或 Gemini 的 API Key 直接填到 Codex 的 OpenAI 登录里吗？",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "OpenAI 登录使用 OpenAI 签发的凭据。想在 Codex 里用 Claude 或 Gemini，可使用支持相应模型和 Responses API 的网关，并在该提供商的配置里使用它签发的 API Key。"
            }
          },
          {
            "@type": "Question",
            "name": "DeepSeek 接入 Codex 需要经过 OpenRouter 吗？",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "DeepSeek 已提供官方 Responses API，可以使用 DeepSeek 自己签发的 API Key 和官方地址直接配置。OpenRouter 适合想用同一个账户切换多个模型的读者。"
            }
          },
          {
            "@type": "Question",
            "name": "用 Ollama 运行 Codex，怎么确认模型在本机运行？",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "启动时选择已经下载的本地模型，核对 Ollama 地址指向本机，并在一次请求后用 ollama ps 检查加载的模型。还要确认本次任务启用的插件和工具是否会访问外网。"
            }
          }
        ]
      }
---

Codex CLI 可以用 OpenAI 模型，也能通过自定义提供商调用其他模型。第一次配，按需求选一条就够了：用 **OpenAI** 走原生登录，用 **DeepSeek** 可走官方接口，要在 **Claude、Gemini 和 Qwen** 之间换着用可以先用 OpenRouter。希望模型跑在自己电脑上，就从 **Ollama + 本地 Qwen** 开始。

<!-- more -->

先用 `codex --version` 确认 CLI 已安装。第一次接触 Codex，可以从[安装和第一次改文件教程](/article/codex-install-guide/)开始。已经装好的读者可跳到 [OpenAI](#openai)、[DeepSeek 官方接口](#deepseek)、[OpenRouter 多模型](#openrouter)、[Ollama 本地部署](#ollama)或[接入验证](#verify)。

连接云端模型时，最好先用一条真实请求检查稳定性。有下载、登录、连接超时问题，或需要一条日常可用的备用线路，可以先看本站主推的 **[2026年翻墙机场推荐评测｜稳定便宜VPN机场排行榜（高性价比科学上网工具长期更新）](/vpn-recommend/)**，结合自己的运营商试用，核对 API 的流式回复能否完整返回。

## 📌 接入前先弄清三个字段 {#routing}

| 配置 | 应该填什么 | 常见填法错误 |
| --- | --- | --- |
| `model_provider` | Codex 内置提供商 ID，或你在配置里定义的 ID | 填成 Claude、Qwen 的具体型号 |
| `base_url` | API 的基础地址，Codex 会请求该地址下的 Responses 路径 | 填成网页聊天地址或完整的 `/chat/completions` 路径 |
| `model` | 按各自平台填写模型 ID | 拿着网关的 `厂商/模型` 去请求官方直连接口，或漏掉网关所需的厂商前缀 |

**Codex 的自定义模型提供商使用 Responses API。** 看到「兼容 OpenAI」时，接着确认是否支持 Responses、流式输出和工具调用。比如 Claude 和 Gemini 的 OpenAI SDK 兼容页面使用 `chat.completions` 示例。只知道这个旧接口能用，无法判断 Codex 能否接入。 [Codex 提供商配置参考](https://learn.chatgpt.com/docs/config-file/config-reference) · [Claude SDK 兼容文档](https://platform.claude.com/docs/en/cli-sdks-libraries/libraries/openai-sdk) · [Gemini SDK 兼容文档](https://aistudio.google.com/docs/openai)

### 配置文件在哪里？

- **Windows** 默认在 `%USERPROFILE%\.codex\config.toml`。在 VS Code 里可通过 Codex 设置打开配置文件。
- **macOS、Linux 和 Codespaces** 默认在 `~/.codex/config.toml`。如果你设置过 `CODEX_HOME`，就到该环境变量指向的位置找。
- **使用多个提供商** 时，把提供商定义放在用户配置，再用 `名称.config.toml` 文件保存每条线路的选择。本文使用新版 CLI 的 `codex --profile 名称`。来自旧版的 `[profiles.名称]` 配置先按官方说明迁移。

操作前可以把已有的 `config.toml` 复制一份作备份。编辑时同名 TOML 表只保留一份，独立 Profile 和主配置放在同一个 Codex 目录里。 [Codex 配置位置、优先级和 Profile](https://learn.chatgpt.com/docs/config-file/config-basic) · [Profile 格式与旧版迁移](https://learn.chatgpt.com/docs/config-file/config-advanced#profiles)

## 🔑 方式一：使用 OpenAI 原生模型 {#openai}

已有可用的 ChatGPT 账号，可以先运行 `codex login` 授权，再在 Codex 界面输入 `/model` 看当前账号开放的型号。想按 OpenAI API 项目用量结算，在官方控制台创建 API Key 后，用 `codex login --with-api-key` 从标准输入登录。 [OpenAI API Key 控制台](https://platform.openai.com/api-keys) · [Codex 登录方式说明](https://learn.chatgpt.com/docs/auth)

**Windows PowerShell**

~~~powershell
$apiKey = Read-Host 'OpenAI API Key' -AsSecureString
[System.Net.NetworkCredential]::new('', $apiKey).Password | codex login --with-api-key
Remove-Variable apiKey
codex login status
~~~

**macOS 或 Linux 的 Bash / Zsh**

~~~bash
printf 'OpenAI API Key: '
read -rs codex_api_key
printf '\n'
printf '%s' "$codex_api_key" | codex login --with-api-key
unset codex_api_key
codex login status
~~~

把真实 Key 留在登录流程或密钥管理工具里。换回 ChatGPT 账号授权时，用 `codex logout` 退出当前登录，再执行 `codex login`。查当前 OpenAI 各模型能力和可用性，优先看账号的 `/model` 列表和官方文档。 [OpenAI 模型指南](https://developers.openai.com/api/docs/guides/latest-model)

## 🐋 方式二：DeepSeek 官方 Responses API 直连 {#deepseek}

DeepSeek 为 Codex 提供官方适配，文档中的基础地址是 `https://api.deepseek.com`，可用型号包括 `deepseek-flash` 和 `deepseek-v4-pro`。下面用 Flash 做第一次短任务，使用 `env_key` 从当前终端读取密钥。基础读写完成后，再考虑安装官方配置工具获取额外的模型元数据和搜索配置。 [DeepSeek Responses API](https://api-docs.deepseek.com/guides/responses_api/) · [DeepSeek 官方 Codex 集成](https://api-docs.deepseek.com/quick_start/agent_integrations/codex/)

1. 到 [DeepSeek 开放平台](https://platform.deepseek.com/)创建 API Key，检查账户是否能正常调用 API。
2. 在用户的 `config.toml` 里添加下列提供商定义。如果已有同名表，就编辑原来的表。

~~~toml
[model_providers.deepseek]
name = "DeepSeek"
base_url = "https://api.deepseek.com"
wire_api = "responses"
env_key = "DEEPSEEK_API_KEY"
~~~

3. 同目录下创建 `deepseek.config.toml`，里面只放当前线路的两个默认值。

~~~toml
model_provider = "deepseek"
model = "deepseek-flash"
~~~

4. 在终端设置 Key，再从练习目录启动。打开其他终端时，按需重新输入。

~~~powershell
$apiKey = Read-Host 'DeepSeek API Key' -AsSecureString
$env:DEEPSEEK_API_KEY = [System.Net.NetworkCredential]::new('', $apiKey).Password
Remove-Variable apiKey
codex --profile deepseek --sandbox read-only
~~~

macOS、Linux 可以用这组命令：

~~~bash
printf 'DeepSeek API Key: '
read -rs DEEPSEEK_API_KEY
printf '\n'
export DEEPSEEK_API_KEY
codex --profile deepseek --sandbox read-only
~~~

进入后用 `/status` 看配置和模型，再发一个实际的读文件任务。只想临时改用 Pro，启动时加 `-m deepseek-v4-pro`。使用 API Key 模式时，模型目录、上下文信息或部分增强功能以当前配置为准。

## 🌐 方式三：OpenRouter 接 Claude、Gemini 和 Qwen {#openrouter}

希望几个厂商的模型都从同一个账户调用，可以用 OpenRouter 路由。OpenRouter 为 Codex 提供专门的 Responses 接入说明。使用前确认项目允许把提示词、相关文件片段和工具结果发送到这个网关及它选择的模型提供方。 [OpenRouter Codex 配置指南](https://openrouter.ai/blog/tutorials/codex-cli-openrouter/) · [OpenRouter Responses API 文档](https://openrouter.ai/docs/api/reference/responses/overview)

### 1. 添加 OpenRouter 提供商

在 [OpenRouter Key 页面](https://openrouter.ai/keys)建 Key。编辑用户的 `config.toml`，先加基础定义，再加与你当前系统对应的 `auth` 小节。基于命令的认证可配合模型目录刷新。

~~~toml
[model_providers.openrouter]
name = "OpenRouter"
base_url = "https://openrouter.ai/api/v1"
wire_api = "responses"
~~~

**Windows PowerShell 对应的 TOML 小节**

~~~toml
[model_providers.openrouter.auth]
command = "powershell"
args = ["-NoProfile", "-Command", "Write-Output $env:OPENROUTER_API_KEY"]
~~~

**macOS、Linux 或 Codespaces 对应的 TOML 小节**

~~~toml
[model_providers.openrouter.auth]
command = "sh"
args = ["-c", 'printf "%s" "$OPENROUTER_API_KEY"']
~~~

### 2. 建一个默认使用 Claude 的 Profile

在同目录新建 `openrouter.config.toml`。示例型号是 OpenRouter 目录中的实际 ID，若在你的账号下不可用，可打开目录复制能用的完整 ID。 [OpenRouter 模型目录](https://openrouter.ai/models)

~~~toml
model_provider = "openrouter"
model = "anthropic/claude-sonnet-4.6"
~~~

### 3. 在同一个终端输入 Key 并启动

**Windows PowerShell**

~~~powershell
$apiKey = Read-Host 'OpenRouter API Key' -AsSecureString
$env:OPENROUTER_API_KEY = [System.Net.NetworkCredential]::new('', $apiKey).Password
Remove-Variable apiKey
codex --profile openrouter --sandbox read-only
~~~

**macOS 或 Linux 的 Bash / Zsh**

~~~bash
printf 'OpenRouter API Key: '
read -rs OPENROUTER_API_KEY
printf '\n'
export OPENROUTER_API_KEY
codex --profile openrouter --sandbox read-only
~~~

### 4. 换 Gemini、DeepSeek 或 Qwen

保持同一个 Profile，只改模型 ID。进入会话后可以试 `/model`，或退出后用 `-m` 指定要对照的型号。跑多步工具任务前，先用下文的文件读写测试验证。

~~~text
codex --profile openrouter -m google/gemini-3.1-pro-preview --sandbox read-only
codex --profile openrouter -m deepseek/deepseek-v3.2 --sandbox read-only
codex --profile openrouter -m qwen/qwen3-coder --sandbox read-only
~~~

核对示例型号与当前选项。 [Claude Sonnet 4.6](https://openrouter.ai/anthropic/claude-sonnet-4.6) · [Gemini 3.1 Pro Preview](https://openrouter.ai/google/gemini-3.1-pro-preview) · [DeepSeek V3.2](https://openrouter.ai/deepseek/deepseek-v3.2) · [Qwen3 Coder](https://openrouter.ai/qwen/qwen3-coder)

执行一次任务后，打开 OpenRouter 的 Activity 页面对照型号、请求时间和用量。OpenRouter 的花费从该平台账户结算。换回默认 OpenAI 会话时，确认用户配置的默认提供商为 OpenAI，再直接启动 Codex。 [OpenRouter 的 Codex 使用与账单核对](https://openrouter.ai/blog/tutorials/codex-cli-openrouter/)

## 🖥 方式四：Ollama 本地部署 Qwen {#ollama}

在要运行模型的电脑上安装并启动 Ollama。假如 Codex 跑在远程 Codespace，`localhost` 指的是 Codespace，而非你桌边的电脑。第一次部署，把 Codex 和 Ollama 放在同一台机器上最好排查。 [Ollama 官方安装入口](https://ollama.com/download) · [Ollama 的 Codex 集成](https://docs.ollama.com/integrations/codex)

先检查磁盘与内存，再挑支持工具调用的本地模型。下面用 `qwen3-coder:30b` 作例子。Ollama 模型页列出的下载尺寸约为 19 GB，运行时还要考虑上下文占用的内存或显存。硬件吃紧时，选更小的工具调用模型，按本机实际情况做一个短任务。

~~~text
ollama --version
ollama pull qwen3-coder:30b
ollama list
ollama launch codex
~~~

启动菜单里选已下载的本地模型。也可以在终端明确指定 Ollama 和型号：

~~~text
codex --oss --local-provider ollama -m qwen3-coder:30b --sandbox read-only
~~~

Ollama 建议为 Codex 使用至少约 64K token 的上下文。较大的上下文需要更多内存或显存。任务长、输出突然截断时，先查 Ollama 设置与模型支持的上下文，缩小要读的文件范围再试。模型在处理请求时，可以另开终端用 `ollama ps` 确认加载了哪个模型。 [Ollama 上下文设置](https://docs.ollama.com/context-length) · [Qwen3-Coder 本地模型与尺寸](https://ollama.com/library/qwen3-coder)

## 🧪 接入后怎么确认不是只会聊天？ {#verify}

找一个无账号信息的练习目录，创建 `probe.txt`，写入 `codex-routing-check-42`。第一次用只读权限，按顺序做三项检查：

1. **看模型和提供商。** 输入 `/status` 查看当前型号和工作目录。云端再对照服务商后台的请求时间，本地再看 `ollama ps`。
2. **读出真实内容。** 发「读取当前目录的 probe.txt，原样返回第一行，并告诉我读了哪个文件」。模型要答出文件里的值，才继续测写入。
3. **做一次可检查的修改。** 退出后，把当前工作区的权限改成 `workspace-write` 再启动同一 Profile。在练习目录里只让它在 `probe.txt` 末尾追加 `verified`，然后在终端打开文件核对。

比较两个模型时，用同一个测试文件的原始版本、同一条指令和相同权限。记录「能否查到文件、内容是否正确、是否只改目标文件」。这样看得出工具调用差异，也能观察两家的账单或本机资源用量。

## 🔧 常见报错怎么看 {#errors}

| 表现 | 优先核对 |
| --- | --- |
| `401`、`Missing environment variable` | Key 是否由当前提供方签发，是否在**启动 Codex 的终端**里设置。 |
| `404`、`model_not_found` | 区分「接口路径不存在」和「型号不存在」。检查 `base_url`，再从对应平台复制完整模型 ID。 |
| `429`、额度提示 | 查看服务商返回的具体错误、账户余额和速率限制。 |
| 设置了提供商，打开却还是旧模型 | 核对用户配置与 Profile 文件位置、`--profile` 参数、启动环境和现有配置中的覆盖项。 |
| 可以回答问题，读文件或修改时失败 | 先核对工作区权限。权限正常时，再看所选模型、提供方是否支持 Responses 的多轮工具调用。 |
| 安装、登录、调用在不同阶段超时 | 分开测试安装源、认证页面和 API。确认为线路波动时，用同一模型和同一个短任务在候选网络上对照。 [查看机场套餐与风险对比表](/vpn-recommend/#airport-shortlist) |

## ❓常见问题解答 {#faq}

### 能把 Claude 或 Gemini 的 API Key 直接填到 Codex 的 OpenAI 登录里吗？

OpenAI 登录使用 OpenAI 签发的凭据。想在 Codex 里用 Claude 或 Gemini，可使用支持相应模型和 Responses API 的网关，并在该提供商的配置里使用它签发的 API Key。

### DeepSeek 接入 Codex 需要经过 OpenRouter 吗？

DeepSeek 已提供官方 Responses API，可以使用 DeepSeek 自己签发的 API Key 和官方地址直接配置。OpenRouter 适合想用同一个账户切换多个模型的读者。

### 用 Ollama 运行 Codex，怎么确认模型在本机运行？

启动时选择已经下载的本地模型，核对 Ollama 地址指向本机，并在一次请求后用 ollama ps 检查加载的模型。还要确认本次任务启用的插件和工具是否会访问外网。

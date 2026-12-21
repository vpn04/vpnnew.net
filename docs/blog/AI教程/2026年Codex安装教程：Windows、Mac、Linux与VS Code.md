---
title: "2026 年 Codex 安装教程｜Windows、Mac、Linux 和 VS Code，跑通第一次改代码"
createTime: 2026/12/21 10:20:00
date: "2026-12-21T10:20:00+08:00"
permalink: /article/codex-install-guide/
tags:
  - Codex
  - ChatGPT
  - AI教程
  - VS Code
description: "Codex 怎么安装和登录？按 Windows、macOS、Linux、VS Code 和 Codespaces 分步配置，解决命令找不到、浏览器登录回不来等问题，并用练习目录验证第一次修改。"
keywords: "Codex安装教程, Codex CLI, Windows安装Codex, Mac安装Codex, Linux安装Codex, VS Code Codex插件, Codespaces Codex, Codex登录失败"
head:
  - - meta
    - name: keywords
      content: "Codex安装教程, Codex CLI, Windows安装Codex, Mac安装Codex, Linux安装Codex, VS Code Codex插件, Codespaces Codex, Codex登录失败"
  - - meta
    - property: og:title
      content: "2026 年 Codex 安装教程｜从登录到第一次改代码"
  - - meta
    - property: og:description
      content: "Windows、macOS、Linux 和 VS Code 的安装入口、账号登录、验证码登录和首次文件修改验证。"
  - - script
    - type: application/ld+json
    - |
      {
        "@context": "https://schema.org",
        "@type": "FAQPage",
        "mainEntity": [
          {
            "@type": "Question",
            "name": "Windows 安装 Codex 一定要用 WSL 吗？",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Codex CLI 可以在 Windows PowerShell 中运行。项目如果已经放在 WSL 或依赖 Linux 工具，就在对应的 Linux 环境内安装并运行。"
            }
          },
          {
            "@type": "Question",
            "name": "VS Code 装了 Codex 扩展，还需要单独装 CLI 吗？",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "只用 VS Code 侧栏时，可以直接安装扩展并登录。想在终端里运行 codex 命令，再单独安装 CLI。"
            }
          },
          {
            "@type": "Question",
            "name": "在 Codespaces 里执行 codex，为什么本机安装不算数？",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Codespaces 的终端运行在远程环境里。终端命令需要安装在 Codespace 中，登录也要在那里确认，可以使用 Codex 的设备验证码登录。"
            }
          }
        ]
      }
---

Windows 用户可以直接在 **PowerShell** 装 Codex，Mac 和 Linux 用户从终端安装。平时在 **VS Code** 写代码，也可以先装官方扩展，从侧栏试用。装好后先跑 `codex --version` 和 `codex login status`，再让它读一个自己创建的文件。这三步能分别确认程序、账号和项目目录。

<!-- more -->

按你手边的设备跳转至 [Windows](#windows)、[macOS 和 Linux](#mac-linux)、[VS Code 与 Codespaces](#vscode)、[登录排查](#login)或[第一次改文件](#first-task)。

如果安装下载、浏览器授权和终端请求都出现超时，可以先用日常网络做对照。有长期用 Codex、ChatGPT 或其他云上 AI 工具的需求，本站主推的对比榜整理了价格、流量、客户端兼容和晚高峰验证方法。**[2026年翻墙机场推荐评测｜稳定便宜VPN机场排行榜（高性价比科学上网工具长期更新）](/vpn-recommend/)**

## 📌 先选适合自己的安装入口 {#choose-client}

| 平时怎么写代码 | 先装哪个 | 安装成功看什么 |
| --- | --- | --- |
| 在 PowerShell、终端里跑 Git 和测试 | Codex CLI | `codex --version` 能输出版本，启动后可确认当前目录 |
| 在 VS Code 里边看文件边改 | Codex 扩展 | 侧栏能打开 Codex，登录后能对选中的文件提问 |
| 用 Codespaces、WSL 或 SSH 开发 | 在项目所在的远程或 Linux 环境装 CLI | 在**那一侧**的终端能找到 `codex`，看到的是同一份项目文件 |

CLI 可以用官方独立安装器。已经用 Node.js 管理命令行工具，可以用 npm，Mac 用户也可以用 Homebrew。选一条装，后面升级继续用同一条，方便查清系统实际先找到哪个版本。 [OpenAI Codex CLI 安装说明](https://learn.chatgpt.com/docs/codex/cli) · [OpenAI Codex 官方仓库](https://github.com/openai/codex#installing-and-running-codex-cli)

## 💻 Windows 安装 Codex CLI {#windows}

### 已装 Node.js，用 npm 安装

在 PowerShell 里执行。前两行能看到版本，再运行第三行。还没有 Node.js 的读者可从官网下载 LTS 版，装完重新开一个 PowerShell。 [Node.js 官方下载](https://nodejs.org/en/download)

~~~powershell
node --version
npm.cmd --version
npm.cmd install -g @openai/codex@latest
codex --version
~~~

`npm.cmd` 是 Windows 的命令包装器。假如安装成功，但 PowerShell 提示 `codex.ps1 cannot be loaded`，先试 `codex.cmd --version`。这条能输出版本的话，本文后续的 `codex` 命令也可以用 `codex.cmd` 执行。

### 想用独立安装器

OpenAI 还提供 Windows PowerShell 安装脚本。公司电脑对脚本有限制时，先核对管理员允许的安装渠道。把官方脚本下载到当前用户的临时目录，确认来源和内容后再执行。 [OpenAI 官方安装脚本说明](https://github.com/openai/codex#installing-and-running-codex-cli)

~~~powershell
$installer = Join-Path $env:TEMP 'openai-codex-install.ps1'
Invoke-WebRequest -Uri 'https://chatgpt.com/codex/install.ps1' -OutFile $installer
Get-Content -LiteralPath $installer -TotalCount 30
powershell -NoProfile -ExecutionPolicy Bypass -File $installer
~~~

上面最后一行的执行策略作用于这一次 PowerShell 进程。安装结束后，新开 PowerShell 再运行 `codex --version`。也可以用 `Get-Command codex -All` 查看是否有多个安装路径。

## 🍎 macOS、Linux 和 WSL 安装 {#mac-linux}

装了 Homebrew 的 Mac，可以打开「终端」运行：

~~~bash
brew install --cask codex
codex --version
~~~

Linux 或没有 Homebrew 的 Mac，可以下载 OpenAI 的独立安装脚本，再用 `sh` 执行。WSL 用户切到自己的 Linux 发行版终端后使用这组命令。

~~~bash
install_dir=$(mktemp -d)
curl -fL https://chatgpt.com/codex/install.sh -o "$install_dir/install.sh" && sh "$install_dir/install.sh"
codex --version
~~~

如果安装程序提示把某个目录加入 `PATH`，按它输出的路径处理，重新开终端再用 `command -v codex` 确认。平时已经用 npm 的读者，可以执行 `npm install -g @openai/codex@latest`。 [Codex CLI 官方安装和更新命令](https://learn.chatgpt.com/docs/codex/cli)

## 🧩 VS Code 扩展怎么安装？Codespaces 在哪里装？ {#vscode}

1. **先打开项目。** 在 VS Code 里用「文件 → 打开文件夹」打开练习目录或一个自己维护的项目。
2. **安装官方扩展。** 打开扩展面板，搜 `openai.chatgpt`，或者从官方市场页面点安装。核对发布者为 OpenAI。 [OpenAI 的 Codex 扩展](https://marketplace.visualstudio.com/items?itemName=openai.chatgpt)
3. **在侧栏打开 Codex 并登录。** 完成弹出的浏览器授权后返回编辑器。展开左侧资源管理器，点开一个普通文本文件，向 Codex 提问「这份文件写了什么？请先不要修改」。
4. **确认文件位置。** 如果 VS Code 左下角显示连接到 Codespaces 或 WSL，集成终端就在远程或 Linux 环境里。想在该终端运行 CLI，就在那里按上面的 Linux 步骤安装。打开扩展详情时也留意界面提示的安装位置。 [Codex IDE 扩展指南](https://learn.chatgpt.com/docs/codex/ide)

只打算使用侧栏，到第 3 步已足够。下面的登录和练习主要用 CLI 演示，提问和检查文件的做法同样适用于编辑器。

## 🔑 登录 ChatGPT 或使用 API Key {#login}

### 电脑上有浏览器

运行下面的命令，选 **Sign in with ChatGPT**，按浏览器里的提示授权，回到原终端再检查登录状态。

~~~text
codex login
codex login status
~~~

账号或组织工作区能用哪些模型，以登录后实际显示为准。浏览器页面能打开、终端收到登录结果、模型成功回复，是三个不同的检查点。 [Codex 认证方式](https://learn.chatgpt.com/docs/auth)

### Codespaces、远程服务器或浏览器回调失败

先在 ChatGPT 的安全设置中查看设备验证码登录是否可用，组织工作区由管理员控制相关权限。然后在运行 Codex 的那台机器上执行：

~~~text
codex login --device-auth
codex login status
~~~

打开终端显示的官方页面，输入该次登录产生的验证码。浏览器做完授权后，看**原来的终端**是否显示成功。设备验证码只用于你自己刚发起的请求。 [远程设备与验证码登录](https://learn.chatgpt.com/docs/auth#login-on-headless-devices)

如果你希望使用 OpenAI API 计费，CLI 也支持 API Key 登录。Key 由 API 项目签发，费用和额度按该 API 项目计算。准备、输入和验证方式见[Codex 接入各大模型的配置教程](/article/codex-model-provider-setup/)。

## 🧪 第一次让 Codex 读文件、改文件 {#first-task}

选一个你能随时清理的小目录。先建立一个只写着 `Codex demo` 的 README，再从这个目录启动。

**Windows PowerShell**

~~~powershell
$demo = Join-Path $env:TEMP ('codex-demo-' + [guid]::NewGuid().ToString('N'))
New-Item -ItemType Directory -Path $demo | Out-Null
Set-Location -LiteralPath $demo
Set-Content -LiteralPath README.md -Value '# Codex demo' -Encoding utf8
codex --sandbox read-only
~~~

**macOS、Linux 或 Codespaces**

~~~bash
demo_dir=$(mktemp -d)
cd "$demo_dir"
printf '# Codex demo\n' > README.md
codex --sandbox read-only
~~~

第一次只读，进入后发一条具体的任务：

~~~text
读取当前目录的 README.md，原样告诉我第一行标题，并说明你读取的是哪个文件。不要修改文件。
~~~

能读出 `# Codex demo` 就说明这次会话已经跑通。可以在交互界面输入 `/status` 核对目录、模型和当前权限。退出后还在原来的练习目录，再执行 `codex --sandbox workspace-write`，尝试一次小改动：

~~~text
只修改 README.md。保留原标题，在下面另起一段加入“用 Codex 完成第一次文件修改。”。改完告诉我改了哪个文件。
~~~

退出 Codex，用 PowerShell 的 `Get-Content README.md` 或 Bash 的 `cat README.md` 检查结果。回到真实仓库工作时，可以先看 `git status --short` 确认起始状态，改完再用 `git diff` 检查已跟踪文件，用 `git status --short` 看有没有意外的新增文件。 [Codex CLI 命令与参数](https://learn.chatgpt.com/docs/developer-commands?surface=cli)

## 🔧 安装成功却用不了，按报错找原因 {#troubleshooting}

| 看到什么 | 先检查什么 |
| --- | --- |
| `codex` 不是命令或返回 `command not found` | 新开终端并检查 `PATH`。如果是在 WSL 或 Codespaces 里面报错，在对应环境单独安装。 |
| npm 下载卡住，版本都没有输出 | 先分清是 npm 源连接问题，还是安装后的路径问题。可以用 `npm ping` 验证当前 npm 源是否可达。 |
| 浏览器授权完成，CLI 还在等 | 在原终端检查状态。远程机器或本地回调受阻时，优先试官方的设备验证码登录。 |
| 回复 `401`、提示额度或 `429` | 检查登录方式、API 项目额度或速率限制。先记下报错原文，再决定是否需要重新登录。 |
| 文件能读但写不了 | 用 `/status` 核对所在目录和权限。把练习文件放在允许写入的工作区，避免在系统目录测试。 |
| 登录通过，发任务仍超时或回复反复断开 | 用同一个目录和同一个短问题比较一次替代网络。网页能打开，只能说明浏览器当前的连接可用，终端可能走的是另一条路径。 |

确认故障出在网络时，可以用主榜的客户端、短周期套餐和测试条件筛选候选。购买前先试三件事：安装源能否下载、CLI 登录能否完成、实际请求能否完整返回。服务可用地区和账号条件以官方说明为准。 [查看机场套餐与风险对比表](/vpn-recommend/#airport-shortlist)

## ❓常见问题解答 {#faq}

### Windows 安装 Codex 一定要用 WSL 吗？

Codex CLI 可以在 Windows PowerShell 中运行。项目如果已经放在 WSL 或依赖 Linux 工具，就在对应的 Linux 环境内安装并运行。

### VS Code 装了 Codex 扩展，还需要单独装 CLI 吗？

只用 VS Code 侧栏时，可以直接安装扩展并登录。想在终端里运行 codex 命令，再单独安装 CLI。

### 在 Codespaces 里执行 codex，为什么本机安装不算数？

Codespaces 的终端运行在远程环境里。终端命令需要安装在 Codespace 中，登录也要在那里确认，可以使用 Codex 的设备验证码登录。

## 📌 下一步 {#next}

第一次改动能在文件里核对后，再打开你平时维护的项目。想切换模型或部署本地推理，可以接着看[Codex 接入 OpenAI、Claude、Gemini、DeepSeek 和 Qwen 的配置教程](/article/codex-model-provider-setup/)。

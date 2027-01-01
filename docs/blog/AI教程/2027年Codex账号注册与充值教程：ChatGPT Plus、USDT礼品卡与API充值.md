---
title: "2027 年 Codex 账号注册与充值教程｜免费登录、开通 Plus、用 USDT 买 ChatGPT 礼品卡"
createTime: 2027/01/01 18:58:10
date: "2027-01-01T18:58:10+08:00"
permalink: /article/codex-signup-billing/
tags:
  - Codex
  - ChatGPT
  - AI教程
  - ChatGPT Plus
  - 礼品卡
description: "Codex 怎么注册账号、免费登录和充值？从 VS Code、CLI 登录讲到 ChatGPT Plus / Pro 订阅、USDT 购买美国版礼品卡、PIN 兑换、Codex 用量加购及 OpenAI API 充值，附差额计算器和扣款排查步骤。"
keywords: "Codex账号注册, Codex怎么充值, Codex免费额度, ChatGPT Plus订阅, ChatGPT礼品卡兑换, USDT买ChatGPT礼品卡, Codex用量充值, OpenAI API充值"
head:
  - - meta
    - name: keywords
      content: "Codex账号注册, Codex怎么充值, Codex免费额度, ChatGPT Plus订阅, ChatGPT礼品卡兑换, USDT买ChatGPT礼品卡, Codex用量充值, OpenAI API充值"
  - - meta
    - property: og:title
      content: "2027 年 Codex 注册与充值教程｜免费登录、Plus 订阅和礼品卡兑换"
  - - meta
    - property: og:description
      content: "选对登录方式，查清钱包余额、Codex 用量和 API 账单。附美国版 ChatGPT 礼品卡购买条件、差额计算器与到账检查步骤。"
  - - script
    - type: application/ld+json
    - |
      {
        "@context": "https://schema.org",
        "@type": "FAQPage",
        "mainEntity": [
          {
            "@type": "Question",
            "name": "已经有 ChatGPT 账号，使用 Codex 还要重新注册吗？",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "不用。打开 Codex，选「Sign in with ChatGPT」，用原来的登录方式授权。先核对账号和工作区，再查看可用额度。"
            }
          },
          {
            "@type": "Question",
            "name": "Codex 可以免费用吗？",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Free 和 Go 都包含一定的 Codex 用量，额度和可用功能因套餐而异。可以先在 CLI 或 VS Code 里试一个小任务，Codex Cloud 另有套餐和工作区要求。"
            }
          },
          {
            "@type": "Question",
            "name": "能直接用 USDT 给 Codex 充值吗？",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "本文的 USDT 付款发生在礼品卡商店。符合美国购卡与兑换条件的用户拿到 PIN 后，还要在 ChatGPT 网页兑换，再选择订阅或购买可用的用量额度。"
            }
          },
          {
            "@type": "Question",
            "name": "ChatGPT 礼品卡兑换成功，账号为什么还是 Free？",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "兑换只增加钱包余额。打开网页端的升级方案，选择套餐，核对抵扣金额并完成订阅。若已有扣款记录，先查登录账号、工作区和原购买平台，别重复下单。"
            }
          },
          {
            "@type": "Question",
            "name": "买了 ChatGPT Plus，为什么 Codex 还提示 API 余额不足？",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "在运行 Codex 的终端执行 codex login status。若使用 API Key，费用记在对应的 API 组织。想用 Plus 套餐内的额度，先退出原登录，再通过 ChatGPT 授权。"
            }
          }
        ]
      }
---

第一次打开 Codex，看到「Sign in with ChatGPT」和「Use API Key」两个选项，点哪个？**已经有 ChatGPT 账号就选第一个，免费账号也能先试。** 点了第二个，即使你已经买了 Plus，这次任务也会走 API 账单。

<!-- more -->

再说个容易让人以为没到账的情况。20 美元的礼品卡兑完了，账单里多了 20 美元，头像下面却还写着 Free。钱去哪儿了？它还在钱包里，等你选套餐、确认抵扣。手里已经有卡的，可以直接跳到兑换那一节。

[注册账号](#signup) · [登录 Codex](#login) · [开通 Plus / Pro](#subscribe) · [USDT 买礼品卡](#gift-card) · [兑换 PIN](#redeem) · [给 Codex 加额度](#credits) · [API 充值](#api) · [扣款后排查](#trouble)

## 📌 Codex 充值入口在哪？先看你用哪种方式登录 {#choose}

| 你现在想做什么 | 从哪里操作 | 做完看哪里 |
| --- | --- | --- |
| 第一次用 Codex，想试试写代码 | [ChatGPT 官网](https://chatgpt.com/)注册，回 Codex 用 ChatGPT 登录 | 在空文件夹里试一次读取文件 |
| 想按月开通 Plus 或 Pro | ChatGPT 网页 → 头像 → 升级方案 | 当前套餐和下次扣费日期 |
| 手上有一张 OpenAI ChatGPT 礼品卡 | [ChatGPT 官方兑换页](https://chatgpt.com/redeem) | 设置 → 账单 → 钱包余额（美元） |
| 套餐用量耗尽，今天还想继续干活 | ChatGPT 设置 → 用量，查看能否购买 Credits | 可用额度和重置时间 |
| 自己的程序或 Codex 用 API Key 调用 | [OpenAI API 账单页](https://platform.openai.com/account/billing) | 对应组织的预付额度和用量 |

如果连登录页都刷不出来，先别买卡。平时用 Codex 写代码，我更看重长回复能不能跑完、晚上会不会频繁重连。选线路时，下面两张表可以搭着看。

- **[2027年翻墙机场推荐评测｜稳定便宜VPN机场排行榜（高性价比科学上网工具长期更新）](/vpn-recommend/)**：先看入门月付、试用和客户端支持，挑出在你电脑上方便测试的两三家。
- **[全网最全推荐！2027翻墙机场性能与价格对比榜,实测百家机场：哪家最稳？哪家最便宜？（持续更新）](/airport/jichangpk/)**：再对照测速时间、运营商和套餐周期。年付折算的月均价，跟今天要付出去的钱往往差不少。

::: caution 先确认所在地，再考虑付款
截至 2027 年 1 月 1 日，中国大陆未列入 [OpenAI 支持的国家和地区](https://help.openai.com/en/articles/7947663-chatgpt-supported-countries)。美国版 ChatGPT 礼品卡另有购买和兑换限制。网络连通性、服务资格、付款资格要分别确认，换线路或切换商店国家不会改变这些资格。
:::

## 📝 第一步：注册 ChatGPT 账号，给 Codex 用 {#signup}

已经能登录 ChatGPT 的，直接跳到[第二步](#login)。新用户建议先用电脑浏览器注册，后面授权时可以在同一个浏览器里看清楚登录的是哪个号。

1. 打开 [ChatGPT 登录与注册入口](https://chatgpt.com/auth/login)，点 **Sign up（注册）**。如果页面把登录和注册合在一起，就从「Log in or sign up」进入。
2. 用你长期能收信的邮箱继续，按提示设置密码或完成邮件验证。页面提供 Google、Microsoft、Apple 登录时，也可以选平常就在用的那个账号。
3. 需要验证邮箱时，回收件箱打开刚收到的 OpenAI 邮件。页面要验证码就填本次验证码，邮件给的是验证链接就按链接确认。再按网页提示补齐姓名、生日等必要资料。
4. 登录成功后点头像，打开设置，记下个人账号显示的邮箱。如果菜单里同时有个人和公司工作区，自己付费就先切到个人工作区。
5. 打开浏览器的无痕窗口，试着再登录一次。能回到刚才的账号，再去绑定付款方式。尤其是电脑上同时登了两个 Google 账号的，授权时多看一眼头像下的邮箱。

**收不到验证邮件怎么办？** 先检查邮箱拼写、垃圾邮件和收件规则。提示账号已存在就改走登录。用 Apple 注册时如果选过「隐藏邮件地址」，账号里可能显示以 `@privaterelay.appleid.com` 结尾的地址，继续选原来的 Apple 账号登录。[OpenAI 登录排查说明](https://help.openai.com/en/articles/7426629-why-cant-i-log-in-to-chatgpt)

## 💻 第二步：登录 Codex，先用免费额度试一次 {#login}

免费版 ChatGPT Free 就能试用 Codex，付费的 Go 也包含一定用量。刚接触命令行的朋友可以从 VS Code 侧栏开始。要用 Codex Cloud 跑云端任务，再看账号套餐和工作区是否开放该功能。[Codex 各套餐可用功能](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan)

### 用 VS Code 或桌面客户端登录

1. 还没装好客户端的，先看本站的 [Codex 安装教程（Windows、Mac、Linux 和 VS Code）](/article/codex-install-guide/)。
2. 打开 Codex 的登录页面，选 **Sign in with ChatGPT**。浏览器弹出来后，检查邮箱和工作区，确认授权。
3. 切回原来的 Codex 窗口。看到可以输入任务的对话框后，继续做下面的文件测试。

### 用 Codex CLI 登录

在装了 Codex 的终端里先执行：

~~~bash
codex login status
~~~

如果显示还没登录，运行 `codex login`，按浏览器提示授权。已经用 ChatGPT 登录的，可以直接运行 `codex`。如果显示正在用 API Key，而你想改用自己的 Plus，先退出当前任务，再逐行执行：

~~~bash
codex logout
codex login
codex login status
~~~

在 GitHub Codespaces 或远程主机里，浏览器已经显示成功，远端终端却一直在等，可以在**远端终端**用 `codex login --device-auth`，根据提示在浏览器打开验证页面并输入本次设备码。只确认自己刚刚发起的登录。回到同一个终端再查一次状态。[Codex 官方登录说明](https://learn.chatgpt.com/docs/auth)

### 怎么知道 Codex 真的能用了？

新建一个空文件夹，在里面建个 `hello.txt`，写一句只有你知道的短句，保存。用 VS Code 打开这个文件夹，或者在该目录运行 `codex`，把下面这句发给它：

> 请读取当前文件夹里的 hello.txt，原样返回第一行，再告诉我文件名。不要修改文件。

它能读出你写的那句话，说明这次登录、请求和文件读取都跑通了。如果只提示找不到文件，先查当前目录。在 Codex 交互界面里输入 `/status` 看会话信息，**不用为了这个报错再充一次钱**。

## 💳 第三步：ChatGPT Plus、Pro 怎么开通和续费？ {#subscribe}

如果只是偶尔改几行代码，可以先把免费额度用一阵。等你发现自己总在同一个时间碰到用量限制，再看付费方案。网页版目前的美元月费可以这样对照：

| 个人套餐 | 美国网页月费参考 | 开通前建议看一眼 |
| --- | ---: | --- |
| Free | 0 美元 | 现有额度够不够完成手头的任务 |
| Plus | 20 美元 | 先看结账总额和下个月的续费日 |
| Pro 100 / 200 / 500 | 100 / 200 / 500 美元 | 按账号实际展示的档位比较用量，升级时看本次应付金额 |

上表没把税费算进去，其他地区的币种和价格可能不同。写一段小脚本和让 Codex 通读整个项目，消耗也差得很远，别按月费去推算固定的对话次数。可对照 [Plus 月费说明](https://help.openai.com/en/articles/6950777-what-is-chatgpt-plus)、[Pro 各档价格](https://help.openai.com/en/articles/9793128-about-chatgpt-pro-tiers) 和 [Codex 用量说明](https://learn.chatgpt.com/docs/pricing)。

### 直接用网页结账

1. 在 [ChatGPT 网页版](https://chatgpt.com/)点头像，选 **Upgrade Plan（升级方案）**，想开 Plus 就点 **Get Plus**。Pro 从[套餐页](https://chatgpt.com/pricing/)选账号可用的档位。
2. 看清是按月订阅还是一次购买，记下币种、税后总额和续费日期。打算用礼品卡付款的，看到总额就可以先停在这里，按下文兑换后再回来。
3. 直接付款的，选页面提供且本人可用的支付方式，如实填写账单地址和邮编。发卡行要求验证时，完成银行 App 或 3D Secure 确认。
4. 付款后回到 **设置 → 账单（Billing）**，确认当前套餐和下次扣费时间。再回到 Codex，确认使用同一个账号和工作区，开个新任务试一下。

**以前用 iPhone 或安卓手机订过会员？** 先翻一下上次的收据。收款方是 Apple 或 Google 的，到对应商店查订阅和续费状态。如果原订阅还有效，先别在网页再订一次。打算改走网页付款，先在原平台取消续订，确认原周期结束后再开。[如何避免网页和手机重复扣费](https://help.openai.com/en/articles/20001043-how-do-i-avoid-being-charged-twice-if-i-subscribe-to-chatgpt-on-ios-android-and-the-web)

## 🎁 用 USDT 买 ChatGPT 礼品卡，面额怎么算？ {#gift-card}

这条路适合**符合美国购卡和兑换条件**、想给 ChatGPT 网页端付款的读者。已经拿到 PIN 的可以直接看[兑换步骤](#redeem)。

OpenAI 目前把这款礼品卡的购买和兑换限定在美国。兑换时本人须在美国，账号以美元计费。礼品卡面值会一次性存进选定账户，兑完不能转给另一个号，也不能替 Apple 或 Google Play 扣月费。下单前请先读 [OpenAI 礼品卡购买和兑换规则](https://help.openai.com/en/articles/20001491-buying-and-redeeming-openai-gift-cards)。

### 1. 先算差额，别照着套餐标价买

举个例子。Plus 标价 20 美元，假设结账时算上税一共是 **21.60 美元**，钱包原来还剩 **3 美元**，这笔账单就差 **18.60 美元**。要是买到的是 20 美元面额，足额抵扣后还会剩 1.40 美元。反过来，钱包原本是空的，只买 20 美元就还差 1.60 美元。

<div class="codex-bill-check">
  <strong>算算这笔订阅还差多少钱</strong>
  <div class="codex-bill-fields">
    <label>本次含税总额（美元）<input v-model="invoiceTotal" type="number" min="0" step="0.01" inputmode="decimal" /></label>
    <label>可抵扣的钱包余额（美元）<input v-model="walletFunds" type="number" min="0" step="0.01" inputmode="decimal" /></label>
  </div>
  <output aria-live="polite">{{ billResult }}</output>
  <small>默认是上面的例子。只填两项美元金额，结果按美分计算。实际抵扣和可选面额以结账页为准。</small>
</div>

这里填的是 **ChatGPT 钱包里的美元**。如果「用量」里显示 300 Credits，别把 300 填进余额栏。美元差额也不能直接当成要发出去的 USDT 数量，商店报价和网络手续费还要另外看。

### 2. 差 18.60 美元，礼品卡选多大面额？

接着上面的例子，打开 [Bitrefill 的 OpenAI ChatGPT 美国版商品页](https://www.bitrefill.com/us/zh-Hans/gift-cards/openai-usa/)。先看商品名和适用地区，确认买的是能在 ChatGPT 网页兑换的美国版礼品卡。

1. 点 **「输入金额」**，试着填入 18.60。如果商店接受这个金额，就可以按差额买。如果只能选固定面额，买一张 **20 美元** 的卡也够了。下面就按这张卡往下走。
2. 数量选 **1**，点「加入购物车」，再进购物车结账。看一眼订单摘要，确认是 **OpenAI ChatGPT 美国，20 USD × 1**。
3. 填一个自己能收到邮件的邮箱。给自己用就把「作为礼物发送」关掉，免得把卡发给别人。
4. 展开「加密货币」，选 **USDT**。先别急着点「继续」，把钱包里的转账页面也打开，看看两边能选哪些网络。

### 3. 付款时，钱包里到底填多少 USDT？

**20 美元是礼品卡的面值，实际要转多少 USDT，得看这一单的付款页。** 假设商店这次报价 20.30 USDT，先把下面三项对一遍。

| 核对哪一项 | 商店付款页 | 钱包里怎么填 |
| --- | --- | --- |
| 转账网络 | 例如 USDT（Tron） | 币种选 USDT，网络选 TRON（TRC20）。只有 ERC20 可选就先停下，回商店看看能否换成双方都支持的网络。 |
| 收款地址 | 选好网络后点「继续」，查看本单的二维码和地址 | 用钱包扫码或复制当前地址，确认页再逐字核对一遍。换了网络或重新下单后，别沿用旧地址。 |
| 到账金额 | 本例应付 20.30 USDT | 看钱包里的「对方收到」。如果这里只显示 19.30 USDT，先查清手续费从哪里扣，别直接转。 |

转错网络可能找不回这笔钱。确认地址、网络和到账数都对，付款倒计时也还没结束，再确认转账。以上数字只用来演示，付款时看自己订单上的报价。

**钱包显示转账成功，商店还在等付款怎么办？** 留着原订单页，在钱包的交易记录里找到交易哈希（TxID）。如果还在等网络确认，先别再付一遍。要是交易已经确认，订单却过期了，把商店订单号和 TxID 一起交给商店客服查这笔款。

## 🔑 礼品卡怎么兑换？兑完再看这两处 {#redeem}

买完卡回到 ChatGPT，钱包里怎么还是原来的 3 美元？先看商店订单。显示「已完成」只说明卡买到了，还得用卡上的 PIN 兑换。按前面的例子，兑换成功后钱包应有 **23 美元**，等这笔 21.60 美元的订阅扣完，才会剩下 **1.40 美元**。

1. 在订单里核对卡名和面额，没问题就点 **「立即开封」**。如果买错了，先别开封，联系商店处理。
2. 复制卡片上的 **PIN（兑换码）**。刚才点了「稍后开封」或者关了网页，也可以回到「我的产品」找到这张卡，或去下单时填的邮箱里找发卡邮件。
3. 在电脑上登录准备收款的 ChatGPT 账号，手动打开 [chatgpt.com/redeem](https://chatgpt.com/redeem)。看清浏览器地址栏，确认兑换对象的邮箱和个人工作区。
4. 输入 PIN 并确认，成功后先去 **设置 → 账单 → 余额**，核对增加的美元数。不要把完整卡密截图发到群里，也不要把验证码交给所谓的代充客服。
5. **第一次开会员**，回到升级方案选 Plus 或 Pro，确认钱包抵扣和剩余应付，再完成订阅。**已经在网页订了会员**，看下一次续费金额和日期，余额够用就不必再开一份。
6. 如果你只想让当前的 Codex 任务继续跑，下一步去 **设置 → 用量** 看能否购买额外 Credits。

符合条件的网页订单会优先使用可用的钱包余额。还有差额就需要其他付款方式。即便余额足够，某些结账流程仍会要求补充支付信息。[ChatGPT 钱包余额与抵扣规则](https://help.openai.com/en/articles/20001508-using-your-chatgpt-balance)

## ⏳ Codex 提示用量已到上限，怎么单独加额度？ {#credits}

比如你今晚还剩一个报错没修完，Codex 却提示到上限了。先看重置时间。如果十几分钟后就能继续，把出错的命令、报错和改过的文件记下来，等额度恢复往往更省事。

时间来不及，可以按下面的顺序查：

1. 在 ChatGPT 里打开 **Settings → Usage（设置 → 用量）**。Codex 客户端里如果看到 **Usage & Billing（用量与账单）**，也可以从这里进去。
2. 对照剩余用量、重置时间和额外 Credits 余额。部分账号在达到限制时会直接出现 **Add credits**。
3. 想临时补一次，就选择一次购买，核对本次买到的额度、实际价格和付款方式。确认前看清是否开启自动补充，避免下次又触发扣费。
4. 完成后回来查 **Credits 余额或购买历史**。套餐内的用量进度条仍然见底，并不代表购买失败。额外额度和套餐重置时间分开显示。

能不能买、能买多少，以你登录后的页面为准。Free 和 Go 账号目前只有部分用户能看到购买入口。没看到时，先看重置时间，不要反复往钱包里兑卡。[官方用量和额外额度说明](https://help.openai.com/en/articles/12642688-chatgpt-rate-card-for-plus-pro-and-business)

## 🧾 用 API Key 登录的 Codex，去哪里充值？ {#api}

如果登录状态显示 API Key，先弄清楚这把 Key 是谁发的。用 OpenAI 官方 Key 的，按下面操作。用的是其他平台签发的 Key，就去对应平台查账单，往 OpenAI 充值解决不了那边的余额问题。

### 第一次开通 OpenAI API 预付费

1. 打开 [OpenAI 开发者平台](https://platform.openai.com/)，确认当前组织（Organization）和项目（Project）。如果有个人和公司两个组织，先看你要用的 Key 属于哪个项目。
2. 有账单管理权限的账号打开 [Billing Overview](https://platform.openai.com/account/billing)，选 **Add payment details**，按要求添加有效付款方式。单独兑换到个人 ChatGPT 钱包的美元无法在这里抵扣。
3. 选首次购买金额。官方当前说明是最低 **5 美元**，默认 **10 美元**。只打算试一次的，先看清金额，再检查 **Use auto-reload**。初次设置时默认开启，不想自动扣款就关掉再确认。
4. 支付完等几分钟，刷新原组织的账单页。已经开通过的账号以后点 **Buy credits** 或 **Add to credit balance** 补充余额。
5. 需要新 Key 的，到 [API Keys](https://platform.openai.com/api-keys) 选择对应项目并创建密钥。[首次创建 API Key 需要完成手机验证](https://developers.openai.com/api/docs/quickstart)。只在自己的设备上保存密钥，不要粘贴进聊天对话、截图或项目仓库。
6. 按本站 [Codex 使用 OpenAI API Key 的 Windows 和 Mac 登录步骤](/article/codex-model-provider-setup/#openai)配置，登录后执行 `codex login status`。用前面的 `hello.txt` 试一个小任务，稍后到 [API 用量页](https://platform.openai.com/usage)选对应项目和日期查看用量。

自动充值的月限额只管自动补款。用量入账可能延迟，余额归零也不保证请求立刻停下。更详细的规则见 [OpenAI API 预付费说明](https://help.openai.com/en/articles/8264644-setting-up-and-managing-prepaid-api-billing)。

### Pro 用户先看看有没有能领的 API 额度

符合条件的 Pro 和部分 Business 订阅有单独的 API 额度权益。个人 Pro 可以到 **设置 → 账单** 找 API credits benefit，确认要绑定的 API 组织后再领取。符合条件的付费订阅目前须已生效至少 7 天，Plus 不在这项权益内。领完到开发者平台核对组织余额。[领取条件与操作说明](https://help.openai.com/en/articles/20001626-api-credits-benefit-for-eligible-chatgpt-subscriptions)

## 🔧 付了款没到账、登录后还不能用，先查哪一笔？ {#trouble}

| 眼前的情况 | 先做这一步 |
| --- | --- |
| 网页能聊天，Codex 登录后又回到登录页 | 看授权时选了哪个账号。远端 CLI 再核对执行命令的机器，必要时用设备码登录。 |
| 银行提示拒付或验证失败 | 核对本人所在地和发卡地区是否受支持，再查账单地址、邮编和银行验证结果。API 购买不支持预付银行卡。[银行卡拒付排查](https://help.openai.com/en/articles/7232916-why-was-my-credit-card-declined) |
| USDT 已转出，商店还没发卡 | 用交易哈希查网络、到账数和确认状态，带上订单号向[礼品卡商店查询](https://help.bitrefill.com/hc/en-us/articles/4402518362770-What-Should-I-Do-If-I-Haven-t-Received-My-Order-After-Full-Payment)。 |
| 有 PIN，兑换时报错 | 核对卡种、所在地、计费币种、是否激活及有没有兑过。保留收据，切勿公开 PIN。 |
| 账单有美元余额，Codex 仍显示到上限 | 去「用量」看套餐重置时间和额外 Credits，确认有没有完成购买。 |
| API 充值成功，仍报 `credit_balance_exhausted` | 查充值组织与 Key 所属组织是否一致，再查原有欠额、余额和到账时间。 |
| 没有额度报错，回复却经常只出一半 | 先看 [OpenAI 服务状态](https://status.openai.com/)。用同一账号、同一个文件做短任务，比较网页与终端在哪一步中断。 |

需要找 [OpenAI 支持](https://help.openai.com/) 时，点帮助中心右下角的对话气泡。说明购买渠道、时间和时区、金额、报错原文，附上打码的订单凭证。**不要提供账号密码、完整银行卡号、礼品卡 PIN、设备验证码或 API Key。**

## 📶 经常用 Codex，怎么试一条线路值不值得续费？ {#network}

挑一个你平时真会用的时间段。比如每天晚上八点写代码，就在八点测。用同一台电脑、同一个客户端和同一份没有敏感信息的练习文件，分别试两条线路，记下下面三项。

| 要试的操作 | 怎么看结果 |
| --- | --- |
| 启动工作区，打开登录页 | 记录能否正常加载和完成授权。已经登录就保留会话，不用反复退出。 |
| 让 Codex 读文件，解释其中一段代码 | 看首段回复要等多久，最后一段有没有完整结束，中途重连几次。 |
| 在原任务里追问一次 | 看上下文能否接上，第二次请求有没有卡住。远程开发还要单独看远端到服务端的连接。 |

挑套餐先翻 **[机场推荐排行榜和套餐速查表](/vpn-recommend/#airport-shortlist)**，把不支持你设备、试用条件不合适的划掉。剩下的再到 **[翻墙机场性能与价格对比榜](/airport/jichangpk/)** 查测速条件。白天跑出来的下载速度，代替不了你晚上写代码时的这几次请求。

## ❓常见问题解答 {#faq}

### 已经有 ChatGPT 账号，使用 Codex 还要重新注册吗？

不用。打开 Codex，选「Sign in with ChatGPT」，用原来的登录方式授权。先核对账号和工作区，再查看可用额度。

### Codex 可以免费用吗？

Free 和 Go 都包含一定的 Codex 用量，额度和可用功能因套餐而异。可以先在 CLI 或 VS Code 里试一个小任务，Codex Cloud 另有套餐和工作区要求。

### 能直接用 USDT 给 Codex 充值吗？

本文的 USDT 付款发生在礼品卡商店。符合美国购卡与兑换条件的用户拿到 PIN 后，还要在 ChatGPT 网页兑换，再选择订阅或购买可用的用量额度。

### ChatGPT 礼品卡兑换成功，账号为什么还是 Free？

兑换只增加钱包余额。打开网页端的升级方案，选择套餐，核对抵扣金额并完成订阅。若已有扣款记录，先查登录账号、工作区和原购买平台，别重复下单。

### 买了 ChatGPT Plus，为什么 Codex 还提示 API 余额不足？

在运行 Codex 的终端执行 codex login status。若使用 API Key，费用记在对应的 API 组织。想用 Plus 套餐内的额度，先退出原登录，再通过 ChatGPT 授权。

## 📌 只想先用一个月，怎么关续费？ {#cancel}

网页端订阅从头像进入 **设置 → 账单 → Cancel plan**，按页面提示完成取消，确认套餐到期日。苹果和安卓商店购买的，从原商店订阅列表里找到 ChatGPT 取消。建议至少提前 24 小时处理，卸载应用不会停止扣费。[取消订阅的官方步骤](https://help.openai.com/en/articles/7232927-canceling-your-chatgpt-subscription)

最后再看两处。如果买过 Codex 额外额度，去「用量」检查自动补充。如果开过 API 预付费，到开发者平台检查自动充值。三处开关分开管理，按你实际开过的项目逐一核对。

<script setup>
import { computed, ref } from 'vue'

const invoiceTotal = ref('21.60')
const walletFunds = ref('3.00')
const billResult = computed(() => {
  const fields = [invoiceTotal.value, walletFunds.value]
  if (fields.some(value => value === '' || !Number.isFinite(Number(value)) || Number(value) < 0 || Number(value) > 1000000)) {
    return '请填入两项有效的非负金额。'
  }
  const [invoice, funds] = fields.map(value => Math.round(Number(value) * 100))
  const difference = invoice - funds
  if (difference > 0) return '还差 ' + (difference / 100).toFixed(2) + ' 美元'
  if (difference === 0) return '余额刚好够用，差额为 0.00 美元'
  return '余额够用，本次抵扣后还剩 ' + (-difference / 100).toFixed(2) + ' 美元'
})
</script>

<style scoped>
.codex-bill-check {
  margin: 1.4rem 0;
  padding: 1.1rem 1.25rem;
  background: var(--vp-c-bg-soft, rgba(120,130,150,.08));
  border: 1px solid var(--vp-c-divider, rgba(120,130,150,.3));
  border-radius: 12px;
}
.codex-bill-fields {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 13rem), 1fr));
  gap: .9rem;
  margin: .8rem 0;
}
.codex-bill-fields label, .codex-bill-check small {
  display: block;
  font-size: .9rem;
  line-height: 1.55;
}
.codex-bill-fields input {
  display: block;
  box-sizing: border-box;
  margin-top: .35rem;
  width: 100%;
  padding: .55rem .75rem;
  font-size: 1rem;
  border: 1px solid var(--vp-c-divider, #90959f);
  border-radius: 6px;
  background: var(--vp-c-bg, transparent);
  color: inherit;
}
.codex-bill-fields input:focus {
  outline: 2px solid var(--vp-c-brand-1, currentColor);
}
.codex-bill-check output {
  display: block;
  margin: .85rem 0 .45rem;
  color: var(--vp-c-brand-1, inherit);
  font-size: 1.1rem;
  font-weight: 700;
}
</style>

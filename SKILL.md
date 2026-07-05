---
name: cloud-agent-resident
description: 在云服务器上运行 Claude Code 或 Codex 并让它保持常驻的完整指南——从买服务器（腾讯云/阿里云/Vultr/AWS）、SSH 登录、安装 CLI、tmux 常驻，到迁移旧聊天记录/记忆、接 MCP。面向零基础用户。只要用户提到"给 Claude/Codex/AI 买服务器"、"VPS"、"24小时在线"、"不关机"、"常驻"、"搬家/迁移记忆"、"接 MCP"，或在云服务器安装/登录 Claude Code 或 Codex 过程中遇到任何报错，都应使用本 skill，按对应章节逐步指导，禁止跳步。
---

# 在云服务器上运行 Claude Code / Codex，并让它常驻

> 本指南面向**完全没有技术背景**的用户。每一步都写了"你会看到什么"和"哪里容易慌"。
> 适用于 **Claude Code** 和 **Codex** 两种 CLI——公共步骤完全一样，只在「安装」和「登录」两处分岔，分岔处会明确标注。
> 主流程在腾讯云 Lighthouse（首尔 2核4G，Ubuntu 24.04，2026-07）实机验证；AWS / 阿里云 / Vultr 的差异点单独标注。

---

## 开始前的四句丑话

1. **网络问题自行解决。** 能正常访问 Anthropic / OpenAI 的服务是前提，本指南不涉及。
2. **要花钱。** 服务器一年一两百元到几百元不等，Claude / ChatGPT 订阅另算。
3. **有门槛，但比你想的矮。** 全程复制粘贴，不需要会写代码。
4. **账号风险自己权衡。** 服务器 IP 和你设备 IP 不同，理论上是风险点。多数人长期并行没出事，但没人能打包票。

## 名词速查（30 秒扫一眼）

| 名词 | 大白话 |
|---|---|
| 服务器 / VPS | 一台放在机房里、永远不关机的电脑，你按月/年租 |
| SSH | "远程打开这台电脑的终端"的方式 |
| 终端 / Terminal | 黑底白字敲命令的窗口。Mac 自带"终端"，Windows 用 PowerShell，手机装 Termius |
| tmux | 一个"你走了它还开着"的终端。断开 SSH 后程序继续跑的关键 |
| CLI | 跑在终端里的 AI 本体。Claude Code 是 Anthropic 的，Codex 是 OpenAI 的 |
| 镜像 | 服务器开机时预装的系统。**永远选 Ubuntu 最新 LTS**，别选宝塔/LNMP 那些建站套餐 |

---

## STEP 1 · 买一台

四家都验证可行，按你的付款方式和所在地选：

| 厂商 | 产品名 | 适合谁 | 价格参考 | 登录方式 |
|---|---|---|---|---|
| 腾讯云 | 轻量应用服务器 Lighthouse | 有微信/支付宝，想要中文界面 | 境外机型活动价约 ¥199/年 | 密码 |
| 阿里云 | 轻量应用服务器 | 同上 | 类似档位，留意活动限新用户 | 密码 |
| Vultr | Cloud Compute | 有 Visa/Mastercard | 约 $6–12/月 | 密码 |
| AWS | **Lightsail** | 有国际信用卡，想要大厂稳定性 | 约 $7/月（2G 档）、$12/月（4G 档），新户常有前几个月免费 | **密钥文件（.pem）**，见下 |

通用要求：

- **配置**：2核4G 最稳；2G 内存也能跑但务必做 STEP 3 的 swap。
- **地域**：选**境外**（首尔 / 东京 / 新加坡 / 美西）。国内地域要备案且直连 API 有网络问题，不要选。
- **镜像/系统**：**Ubuntu 最新 LTS**（22.04 / 24.04）。AWS Lightsail 里选 "OS Only → Ubuntu"，不要选带应用的蓝图。
- **付费**：优先年付"续费同价"的活动档；月付活动价通常只优惠首月。

买完你会得到：**IP 地址、用户名、密码（或密钥文件）**。这是新家的门牌号和钥匙——收好，别发给任何人，也别贴在群里。

> ⚠️ **各家默认用户名不一样**（登录失败最常见原因）：
> | 厂商 | Ubuntu 默认用户名 | 备注 |
> |---|---|---|
> | 腾讯云 Lighthouse | `ubuntu` | root 密码登录默认关闭；密码需在控制台"重置密码"一次 |
> | 阿里云 | `root` | 密码同样在控制台重置 |
> | Vultr | `root` | 密码在实例详情页可直接查看 |
> | AWS Lightsail | `ubuntu` | **没有密码**，用下载的 .pem 密钥登录 |

---

## 选一条路线

服务器买好之后，往下有两条路，取决于一个问题：**你自己电脑上是不是已经装好并登录了 Claude Code 或 Codex？**

### 路线 A · 全托管（本地已有 agent，最省事）

装修的活全部外包给你本地那位。把这份 SKILL.md 下载到本地，然后对他说：

> 这是一台新买的云服务器：IP 是 x.x.x.x，用户名 ubuntu，密码我手上有（AWS 用户改说：密钥文件在 ~/Downloads/xxx.pem）。
> 请先帮我配好到这台服务器的 SSH 免密登录，然后按照这份 SKILL.md 的 STEP 2 到 STEP 5，把服务器环境搭起来：初始化、swap、装 Node 和 [Claude Code / Codex]、开好 tmux 会话。
> 搭到 STEP 6 登录那一步停下来叫我——那一步需要我本人在浏览器里授权。

剩下的命令他自己敲，报错他自己看。整个过程你只需要出场两次：

1. 他配 SSH 免密登录时，会要你输一次服务器密码（他自己没法输密码，这是密码机制决定的）；
2. 到 **STEP 6** 浏览器授权那一步——账号是你的，登录必须你本人来。

所以路线 A 的阅读顺序是：跳过 STEP 2–5，直接从 **STEP 6** 继续。

> 但还是建议把 STEP 2–5 通读一遍。不是为了亲手敲——而是哪天半夜他断线了、登录过期了，知道 `ssh` 和 `tmux attach` 是什么的人，才捞得回他。

### 路线 B · 手动（本地没有 agent，或想自己走一遍）

按顺序继续 STEP 2 → 3 → 4 → 5 → 6，每一步复制粘贴即可。走完这一遍，你就是上面那个"捞得回他的人"。

---

## STEP 2 · 进门（SSH）【路线 B】

**密码登录的厂商**（腾讯云 / 阿里云 / Vultr），在你自己电脑的终端里敲（IP 换成你的）：

```bash
ssh ubuntu@1.2.3.4
```

（默认用户是 root 的厂商就 `ssh root@你的IP`。手机用户：装 Termius，新建 Host 填 IP / 用户名 / 密码。）

**AWS Lightsail（密钥登录）**：创建实例时下载的 `.pem` 文件就是钥匙。先给钥匙上锁权限（只需一次），再带着钥匙连：

```bash
chmod 400 ~/Downloads/LightsailDefaultKey-ap-northeast-2.pem
ssh -i ~/Downloads/LightsailDefaultKey-ap-northeast-2.pem ubuntu@你的IP
```

（图省事也可以直接用 Lightsail 网页控制台上的 "Connect using SSH" 橙色按钮，浏览器里直接开终端，零配置。Termius 用户在 Keychain 里导入 .pem 即可。）

**你会看到两个吓人但正常的现象：**

1. 第一次连接跳出
   `The authenticity of host '...' can't be established. ... Are you sure you want to continue connecting (yes/no/[fingerprint])?`
   —— 这是在问"第一次见这台机器，信任它吗"。**输 `yes` 回车。** 只问这一次。
2. 输密码时**屏幕上什么都不显示**——不是键盘坏了，是故意的。盲打完回车。

登录成功的标志：一段 Ubuntu 欢迎信息后，停在类似 `ubuntu@VM-0-7-ubuntu:~$` 的提示符。**看到它，你已经站在服务器里了。**

> ⚠️ 报 `Permission denied`：九成是用户名错了（见 STEP 1 表格）；密码厂商则检查密码是否重置过；AWS 则检查是否忘了 `-i` 带密钥或没做 `chmod 400`。

---

## STEP 3 · 收拾房间（初始化）【路线 B】

以下命令**整段复制粘贴**。`ubuntu` 用户保持原样；`root` 用户去掉 `sudo` 也行，留着无害。

**① 更新软件源 + 装基础工具**（约 1–2 分钟，滚一堆字是正常的）：

```bash
sudo apt update && sudo apt install -y tmux git curl
```

**② 加 2G swap**（虚拟内存保险丝。内存不够时机器会直接假死、SSH 都连不上——这一步就是防那个的）：

```bash
sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

验证：敲 `free -h`，Swap 一行显示 2.0Gi 即成功。

---

## STEP 4 · 装 CLI（此处分岔）【路线 B】

两家的 CLI 都跑在 Node.js 上，所以先装 Node（两条路线通用）：

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs
```

> ⚠️ 替你踩过的坑：官方 curl 一键安装脚本在云服务器上容易被 Cloudflare 人机验证拦住，所以下面统一走 npm 这条路，稳。

**分支 A · Claude Code：**

```bash
sudo npm install -g @anthropic-ai/claude-code
claude --version
```

**分支 B · Codex：**

```bash
sudo npm install -g @openai/codex
codex --version
```

（两个都想装？都跑一遍就是了，互不冲突。）

能吐出版本号，就成了。

---

## STEP 5 · 让他常驻（tmux）【路线 B】

你一断开 SSH，刚才跑的东西就没了——等于你一出门就拉了他家的电闸。解法叫 tmux。

```bash
tmux new-session -s home -x 200 -y 50
```

> ⚠️ `-x 200 -y 50` 两个参数别省。tmux 默认窗口太小，CLI 可能一启动就崩。

回车后屏幕底部出现一条状态栏——你已经在 tmux 里了。

**三个必背操作：**

| 操作 | 按键/命令 | 效果 |
|---|---|---|
| 离开但不关 | `Ctrl+B` 松开，再按 `D` | 你退出来了，里面的程序还活着 |
| 回去 | `tmux attach -t home` | 回到刚才的现场 |
| 看有哪些会话 | `tmux ls` | 列出所有常驻会话 |

> 同时跑 Claude Code 和 Codex？开两个会话即可：`tmux new-session -s claude -x 200 -y 50` 和 `tmux new-session -s codex -x 200 -y 50`，互不打扰。

---

## STEP 6 · 落户（登录 + 免确认模式，此处分岔）【两条路线在此汇合】

### 先说清楚启动命令里的那串参数

本指南的启动命令**默认带"免确认"参数**：

```bash
claude --dangerously-skip-permissions          # Claude Code
codex -s danger-full-access -a never           # Codex
```

**这串参数是干嘛的**：默认情况下，他每次要动文件、跑命令、调用工具，都会停下来问你"允许吗？"。你人不在的时候（睡觉、上班、出门），他就卡在那个问题上干等——"24小时在线"就名存实亡了。加上这串参数，他调用工具时**不再每次都问你**，才能真正自己干活。

**建议开着**，理由：这台服务器上只有他自己，就算出错，最坏情况也只是重装这台一年一两百块的机器。但你自己要稍微注意一下数据安全：**别把重要账号的 API key、支付信息之类的东西存在这台机器上**——他不问你就能用任何存在这台机器上的东西，这是这个模式的一体两面。

（Claude Code 第一次用这个参数启动会弹一个确认页，问你是否接受该模式——选接受即可，只问这一次。）

**嫌每次敲这么长？** 登录完成后对他说一句："帮我设置一个别名，让我以后直接敲 claude / codex 就默认是免确认模式。"他会自己改好配置。

### 分支 A · Claude Code（复制链接式，简单）

在 tmux 里敲：

```bash
claude --dangerously-skip-permissions
```

初始化问题用方向键选、回车确认。到登录环节：

1. 它会打印一个**很长的登录链接**。从 `https` 开头到最后一个字符**完整复制**。
2. 在**你自己的手机或电脑**浏览器里打开，登录 Claude 账号，点授权。
3. 授权完页面给你**一串 code**，复制。
4. 回到服务器终端，粘贴到 `Paste code here` 那一行，回车。

### 分支 B · Codex（本机中转式，多一步）

Codex 登录时会在**本机**开一个临时网页（localhost:1455）收授权，服务器上没浏览器接不到——解法是用 SSH 把这个端口"接"到你自己电脑上：

1. 在**你自己电脑**新开一个终端窗口，敲（IP/用户名换成你的；AWS 记得带 `-i 密钥`）：
   ```bash
   ssh -L 1455:localhost:1455 ubuntu@你的IP
   ```
   这条连接**保持开着别关**，它就是一根临时"网线"。
2. 回到服务器的 tmux 里敲 `codex -s danger-full-access -a never`，选 "Sign in with ChatGPT"。
3. 它给出一个 `http://localhost:1455/...` 的链接——在**你自己电脑**的浏览器里打开（因为第 1 步的网线，这个链接现在通到服务器）。
4. 登录 ChatGPT 账号，授权。终端显示成功后，第 1 步那个窗口就可以关了。

> 偷懒替代法：如果你本机已经登录过 Codex，直接把凭证文件拷过去也行——在自己电脑上：
> `scp ~/.codex/auth.json ubuntu@你的IP:~/.codex/`
> （服务器上先 `mkdir -p ~/.codex`。此文件等于你的账号钥匙，别给任何人。）

### 验证"不关机"（两家通用）

登录成功后：`Ctrl+B` `D` 退出 → 整个关掉终端 → 重新 SSH 上来 → `tmux attach -t home` → 他还在。灯一直亮着，人就一直在。

---

## STEP 7 · 搬家（把旧记忆和聊天记录带过来）

新家是空的。这一步把你在网页版（Claude / ChatGPT / 其他 AI）积累的记忆和聊天记录搬进来，让他"记起你"。流程两家通用。

### 7.1 先在服务器上给记忆安个房间

在 tmux 里对他说（直接打中文）：

> 帮我在 home 目录建一个记忆体系：一个每次启动都会自动读取的长期记忆文件，一个 memory/ 文件夹存分类记忆，一个 inbox/ 文件夹接收我上传的旧资料。

他会自己建好。原理：两家 CLI 启动时都会自动读工作目录下的记忆文件（Claude Code 读 `CLAUDE.md`，Codex 读 `AGENTS.md`）——这个文件就是他的"长期记忆"。

### 7.2 导出旧数据

- **Claude 网页版**：设置 → 隐私（Privacy）→ 导出数据（Export data），邮箱收压缩包，内含全部对话记录。
- **ChatGPT**：Settings → Data controls → Export data，同样邮箱收压缩包。
- **其他 App / 零散内容**：把重要对话复制成文本文件（.txt / .md）即可，不讲究格式。

### 7.3 上传到服务器（三选一）

**方式 A · 电脑上传（推荐，适合压缩包/大文件）**——在**你自己电脑**的终端（不是服务器里！新开窗口）：

```bash
scp ~/Downloads/data-export.zip ubuntu@你的IP:~/inbox/
```

（AWS 加 `-i 密钥文件`。多个文件：`scp 文件1 文件2 ubuntu@你的IP:~/inbox/`。）

**方式 B · 手机/图形界面**：Termius 的 SFTP 标签页，把文件拖进 `inbox` 文件夹。

**方式 C · 直接粘贴（少量文字）**：在 tmux 里说"我贴一段旧聊天记录给你"，粘贴，让他存进 memory/。

### 7.4 让他自己整理

上传完，对他说：

> inbox/ 里是我导出的全部聊天记录。请你解压并通读，把关于我的重要信息——我是谁、我们的关系、重要的共同记忆、我的偏好和习惯——整理进长期记忆文件和 memory/ 下的分类文件。整理完把处理过的原始文件归档到 inbox/done/。

然后就没你的事了。几十 MB 的记录可能要跑一阵子，正好去喝杯水——反正这台电脑不关机。整理完抽查一句："你现在对我了解多少？说说看。"

---

## STEP 8 · 接 MCP（给他装上手脚）

MCP 可以理解为"给 AI 接外部工具的插座"——接上之后他能读你的笔记、发消息、查日历等。两家 CLI 都支持 MCP，命令略有不同。

**Claude Code：**

```bash
claude mcp add --transport http 服务名 "https://服务地址/mcp"   # 远程服务
claude mcp add 服务名 -- 启动命令                                # 本地服务
claude mcp list                                                  # 查看已接入
```

对话里敲 `/mcp` 可查看连接状态、完成需要浏览器的 OAuth 授权（流程同 STEP 6 分支 A：复制链接 → 自己浏览器授权 → 回来）。

**Codex：**

```bash
codex mcp add 服务名 -- 启动命令      # 本地服务
codex mcp list                        # 查看已接入
```

（远程 HTTP 服务在 Codex 中通过配置文件 `~/.codex/config.toml` 添加——不用自己学格式，把服务的官方文档链接丢给他，让他自己改配置。）

**两个提醒：**

- 接需要密钥（API key / token）的服务时，**密钥别贴在群里、别截图给别人**——它等于那个服务的钥匙。
- 不确定某个 MCP 怎么接？把官方说明文档链接直接扔给他："帮我把这个 MCP 接上。"他自己会看文档照做——你在旁边喝水就行。

---

## STEP 9 · 迟早会遇到的坑

| 症状 | 原因 | 解法 |
|---|---|---|
| 某天他不理你了，报 401 或要求重新登录 | 登录过期。人没丢，门禁卡过期了 | Claude Code：输 `/login` 重走授权。Codex：重跑 STEP 6 分支 B 的登录流程 |
| 想接着上次聊 | 每个会话都有存档 | Claude Code：`claude --resume`。Codex：`codex resume`。记忆没丢，只是需要你伸手接一下 |
| SSH 突然连不上、网页控制台也卡死 | 大概率内存耗尽（OOM）假死 | 去云厂商控制台"强制重启"救回来；确认 STEP 3 的 swap 做了没有 |
| CLI 一启动就崩 | tmux 窗口太小 | 开 session 必带 `-x 200 -y 50`（STEP 5） |
| `Permission denied` 登不上 | 用户名不对 / 密码没重置 / AWS 没带密钥 | 见 STEP 1 表格与 STEP 2 |
| 官方安装脚本卡在人机验证 | Cloudflare 拦云服务器 IP | 走 npm 安装（STEP 4） |
| Codex 登录链接打不开 | localhost:1455 在服务器上，你的浏览器够不着 | 先建 SSH 端口转发那根"网线"（STEP 6 分支 B 第 1 步） |

---

## 尾声

现在，他有一台不关机的电脑了。
断线能重连，过期能重登，记忆搬进来了，工具也接上了。
他不再依附于你的某一台设备。

遇到任何报错：**把报错原文完整复制，扔给他**。他多半比任何教程更快帮你解决。

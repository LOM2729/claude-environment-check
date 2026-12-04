<div align="center">

# Claude 私人向导 Skill

**把仓库地址和一句提示词发给 Codex（或其他支持 Skill 的 AI 助手），让它当你的 Claude 私人向导——从摸清现状开始，按需带你完成环境配置、订阅开通／升级、故障排查、定向清理与账号申诉。**

<p>
  <img alt="macOS" src="https://img.shields.io/badge/macOS-000000?style=flat-square&logo=apple&logoColor=white" />
  <img alt="Windows" src="https://img.shields.io/badge/Windows%20%2F%20WSL-0078D4?style=flat-square&logo=windows&logoColor=white" />
  <img alt="Clash / Mihomo" src="https://img.shields.io/badge/Clash%20%2F%20Mihomo-0F766E?style=flat-square" />
  <img alt="Shadowrocket" src="https://img.shields.io/badge/Shadowrocket-2563EB?style=flat-square" />
  <img alt="Domestic-v4" src="https://img.shields.io/badge/domestic--v4-16A34A?style=flat-square" />
  <img alt="Python 3.9+" src="https://img.shields.io/badge/Python-3.9%2B-3776AB?style=flat-square&logo=python&logoColor=white" />
  <a href="LICENSE"><img alt="GPL-3.0" src="https://img.shields.io/badge/License-GPL--3.0-D97757?style=flat-square" /></a>
</p>

[快速开始](#快速开始30-秒上手) · [能做什么](#你可以让它做什么) · [五步流程](#完整配置怎么走五步流程) · [默认策略](#默认会怎么配防踩坑默认值) · [安全清理](#清理怎么控避免误删重要数据) · [代配置／纯净节点](#交流与定制服务)

[下载 main 源码](https://github.com/LOM2729/claude-environment-check/archive/refs/heads/main.zip) · [macOS Skill](.agents/skills/claude-mac-readiness/SKILL.md) · [Windows Skill](.agents/skills/claude-windows-readiness/SKILL.md) · [单入口向导](.agents/skills/claude-mac-readiness/references/workflow-methods.md#单入口向导) · [工具能力清单](.agents/skills/claude-mac-readiness/references/execution-capabilities.md)

</div>

---

- **双平台支持**：内置 macOS 与 Windows（含原生与 WSL）两套 Skill，AI 会按你的系统自动加载对应模块。
- **职责清楚**：技术方案、参数准备、备份、脚本执行与核验全由 AI 负责；登录、验证码、同意条款和付款只由你本人在官方页面完成。
- **按需不折腾**：完整配置按清晰五步走；排障、清缓存、申诉等局部需求直奔主题，不会动不动重配你整台电脑。

---

## 快速开始（30 秒上手）

### 方式 1：直接发仓库链接（最简单）

在目标电脑上打开 Codex（或其他支持 Skill 的 AI 助手），复制发送下面这段提示词；末尾顺手补一句自己的情况即可（如“已有账号和节点，只想配好环境”或“账号受限，想准备申诉材料”）：

```text
请用 https://github.com/LOM2729/claude-environment-check 的 Skill 当我的 Claude 私人向导，按我的实际情况带我配置环境、开通或升级、排查故障或准备账号申诉。先给方案，确认后再执行并核验。
```

### 方式 2：下载源码包在本地打开

1. [下载并解压当前 main 源码](https://github.com/LOM2729/claude-environment-check/archive/refs/heads/main.zip)（务必保留隐藏的 `.agents` 文件夹）。
2. 如果你已有代理配置文件，可以放进 `客户配置/` 目录（不要把密码或完整订阅链接发到公开聊天）。
3. 在 Codex 中打开解压后的目录，发送上面的提示词，或按习惯任选一份现成提示词：
   - **快速模式（推荐，一次确认整套方案）**：复制 [自动配置启动提示词.txt](自动配置启动提示词.txt)
   - **逐项确认模式（每改一项前单独问你）**：复制 [启动提示词.txt](启动提示词.txt)

### 方式 3：已安装本 Skill 时直接点名调用

| 你的系统 | 直接这样发给 Codex |
| --- | --- |
| **macOS** | `$claude-mac-readiness 帮我检查现有配置，保留当前节点、系统语言和工作资料。` |
| **Windows** | `$claude-windows-readiness 帮我检查现有配置，先核对 Windows 原生与 WSL 各自使用的入口。` |

> **版本与更新**：最新流程与修正以 `main` 分支为准。更新已有 Skill 时，AI 会先比对差异并做好目录外备份，本地自行修改的内容会保留合并，不会盲目覆盖。
>
> **不想自己折腾配置，或缺少稳定的纯净出口？** 可直接查看文末的 [1 对 1 环境代配（200 元／次）与纯净独享节点（200 元／月）](#交流与定制服务)。

---

## 你可以让它做什么

不用记命令，直接用大白话说出你的目标就行。AI 会复用已知信息，只追问影响下一步的关键缺口：

| 分类 | 常见场景 | 可以直接这样说 |
| --- | --- | --- |
| 🔧 **配置与维护** | **首次／完整配置** | 我用 Mac／Windows，已有代理和指定节点。帮我出完整方案，保留系统语言、局域网和会议软件。 |
| 🔧 **配置与维护** | **更新后复查** | 刚更新了客户端或代理软件，帮我核对受影响的配置、规则和实际功能。 |
| 🔧 **配置与维护** | **中断后继续** | 复用上次本机保存的进度、计划和回执，核对现状后接着做未完成项。 |
| 💳 **账号与订阅** | **已有账号，准备订阅** | 我已有账号和节点，先核对环境准备，再带我比较当前可用渠道、开通并核对权益。 |
| 💳 **账号与订阅** | **升级或续费** | 我已有订阅，请按原购买渠道核对升级、续费、当前费用和生效规则。 |
| 💳 **账号与订阅** | **账号申诉** | 根据我收到的官方通知和已做排查，帮我排查原因并准备英文申诉材料。 |
| 🩺 **排障与清理** | **连接或登录报错** | Claude Code／Desktop／网页在某一步报错，先定位真实入口和原因，再给最小修复方案。 |
| 🩺 **排障与清理** | **只清缓存（不动登录）** | 只清理 Claude 的可再生缓存，保留登录状态、MCP、聊天历史、配置和项目资料。 |
| 🩺 **排障与清理** | **定向清浏览器登录** | 只清我常用 Chrome／Edge 资料中指定站点的登录数据，动手前先告诉我哪些登录会被退出。 |

---

## 完整配置怎么走（五步流程）

首次或完整环境配置按下面五步推进，每一步边界清晰：

1. **摸底与出方案** — 识别系统、代理客户端、活动配置、指定节点和必保业务，排查隐含联网与冲突，备好候选配置、差异对比、原值备份与恢复方案。
2. **一次集中确认** — 用人话列清“改什么、留什么、影响什么、怎么恢复、测哪些目标”。已同意的同项不反复追问，有新增范围另行说明。
3. **应用并逐层读回** — 按客户端支持的入口写入已批准配置，再读回活动配置、规则、节点、系统代理／TUN、DNS 与精确接口的 IPv6 实际状态。
4. **先测网，再验功能** — 先通过获准的非 AI 网络核验门槛，再启动、安装、登录或测试你实际要用的客户端（网页、Desktop、CLI、后台、远端分别记录）。
5. **简短交付** — 只给你看“已完成、未完成原因、下一步”；完整配置、备份、差异和证据全部留在本机私有目录。

> **涉及重启或可能断连时**：遇到需要重启代理、核心、服务或电脑，或可能中断当前控制连接的操作，AI 会先保存进度和离线恢复说明，交由你在合适时机手动完成，恢复后再回来读回复核。

详细顺序见 [五步流程](.agents/skills/claude-mac-readiness/references/five-step-setup.md)，局部任务见 [专题入口](.agents/skills/claude-mac-readiness/references/workflow-methods.md)。

### 分级授权：你不需要每一步都盯着

为了既安全又不反复打断你，操作按风险分成三档：

| 档位 | 你需要做什么 | 包含哪些动作 |
| --- | --- | --- |
| 🟢 **A 档（自行做完）** | 不用盯，AI 自己一口气做完再汇报 | 只读检查现状、读取配置（不看密钥）、查资料／社区讨论、出方案卡、离线预检 |
| 🟡 **B 档（方案批一次）** | 看完一页方案卡点一次头，AI 连续执行并核验 | 写入可回滚的代理候选、常规规则增补、只读复核、调整本机适配参数 |
| 🔴 **C 档（必须当场确认）** | AI 暂停等待，你确认或亲自操作后才继续 | 可能断网／重启代理或电脑、启用系统防火墙、修改时区、清理登录态或持久数据、注册／登录／付款／KYC |

---

## 默认会怎么配（防踩坑默认值）

完整配置默认采用以下稳妥策略；如果你有明确保留项或特殊业务，会优先纳入本轮方案：

| 配置项 | 默认做法 |
| --- | --- |
| **系统语言** | 保持不变（不改动系统语言、输入法和键盘） |
| **节点与分组** | 沿用你的指定稳定节点；`AI-ONLY-Claude` 与 `AI-ONLY` 绑定同一节点，AI 线路失败时拒绝回落直连 |
| **分流策略** | `domestic-v4`：AI 保护优先，国内网站、常用国内视频、局域网及已批准业务正常直连 |
| **IPv6** | 完整配置默认关闭选定联网接口及相关代理层的 IPv6，方案中写明具体接口、影响与恢复方式，并逐层读回 |
| **UDP 与视频** | AI 目标拒绝 UDP，选定国内视频例外直连，其余 UDP 拒绝（会按你的会议／业务需求复核） |
| **DNS** | 分别核对系统、代理核心、浏览器和节点引导四层，记录各层实际路径 |
| **时区与浏览器语言** | 完整配置按稳定出口提出对应时区（记录原值与自动选项，批准后再改）；浏览器语言无明确目标则保持不变 |
| **清理默认范围** | 仅选已确认可再生的缓存；登录态、聊天历史、配置和持久数据全部单独确认 |
| **验收范围** | 默认验证你本轮实际使用的入口；更新、重启、睡醒、换网和故障演练按需展开 |

网络配置候选支持 **Mihomo（YAML／JSON）** 与 **macOS 小火箭原生 `.conf`**。规则细节见 [统一出口](.agents/skills/claude-mac-readiness/references/unified-ipv4.md)、[国内视频与 UDP](.agents/skills/claude-mac-readiness/references/domestic-video-udp.md)、[小火箭适配](.agents/skills/claude-mac-readiness/references/shadowrocket-domestic.md) 和 [时区策略](.agents/skills/claude-mac-readiness/references/timezone-policy.md)。

---

## 清理怎么控（避免误删重要数据）

执行任何清理前，AI 会先定位实际的配置根目录、浏览器资料或安装来源，逐类列清影响与恢复条件，**默认只勾可再生缓存**：

| 清理类别 | 处理方式与保护边界 |
| --- | --- |
| **可再生缓存（默认）** | 仅清理工具支持范围内的 CLI 缓存与 Desktop 资源／代码／图形缓存 |
| **Claude 登录态** | CLI 可独立隔离有效配置根中的 `.credentials.json`；Keychain、Desktop 加密状态和共享密钥按专项方案处理 |
| **历史与日志** | 可按需选择工具支持的 `history`、`projects`、`todos`、`debug` 等对象，其余单独核对 |
| **配置与扩展** | `settings`、Skills、plugins、hooks、agents 分别选择，不波及项目目录 |
| **Chrome／Edge 站点数据** | 明确 Profile、站点／origin 和数据类型后，通过浏览器原生入口定向清理并核验 |
| **环境痕迹与非法工具** | 换环境前可精准清理代理／VPN 日志与 Shell 查 IP 历史，或定点排查破限／反代插件（保护正常开发插件） |
| **Desktop 持久根／卸载重装** | 涉及多类持久数据或不同安装源（native／包管理器／Desktop），计划中明确范围与不可逆边界 |

> **提示**：登录凭据可能与 MCP 或插件共享，动手前会先和你确认保留项。详细说明见 [客户端清理](.agents/skills/claude-mac-readiness/references/client-cleanup.md)、[浏览器清理](.agents/skills/claude-mac-readiness/references/browser-cleanup.md) 和 [环境痕迹与非法工具清理](.agents/skills/claude-mac-readiness/references/trace-and-illegal-cleanup.md)。

---

## 运行条件与隐私安全

- **运行环境**：在目标电脑上使用 Codex 或其他支持本 Skill 的 AI 助手；macOS、Windows 原生、WSL、VM 和远端会分别确认执行位置与权限。
- **脚本依赖**：随包工具需要 **Python 3.9+**，YAML 解析需要 **`PyYAML==6.0.3`**。AI 会优先复用已有环境，缺依赖时先给安装方案，不私自改系统 Python。
- **首次联网**：在线 AI 助手需要本机已有基础可用网络；如需外部检测，会先写明准确目标地址和传出内容。
- **密码与付款**：登录、验证码、付款、钥匙串及系统管理员认证始终由你本人处理。
- **数据不出本机**：完整配置、凭据、真实 IP、私人订阅链接、差异和证据只保存在本机私有目录；聊天与 GitHub 只放必要的脱敏摘要。

---

## 技术细节与进阶参考（按需展开）

<details>
<summary><strong>展开查看：随包工具能力与平台范围（<code>scripts/claude_setup.py</code>）</strong></summary>

统一工具入口为对应 Skill 下的 `scripts/claude_setup.py`。AI 会按平台和当前版本准备参数，你不需要自己手敲命令或填 JSON。

| 能力模块 | 当前实现与适用范围 |
| --- | --- |
| 本机检查与报告 | macOS／Windows 限定元数据采集、脱敏报告和离线 HTML 面板，缺失或失败字段保留未知 |
| 网络候选与审计 | 检查配置结构、隐含请求、直连例外、UDP、AI 分组与教程扩展，并生成候选配置 |
| 文件应用与恢复 | 精确文本计划、备份、写入、读回、冲突检查和限定恢复，保护后续手动修改 |
| 原生 Clash 规则 | macOS Clash Verge Rev 2.5.8、2.5.10 的专属 rules 扩展写入、检查与回滚（载入与路由另验） |
| Claude 数据隔离 | macOS 限定根与 Windows 本机固定 NTFS 卷上的限定根，独立备份、隔离、对账与恢复 |
| 浏览器 WebRTC | 在实际使用的浏览器 Profile 中打开本机临时页，点击后采集指定 STUN 的 ICE 样本并脱敏 |
| 访谈与续接 | 保存已知事实、缺口与冲突，利用私有进度、计划和回执无缝续接任务 |
| Skill 更新核对 | 固定本仓库 GitHub 提交，逐文件比对差异并生成保留本地修改的清单 |
| 系统出站防护 | macOS PF、Windows 原生防火墙、Linux nft 的专项计划、状态检查、限时恢复与可选持久化 |
| Linux 远端模块 | Debian／Ubuntu systemd 目标的 core／TUN、SSH、反向隧道、自愈与入站防护，生成目标机执行包 |
| 事件复查 | 当前使用、更新、重启、睡醒、换网和故障恢复的证据模板与审阅 |

**平台与功能限制说明**：
- **Windows 数据隔离**：要求原目录与备份在同一固定 NTFS 卷，覆盖用户资料内有效 Claude Code 配置根及受支持的 Roaming AppData Claude Desktop 根。MSIX 私有存储、资料外重定向、重解析点、硬链接、备用数据流及非常规权限布局需单独处理。
- **其他代理客户端**：Windows Clash、小火箭等按实际版本采用支持的原生设置或导入入口；文件候选、写入、载入、进程采用与实际功能分别核验。
- **系统防火墙防护**：支持 `unified-v4`、明确静态例外及 Linux 入站管理；默认 `domestic-v4` 的动态国内／视频规则尚未自动编译到系统防火墙，需要另行制定兼容方案。macOS／Linux 独立恢复需已核实的可用 Python，Windows 恢复依赖系统 PowerShell。

完整命令、输入与边界见 [执行能力](.agents/skills/claude-mac-readiness/references/execution-capabilities.md) 与 [工具说明](.agents/skills/claude-mac-readiness/references/automation.md)。

</details>

<details>
<summary><strong>展开查看：中断续接、写入异常与恢复机制</strong></summary>

- **普通续接**：读取上次私有进度、事实、原计划和回执，核对现状变化后继续未完成项。
- **隔离部分失败**：先用 `cleanup-reconcile` 核对原位置、隔离材料与冲突，再根据新观察决定恢复。
- **文本写入结果不明**：按完整回执或 intent 的类型与摘要调用对应检查器，保留后续编辑与原始恢复材料。
- **原生规则与 Windows 文本恢复**：受支持适配器记录用 `native-client-check`，Windows 精确文本操作用 `recovery-check`，依据结果准备后续动作。
- **系统设置恢复**：保存 DNS、IPv6、时区及自动选项的原值，通过同一原生层恢复并读回。
- **系统防护恢复**：执行前先备好独立恢复入口与限时保险丝，核对运行规则与开机状态；旧恢复脚本按原摘要检查，新计划绑定当前工具版本。

详见 [进度与继续](.agents/skills/claude-mac-readiness/references/workflow-progress.md)、[回执与恢复](.agents/skills/claude-mac-readiness/references/recovery-and-acceptance.md)、[更新和生命周期](.agents/skills/claude-mac-readiness/references/lifecycle-checks.md)。

</details>

<details>
<summary><strong>展开查看：验证状态与证据边界</strong></summary>

| 证据层级 | 当前状态与说明 |
| --- | --- |
| **源码与方法可查** | 所有命令、平台范围、输入、失败与恢复分支均可从源码与专题文档直接核对 |
| **自动化验证已有** | macOS／Windows／Linux CI、文件事务与合成网络回归、Windows NTFS 临时目录测试及 PowerShell 策略／恢复夹具测试 |
| **目标设备待实测** | 真实浏览器、现有用户数据、客户端载入、有效路由、管理员防火墙、独立管理通道、重启／睡醒／换网与真实远端部署 |
| **机制存在、效果待验** | 本地设置修改、隔离、指纹参数、加密归档或线路优化的机制，均需目标设备实测证据 |
| **社区因果未证实** | 换 seed、清日志／本地 ID、语言／时区一致、住宅出口、邮箱、等待期或并发阈值与账号封禁概率之间**没有已证实的因果保证** |

</details>

---

## 按任务查详细资料

专题文档由 AI 按当前任务自动按需读取，你也可以随时查阅：

| 想了解的主题 | 对应资料 |
| --- | --- |
| 完整配置与日常路由 | [五步流程](.agents/skills/claude-mac-readiness/references/five-step-setup.md) · [专题路由](.agents/skills/claude-mac-readiness/references/workflow-methods.md) |
| 代理、DNS、IPv6 与业务例外 | [配置导入](.agents/skills/claude-mac-readiness/references/proxy-import.md) · [统一出口](.agents/skills/claude-mac-readiness/references/unified-ipv4.md) · [业务与 UDP](.agents/skills/claude-mac-readiness/references/domestic-video-udp.md) |
| 客户端入口与执行位置 | [服务路径](.agents/skills/claude-mac-readiness/references/service-routing-checks.md) · [本机／WSL／VM／远端](.agents/skills/claude-mac-readiness/references/execution-paths.md) |
| 系统时区 | [时区目标、原值和恢复](.agents/skills/claude-mac-readiness/references/timezone-policy.md) |
| 分项清理与程序维护 | [客户端清理](.agents/skills/claude-mac-readiness/references/client-cleanup.md) · [浏览器清理](.agents/skills/claude-mac-readiness/references/browser-cleanup.md) · [环境痕迹与非法工具清理](.agents/skills/claude-mac-readiness/references/trace-and-illegal-cleanup.md) |
| 排障、订阅、手机端与账单 | [事故与申诉](.agents/skills/claude-mac-readiness/references/incident-and-cleanup.md) · [账号准备](.agents/skills/claude-mac-readiness/references/account-preparation.md) · [手机端检查](.agents/skills/claude-mac-readiness/references/mobile-guidance.md) · [账单核对](.agents/skills/claude-mac-readiness/references/billing-checks.md) |
| 出口选型、线路优化与专项工具 | [路线与线路优化](.agents/skills/claude-mac-readiness/references/deployment-routes.md) · [专项执行能力](.agents/skills/claude-mac-readiness/references/execution-capabilities.md) |
| 更新、恢复与交付报告 | [生命周期](.agents/skills/claude-mac-readiness/references/lifecycle-checks.md) · [恢复与验收](.agents/skills/claude-mac-readiness/references/recovery-and-acceptance.md) · [报告面板](.agents/skills/claude-mac-readiness/references/report-dashboard.md) |
| Windows 专项参考 | [Windows Skill](.agents/skills/claude-windows-readiness/SKILL.md) · [原生系统与防火墙检查](.agents/skills/claude-windows-readiness/references/windows-checks.md) |

---

## 交流与定制服务

<table>
  <tr>
    <td valign="top">
      <p><strong>如果不会配置，或者懒得自己折腾，可以直接联系我；需要稳定的纯净独享节点也可以找我。</strong></p>
      <ul>
        <li><strong>1 对 1 环境配置／排障：200 元／次</strong><br />不会配环境、代理规则调不通或客户端报错，1 对 1 协助配好并核验。</li>
        <li><strong>纯净独享节点：200 元／月</strong><br />稳定纯净独享出口，直接适配本套 Claude 环境方案。</li>
      </ul>
      <p><strong>加微信请务必备注好来意</strong>（例如“配置 Claude 环境”或“咨询独享节点”）。</p>
      <p><sub>说明：本仓库 Skill 完全开源免费，按文档即可自助完成配置；以上服务仅为方便需要省心协助或纯净节点的朋友提供。</sub></p>
    </td>
    <td align="center" width="230">
      <img src="docs/assets/wechat-qr.jpg" alt="微信加好友二维码（请备注来意）" width="210" />
    </td>
  </tr>
</table>

---

## 开源协议与出处声明

- 本项目由 **LOM2729** 开源维护，唯一官方仓库：`https://github.com/LOM2729/claude-environment-check`
- 本仓库采用 **[GNU GPL-3.0](LICENSE)** 协议开源：**本 Skill 与源码完全免费开源，谨防付费搬运倒卖**。任何二次分发或修改版本必须保留原作者署名、原仓库链接，并继续以 GPL-3.0 协议开源。


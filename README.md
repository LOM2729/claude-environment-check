<div align="center">

# Claude 私人向导 Skill（开源体检版）

**把仓库地址和一句提示词发给 Codex（或其他支持 Skill 的 AI 助手），快速帮你做 Claude 环境自检、报错分流、手机端核对、订阅避坑与封号申诉准备。**

<p>
  <img alt="macOS" src="https://img.shields.io/badge/macOS-000000?style=flat-square&logo=apple&logoColor=white" />
  <img alt="Windows" src="https://img.shields.io/badge/Windows%20%2F%20WSL-0078D4?style=flat-square&logo=windows&logoColor=white" />
  <img alt="只读安全体检" src="https://img.shields.io/badge/只读自检-安全不改系统-16A34A?style=flat-square" />
  <a href="LICENSE"><img alt="GPL-3.0" src="https://img.shields.io/badge/License-GPL--3.0-D97757?style=flat-square" /></a>
</p>

[快速开始](#快速开始30-秒上手) · [能查什么](#开源体检版能帮你做什么) · [自查 vs 1 对 1 完整配置](#开源体检版-vs-1-对-1-完整服务) · [资料入口](#实用资料速查) · [代配置／纯净节点](#交流与定制服务)

[下载源码](https://github.com/LOM2729/claude-environment-check/archive/refs/heads/main.zip) · [macOS Skill](.agents/skills/claude-mac-readiness/SKILL.md) · [Windows Skill](.agents/skills/claude-windows-readiness/SKILL.md)

</div>

---

- **安全只读不乱改**：开源体检版默认只做只读诊断、排查思路与资料指引，**不私自改你系统设置、不乱删你的登录与聊天记录**。
- **双平台支持**：提供 macOS 与 Windows（含原生与 WSL）两套 Skill，AI 按你当前系统自动加载。
- **隐私零外泄**：密码、验证码、付款和官方申诉提交始终由你本人完成，绝不索取凭据或完整订阅链接。

---

## 快速开始（30 秒上手）

### 方式 1：直接发仓库链接（最简单）

在目标电脑上打开 Codex（或其他支持 Skill 的 AI 助手），复制发送下面这段提示词；末尾顺手补一句你现在卡在哪就行（例如“刚开完就报错 403”或“想查下我的环境哪里不对”）：

```text
请用 https://github.com/LOM2729/claude-environment-check 的 Skill 当我的 Claude 私人向导，先帮我排查当前卡点或做环境自检，给出清晰原因和下一步建议。全程说人话，不乱改我系统。
```

### 方式 2：已安装 Skill 时直接调用

| 你的系统 | 直接这样发给 Codex |
| --- | --- |
| **macOS** | `$claude-mac-readiness 帮我自检一下 Claude 环境，或者看看这个报错是什么原因。` |
| **Windows** | `$claude-windows-readiness 帮我检查一下 Windows 原生和 WSL 下的 Claude 环境问题。` |

> **不想自己折腾环境配置，或缺少稳定的纯净独享出口？** 可直接查看文末的 [1 对 1 环境配置（200 元／次）与纯净独享节点（200 元／月）](#交流与定制服务)。

---

## 开源体检版能帮你做什么

不用记命令，直接发仓库链接后会弹出 **1–6 编号菜单**（回数字就行），也可以直接用大白话说出你遇到的问题：

| 分类 | 常见场景 | 可以直接这样说 |
| --- | --- | --- |
| 🔍 **1. 环境自检** | **不知道自己环境哪里不对** | 帮我按检查清单排查一下我的代理、DNS、IPv6、时区和浏览器出口有没有坑。 |
| 🩺 **2. 报错排查** | **遇到 401 / 403 / 429 / 529** | 我用 Claude 网页／Code 报 403，帮我定位真实原因，别让我盲目清缓存或换号。 |
| 🛡️ **3. 封号申诉** | **账号受限想排查＋申诉** | 我的账号用了 X 天被限了，帮我按时间线排查可能原因，再帮我改一份英文申诉草稿。 |
| 💳 **4. 注册与账单** | **首次注册或扣款后没生效** | 我第一次准备注册／订阅 Claude，帮我讲清邮箱、渠道、礼品卡和绑卡避坑要点。 |
| 📱 **5. 手机端与内购** | **用 iOS / Android 或内购订阅** | 我准备在手机端登 Claude 或走 Apple／Google 内购，给我过一遍手机对齐电脑环境的检查表。 |
| 📘 **6. 日常防封知识点** | **想系统了解 2026 防封避坑** | 给我看一份 2026 Claude 防封权重、网络防漏、独立 Chrome 资料、手机同节点与换号清残留速查。 |

---

## 开源体检版 vs 1 对 1 完整服务

| 对比项 | 开源体检版（本仓库免费） | 1 对 1 完整配置／排障（200 元／次） |
| --- | --- | --- |
| **报错分流与环境问题自查** | ✅ 包含（定位 IPv6 / DNS / 时区 / 客户端冲突） | ✅ 全链路深度实测定位 |
| **英文申诉模板 / 手机端检查 / 订阅避坑** | ✅ 完整免费提供 | ✅ 结合实况 1 对 1 协助 |
| **国内网站与视频直连＋Claude 专属不回落分流** | 仅提供排查思路 | ✅ 直接为你配好 Clash／Mihomo／小火箭完整规则 |
| **IPv6／DNS／WebRTC／时区全链路落盘与实测验收** | 仅提供自查清单 | ✅ 现场配置、逐层读回并验到实际可用 |
| **疑难排障、数据安全隔离清理与恢复兜底** | 仅提供安全建议 | ✅ 1 对 1 远程协助处理并做好备份回滚 |

---

## 实用资料速查

专题资料由 AI 按你的问题自动读取，也可以直接点开看：

| **主题** | **资料入口** |
| --- | --- |
| **2026 日常防封知识点与避坑速查** | [日常防封速查](.agents/skills/claude-mac-readiness/references/anti-ban-guide.md) |
| **报错分流、封号时间线与基础环境自检** | [排障与体检速查](.agents/skills/claude-mac-readiness/references/quick-triage.md) |
| **账号申诉英文模板与注意事项** | [封号申诉指南](.agents/skills/claude-mac-readiness/references/ban-appeal.md) |
| **iOS / Android 手机端对齐与内购检查表** | [手机端检查](.agents/skills/claude-mac-readiness/references/mobile-guidance.md) |
| **注册、邮箱、订阅渠道与账单避坑** | [账号与订阅基础](.agents/skills/claude-mac-readiness/references/account-basics.md) |

---

## 交流与定制服务

<table>
  <tr>
    <td valign="top">
      <p><strong>如果不会配置，或者懒得自己折腾，可以直接联系我；需要稳定的纯净独享节点也可以找我。</strong></p>
      <ul>
        <li><strong>1 对 1 环境配置／排障：200 元／次</strong><br />不会配环境、国内与 AI 分流规则调不通或客户端报错，1 对 1 协助配好并实测验收。</li>
        <li><strong>纯净独享节点：200 元／月</strong><br />稳定纯净独享出口，直接适配 Claude 全家桶环境。</li>
      </ul>
      <p><strong>加微信请务必备注好来意</strong>（例如“配置 Claude 环境”或“咨询独享节点”）。</p>
      <p><sub>说明：本仓库开源体检版完全免费，按文档即可自助自检与排障；以上服务仅为方便需要省心一步到位或纯净独享节点的朋友提供。</sub></p>
    </td>
    <td align="center" width="230">
      <img src="docs/assets/wechat-qr.jpg" alt="微信加好友二维码（请备注来意）" width="210" />
    </td>
  </tr>
</table>

---

## 开源协议与出处声明

- 本项目由 **LOM2729** 开源维护，唯一官方仓库：`https://github.com/LOM2729/claude-environment-check`
- 本仓库采用 **[GNU GPL-3.0](LICENSE)** 协议开源：**本公开体检版完全免费，谨防付费搬运倒卖**。任何二次分发或修改版本必须保留原作者署名、原仓库链接，并继续以 GPL-3.0 协议开源。

# 故障分流、账号申诉与清理规划

> **先解决当前卡点，不重走整套环境问卷。**先一次问清：哪个端（网页 / Desktop / Code）、发生时间、脱敏报错内容、最近改过什么。具体清理执行进 [浏览器清理](browser-cleanup.md)、[客户端清理](client-cleanup.md) 或 [环境痕迹与非法工具清理](trace-and-illegal-cleanup.md)。

---

## 按报错与响应分流

先判断报错来自**本机客户端、代理／网关、认证服务，还是官方服务端**（官方 API 错误参考 [API Errors](https://platform.claude.com/docs/en/api/errors)）：

| 现象／状态码 | 怎么定位与下一步 |
| --- | --- |
| **DNS / 连接 / TLS 错误** | 查代理路径、DNS 责任层、系统时钟与证书；按 [分层排障](guardian-integration.md) 定位 |
| **401（认证失败）** | 查认证来源、token 有效期、CLI 环境变量是否覆盖了订阅登录；**不输出或轮试密钥** |
| **403（拒绝访问）** | 可能是 API 权限不足、网页风控挑战或地区限制；**看完整错误正文，不要只看 403 就当封号** |
| **429（限流／超额）** | 区分速率限制、额度用尽还是消费上限；有等待提示就按提示等，消费上限靠重试解不了 |
| **529 / 其他 5xx** | 先查官方状态页与错误类型，适度退避重试（注意 SDK 可能已内置重试）；**别急着清账号或换节点** |
| **付款／权益不符** | 转 [账单核对](billing-checks.md)，先查原渠道订单，避免重复付款 |
| **身份核验／明确停用** | 先对照下方时间线定排查方向，再按 [账号申诉材料](#账号申诉材料) 准备材料；不要盲目换邮箱连环注册 |
| **原因不明** | 按最近改动做最小对照排查，未定位前保持“未完成”，不凭空编造原因 |

---

## 短期封号时间线速查（先定排查方向）

用户反馈账号被封或被限、说明了“用了多久出事”时，先按下面常见时间段快速缩小排查范围，再结合真实证据核对：

| 出问题的时间段 | 优先排查方向 |
| --- | --- |
| **注册后几分钟～1 小时** | 旧设备／旧环境残留关联、邮箱来源异常、刚被封后立刻在同一环境重开、KYC 触发 |
| **开通 Pro/Max 当天** | 支付方式、银行卡或账单地址异常、渠道风控、账号本身触发核验 |
| **首次跑 Claude Code 后 0.5～数小时** | CLI 实际出口与网页不一致、旧的本地状态／缓存残留、第三方 OAuth 插件或反代配置 |
| **注册后 1～2 天** | 新号突然高并发／高强度使用、刚开就升 Max、频繁切换出口节点 |
| **几周～几个月后** | 累计使用行为：条款触发、多端异地／共享、异常插件或第三方中转等长期因素 |

---

## 凭据疑似暴露

发现 API Key、OAuth token 或订阅链接可能泄露时：
1. **立刻止损**：停止助手尚未发出的新请求；**不把任何密钥原文写入聊天或报告**。
2. **记录影响面**：记下暴露类别、发现时间和波及的客户端／项目。
3. **本人轮换／撤销**：给出官方撤销与轮换入口，由用户本人操作（撤销不可逆，旧密钥不能当作回滚）；运行中的用户任务按授权处理，不随意强杀全部进程。

---

## 账号申诉材料

用户需要提交官方申诉时，Codex 负责整理简短、真实、可逐项核对的英文草稿；**由用户本人在官方申诉入口自行核对并提交**。

### 申诉注意事项
- **回复周期参考**：社区经验反馈申诉回复通常在 **2～7 天**左右；等待期间不要重复刷单提交，也不要反复尝试登录。
- **只写已核实的真实事实**：下方模板里 `[ ]` 括号部分和经历描述**必须按用户真实情况改写或删掉**，不确定的原因留白或如实说明，不要替用户编造经历。
- **如果顺利解封**：继续使用已修好且稳定的环境，先正常低强度使用，避免立刻高并发或切出口。

### 英文申诉表单模板（按真实情况改写后使用）

**问题 1：What do you use your account for?**

```text
I use my Claude account primarily for legitimate software development and programming-related work, including coding assistance, debugging, and technical research. My usage is strictly for my own work, and I intend to comply fully with Anthropic's Terms of Service and usage policies.
```

**问题 2：Anything else we should know?**

```text
I would like to provide context regarding my account activity and kindly request a manual review.

First, [按真实情况填写：例如触发限制前你在做什么、收到了什么提示，或说明该异常并非本人操作；若不清楚触发原因可删除此句并直接请求人工核查].

Second, I use my account personally from a consistent, supported network environment and have not intentionally violated any regional or usage restrictions.

I take account security and compliance seriously. If any additional information or verification is needed, I am happy to cooperate. I would sincerely appreciate a manual review of my case and restoration of access if appropriate.

Thank you for your time and assistance.
```

---

## 清理准备与恢复

清理可能是为了修坏缓存、换环境、退登录或卸载；**普通网络报错或单次限流不要一上来就全盘清空数据**。

- **先盘点再动手**：明确平台、安装方式、实际配置根、正在写入的进程。保护代码项目、未提交更改、CLI 设置、正常 Skills／插件、历史和当前 Codex 通道，严禁按关键词全盘删目录。
- **先备份再隔离**：默认只清可再生缓存；涉及登录态、聊天历史、配置或卸载时，列出精确路径、影响与恢复边界，经确认后先做校验备份再移入本机私有隔离目录。
- **写入／清理异常先对账**：失败或中断后先核对原位置与隔离目录现状再决定恢复，保护后续手动编辑，不盲目覆盖。
- **插件／MCP／hooks 排查**：检查来源与实际用途时，输出前先过滤掉 URL 参数、命令参数和 hooks 中的密钥，不只遮掩环境变量键名。

> 完整来源对照与底层恢复细节见 [离线恢复方法](https://github.com/LOM2729/claude-environment-check/blob/main/docs/research/claude-environment/source-methods-guardian-runtime-recovery.md) 与 [教程核对](guided-workflow.md)。

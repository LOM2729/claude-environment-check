# 账单与订阅权益核对

> **适用范围**：已扣款但仍显示 Free、网页与 Claude Code 额度不一致、准备升级／续费，或需要核对账单状态时读本页。首次订阅先读 [账号与订阅准备](account-preparation.md)；遇到报错、身份核验或账号受限进 [事故分流](incident-and-cleanup.md)。

---

## 1. 先分清扣款渠道与计费体系

| 入口／产品 | 在哪里核对 | 关键区分 |
| --- | --- | --- |
| **网页 Pro / Max** | 用户本人在对应账号 `Settings → Billing` 看当期计划与最近付款状态 | 参考 [官方账单 FAQ](https://support.claude.com/en/articles/8325618-paid-plan-billing-faqs) |
| **Apple / Google Play 内购** | 在 App Store / Google Play 订单与订阅页核对收据与订阅状态 | 先确认原购买渠道，**不要去网页重复买** |
| **API / Console / 云平台** | 在对应控制台看余额与用量，并检查 CLI 是否被环境变量覆盖了认证 | 聊天订阅与 API 独立计费（见 [官方说明](https://support.claude.com/en/articles/9876003-i-have-a-paid-claude-subscription-pro-max-team-or-enterprise-plans-why-do-i-have-to-pay-separately-to-use-the-claude-api-and-console)） |

---

## 2. 四步快速定位（不收集敏感信息）

1. **核对是否同一账号与登录方式**：请用户本人确认客户端登录的账号与付款账号一致（特别是同邮箱的“Google 授权登录”与“邮箱登录”可能是两个账号）；**不收集**完整邮箱、银行卡号、地址、身份资料或订单私链。
2. **区分三件事**：① 付款成功（历史 Receipt 仅说明某笔交易，Invoice 看应付／已付／状态）② 订阅当前生效 ③ CLI 确实在使用这份订阅（排查 `ANTHROPIC_API_KEY` / `ANTHROPIC_BASE_URL` 覆盖）。
3. **已扣款未同步权益**：先在原渠道核对订单是否已扣款，再走官方 App 的“恢复购买”或原渠道官方客服；不要为了测试反复付款、清登录态或重开新号。
4. **涉及身份核验（KYC）**：按 [官方身份核验说明](https://support.claude.com/en/articles/14328960-identity-verification-on-claude) 由用户本人在官方页面操作（确保出口与平时一致）；不指导填写虚假地区或虚假账单地址，也不把 Support PIN 等敏感码写入助手记录。

---

## 3. 升级与续费核对清单

动手升级前先确认 4 件事：
- 当前账号、原购买渠道（网页 / Apple / Google）及原订阅是否仍生效；
- 当期目标套餐的价差、生效时间与续费规则（以当期官方页为准）；
- 若原渠道存在待处理扣款，先解决原订单再升级，避免产生双订阅；
- 第三方卡平台或礼品卡教程只作参考线索，账单地址须填发卡商提供的真实账单地址（不要随意填免税州），不通过不透明代充或共享渠道付款。

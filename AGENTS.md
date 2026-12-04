# Claude 私人向导工作区入口

给 Agent / Codex 的阅读与路由说明：

1. **启动顺序**：先读 `START-HERE.md`，再按目标平台加载 `.agents/skills/claude-mac-readiness/SKILL.md` 或 `.agents/skills/claude-windows-readiness/SKILL.md`。按本轮需求加载模块，**不要覆盖用户全局同名 Skill**。
2. **任务分流**：
   - 首次／完整配置：严格按对应 Skill 下的 `references/five-step-setup.md` 执行（唯一顺序）。
   - 排障、清理、订阅、申诉等局部任务：从 `references/workflow-methods.md` 进入对应专题。
3. **操作边界**：
   - 纯资料查询或 Skill 文档维护：只读写文档，不触发设备采集、网络探测、安装或清理。
   - 仅收到配置文件（未操作真实设备）：只交付离线分析或候选配置，不得汇报“已在目标机生效”。
   - 默认策略、网络前置核验、恢复流程和手动重启交接以对应 Skill 为准，不在本文件重复维护。
4. **研究归档**：来源对比与调研文档统一放在 `docs/research/claude-environment/`，仅在用户要求做完整来源／方法对照时按需读取，日常任务不要遍历。

# 嘉立创操作与来源

## 会话和工具

- 使用前看当前 MCP 工具帮助或本机 `lceda-pro --help`。内置 MCP 可通过 `doctor`、`session.list`、`invoke` 验证编辑器在线与目标会话。按实际工具模式查接口参数、枚举和版本。Run API Gateway V2 的 `eda_*` 工具用它自带的连接与操作说明。
- 批量操作前读取目标工程的实际路径、版本、页和 PCB。按命令语义选择工程树、画布或原理图 Source API。需要活动文档的 API 先打开并等文档就绪。读取实际引脚和焊盘坐标后再生成连线，保留精度并确认单位、镜像和旋转方向。
- 批处理按可核查阶段提交，并记录返回的 ID 和实际业务结果。原理图写入后按当前版本使用文档一致等待接口，落盘前后使用持久化等待接口。存在异步变更时轮询实际状态。超时后先确认是否已部分写入，再决定续做、回滚或恢复副本。
- 对已有板先备份或取得可恢复的基线。以实时编辑器和副本隔离修改。避免编辑器监听同一工程时并发写入底层文件。保留项目目录内相对资源。比较重开前后的网络名、图元、封装、引用和规则。

[官方 CLI 指南](https://prodocs.lceda.cn/cn/api/guide/cli.html) · [官方 Agent CLI 文档](https://prodocs.lceda.cn/public/docs/cli-for-ai.html) · [原理图转 PCB 与更新](https://prodocs.lceda.cn/cn/schematic/design-update-convert-schematic-to-pcb/index.html) · [嘉立创原理图检查](https://prodocs.lceda.cn/cn/schematic/design-check-drc/)

## 如何查资料

1. 用器件完整订货型号加 `datasheet`、`hardware design guide`、`layout`、`errata` 查原厂。对同家族多个封装查具体订货后缀。用产品页或最新版资料核对 revision 和生效范围。
2. 对协议、电压、电流、安规、环境等适用要求查标准发布机构、芯片厂商和目标板厂。对工艺按目标厂商与实际订单选项取值。工具行为按已安装版本查询。供应商资料用于核对采购和库存。
3. 对关键决定保存短记录，包括涉及位号或网络、所选结论、数据来源链接和文档版本或章节。遇到冲突时说明冲突范围和采用依据。社区帖子、参考板和示例 Skill 可用于发现问题和检查方法，其示例数值要结合项目复核。

## 可选上游工作流

- 研究批量操作与工具可用性时查 [easyeda-cli](https://github.com/easyeda/easyeda-cli-skill)。浏览器或 V2 接入查 [Run API Gateway V2](https://github.com/easyeda/eext-run-api-gateway)。
- 补充原理图和 PCB 审查时查 [airhardware 的 easyeda-design](https://gitee.com/openLuat/airhardware/blob/master/10_SKILLS/easyeda-design/SKILL.md) 与 [jlceda-pcb](https://github.com/LuweiLiao/jlceda-skill/blob/main/skills/jlceda-pcb/SKILL.md)。需要架构候选、选型评审或 BOM 风险评估时查 [NextBoard](https://github.com/LeoKemp223/NextBoard/blob/main/skills/hardware-solution/SKILL.md)。
- 测试离线工程生成、专项原理图能力或独立布线时分别评估 [easyeda-eprj3](https://github.com/easyeda/easyeda-eprj3-skill)、[easyeda-enhanced-schematic](https://github.com/easyeda/easyeda-enhanced-schematic-skill) 和 [lceda-pcb-automation](https://github.com/v0id-byte/lceda-pcb-automation)。按任务审阅依赖并在副本验证，使用原生 EDA 检查和可复现结果验收。

# 变更记录

## [Unreleased]

### 变更
- 从项目仓 `ai-test-framework` 的 `.claude/skills` 独立为公共技能库，保留原有提交历史。
- 移除技能内的宿主项目绝对路径：`design-testcases` 的环境准备改为相对项目根目录解析，`test-report` 的凭证路径改为项目根目录 `.env`。
- 新增 `README.md` 与 `.gitignore`，约定技能产物不写回技能目录。
- 脱敏：`bug-analysis` 示例中的内网 Base URL 改为 `{base_url}` 占位。
- 技能产物目录由技能目录迁移到项目侧：`design-testcases` 工作区默认落在 `reports/.skill-workspaces/`，支持 `--workspace_root` 与 `SKILL_WORKSPACE_DIR` 覆盖；`db_config.json` 优先读项目根目录。
- `design-testcases` 与 `test-report` 增加产物归档到交付物库 `UR-*/` 的步骤。
- 知识库与交付物库合一（it-nas 即知识库）：技能内知识库路径统一改为「知识库根」相对形式——`Common/业务规则`、`Common/踩坑记录`、`Common/变更记录`、`impact-index.yaml`；知识库根默认取代码仓 `knowledge/<ProjectName>/`（submodule）。
- `requirement-enrichment` 新增模式 C（增量接入）：承运商/渠道/接入对象产出一份接入需求，按基础配置 → 核心业务 → 下游 → 收尾 → UI → 回归分章；接口基线/参数主数据只作引用资料，不单独评审。
- `review-requirements` 支持 onboarding 评审：一份接入需求为唯一门禁对象，`interface_baseline` / `carrier_master` 只做引用一致性检查；知识库写回改为承运商规则页 + 可选接口规则页。
- `split-requirements` 支持增量接入拆分：按流程阶段拆 AC，新增 `stage` / `interface` / `carrier` / `scope` / `ap_ref` 字段与 `AC-<STAGE>-<NNN>` 编号。
- `test-workflow` 增加文档类型路由：新承运商/接入对象走单份接入需求；更新模块化产物路径与 onboarding 门禁。
- `split-requirements` 新增「数值规则表逐行拆分」：阈值表/分段表/人工处理费表等每一行/条件必须有 AC，验收带约束ID、比较符、阈值、精度、边界点与数据来源；缺行/缺边界不得移交。
- `design-testcases` 强化 Step 5.5「数值规则表逐行完整性」：每行登记 `constraints.json`，必须出 `下界-精度 / 下界 / 上界 / 上界+精度`，并输出表行覆盖表；缺行/缺边界不得导出。
- `review-testcases` 新增「数值规则表逐行覆盖」检查与门禁：缺行、缺边界点或“部分覆盖”未登记 Q 按高级问题拒绝通过。

### 待办
- `manual-order-quote-flow` 的业务参数改为读取项目配置，剥离业务常量。
- `design-testcases` / `review-testcases` / `test-script` / `test-report` 对齐 onboarding AC 的 `stage` / `interface` / `carrier` 字段与流程阶段覆盖。

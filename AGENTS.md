<!-- DAILYPILOT-DELIVERY:START -->
## 项目发布与归档契约（DailyPilot 自动联动：WaferInspectionGpu-swm）

- **机读配置**：`.delivery.json`
- **唯一版本号文件**：`VERSION`（SemVer：`Major.Minor.Patch`）
- **唯一交付收口目录**：`release/`（按 `docs/`、`lib/`、`bin/`、`models/`、`config/` 分类）
- **标准发布命令**：`powershell -ExecutionPolicy Bypass -File scripts/release.ps1`
- **AI 自动版本迭代与说明（双轨模式）**：
  - 临时调试、实验验证、未通过测试：不修改 `VERSION`，不触发发布。
  - Bug 修复、性能优化、参数微调、文档修订：由 AI 执行 `Patch +1`。
  - 新增功能模块、对外 API 或新工具：由 AI 执行 `Minor +1`。
  - 破坏性接口变更：由 AI 执行 `Major +1`。
  - AI 同步更新内嵌版本元数据，并撰写简洁的中文变更说明写入 `release/.release_notes.md`；发布时必须以 `-Mode ai`（自动设置 `DAILYPILOT_AI_RELEASE=1` 与 `NO_POPUP=1`）静默执行，不得被旧 Git 日期脚本覆写或弹窗阻塞。
  - 仅在开发者本地手动编译（`-Mode manual` 或未带 AI 标记）时，脚本才回退依据 Git 提交历史推导版本与更新说明。
- **核心产物门禁与防污染**：
  - 严禁将 `dbg*`、`*.pdb`、`*.obj`、`*.tmp`、临时测试图片或原始数据集写入 `release/`。
  - 二进制/应用类项目严禁在仅含说明文档（如只含 `README.md`）时触发归档；若工程 `<OutDir>`/`<OutputPath>` 指向外部绝对路径，须按精确文件名拉取最新产物。
- **交付收尾**：调用 `scripts/release.ps1 -Mode ai -Notes "..."` 触发 DailyPilot 按 `smart_auto` 自动归档入 CAS 不可变版本库（含 >300MB 异常大文件或仅后台静默监听发现改动时，先入待发布收件箱待确认）。
<!-- DAILYPILOT-DELIVERY:END -->

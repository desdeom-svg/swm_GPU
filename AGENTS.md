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
  - **多分支独立迭代**：`main`/`master` 使用纯净 `X.Y.Z`；其他分支自动按 `X.Y.Z-<branch-slug>` 独立维护基准版与递增序列，互不覆盖。
  - 仅在开发者本地手动编译（`-Mode manual` 或未带 AI 标记）时，脚本才回退依据 Git 提交历史推导版本与更新说明。
- **核心产物门禁与防污染**：
  - 过程文档（设计稿、测试 CSV、排查记录、对比图）统一放在 `.ai_docs/` 或 `scratch/`，严禁进入 `release/`；`release/docs/` 仅允许正式说明文档（`.md`/`.pdf`/`.docx`）。
  - 严禁将 `dbg*`、`*.pdb`、`*.obj`、`*.tmp`、备份文件（`*.bak`/`*-bak.*`/`*_old.*`）、临时测试图片或原始数据集写入 `release/`。
  - `scripts/release.ps1` 采用 **Clean Stage 干净收口**（先写 `.release_notes.md` → 编译 → `.release_staging/` 过门禁 → 替换 `release/`），并读取 `.delivery.json` 的 `sources` 与 `required_artifacts`；二进制/应用类项目严禁仅含文档或缺少必含产物就触发归档。
- **交付收尾**：调用 `scripts/release.ps1 -Mode ai -Notes "..."` 触发 DailyPilot 按 `smart_auto` 自动归档入 CAS 不可变版本库（含 >300MB 异常大文件或仅后台静默监听发现改动时，先入待发布收件箱待确认）。
<!-- DAILYPILOT-DELIVERY:END -->

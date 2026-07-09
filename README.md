# Context Vocab Companion

一个面向网页阅读的英语主动词汇训练浏览器插件。

> 当前主仓：`/Users/qiaoxiaoyuan/Documents/划词助手`。后续开发、复盘、构建和验收都以本目录为准；旧目录只作为历史来源，不再作为推进位置。

它不是普通划词翻译工具，而是把「网页阅读中遇到生词」变成一个学习闭环：

1. 划词后先做语境猜测，也允许选择「完全不认识」。
2. 再显示当前语境下最可能的释义、音标、发音和词典内容。
3. 保存单词、原句、上下文、网页来源和当前义项。
4. 每天用原句识别、填空、英译/中译英、造句来做主动提取。
5. 按表现进入 1 天、3 天、7 天、30 天、60 天、90 天、180 天复习队列。

## 安装试用

1. 从 GitHub Releases 下载最新的 `context-vocab-companion-*-public.zip` 并解压。
2. 打开 `chrome://extensions`（Edge / Arc 同理），开启右上角「开发者模式」。
3. 点「加载已解压的扩展程序」，选择解压出的文件夹。
4. 更新版本时重复以上步骤前，先在设置页点 **Export JSON** 备份数据；重装后用 **Import JSON** 恢复。

公开版内置开源 ECDICT 词库，发音使用浏览器语音合成；数据默认全部保存在本地，隐私说明见 [PRIVACY.md](./PRIVACY.md)。发布与上架流程见 [docs/RELEASE.md](./docs/RELEASE.md)。

## 文档入口

长期文档：

- [BRIEF.md](./BRIEF.md)：项目长期纲领。
- [DESIGN.md](./DESIGN.md)：多邻国启发的教育产品视觉与 UX 风格。
- [ARCHITECTURE.md](./ARCHITECTURE.md)：浏览器插件技术架构建议。
- [ROADMAP.md](./ROADMAP.md)：完整产品里程碑。
- [docs/LEARNING_MODEL.md](./docs/LEARNING_MODEL.md)：学习机制、复习算法与主动提取设计。
- [docs/EUDIC_INTEGRATION_SPIKE.md](./docs/EUDIC_INTEGRATION_SPIKE.md)：欧路词典集成调研计划。
- [AGENTS.md](./AGENTS.md)：给 Codex / Claude 的入口文档。
- [CLAUDE.md](./CLAUDE.md)：Claude 入口提示。

首版迭代：

- [iterations/v1-mvp/PRD.md](./iterations/v1-mvp/PRD.md)：MVP 产品需求文档。
- [iterations/v1-mvp/.plan/plan.md](./iterations/v1-mvp/.plan/plan.md)：首版实施计划。
- [iterations/v1-mvp/.plan/phases/](./iterations/v1-mvp/.plan/phases)：分阶段任务。
- [iterations/v1-usability-repair/PRD.md](./iterations/v1-usability-repair/PRD.md)：下一轮可用性修复需求。
- [iterations/v1-usability-repair/.plan/plan.md](./iterations/v1-usability-repair/.plan/plan.md)：真实使用问题修复计划。

记录：

- [CHANGELOG.md](./CHANGELOG.md)：文档和产品变更记录。
- [PROJECT_REVIEW_2026-07-02.md](./PROJECT_REVIEW_2026-07-02.md)：迁移与当前效果复盘。

## 当前状态

当前已经完整迁入到本目录，包含源码、配置、脚本、文档、`public/dictionary.json`、本机个人使用的 OALD8 双解数据/发音资源，以及 `.output/chrome-mv3/` 构建产物。依赖已在本目录重新安装。

产品状态要按真实使用重新评估：框架和主闭环已经搭出来，但还没有达到“稳定解决网页阅读生词问题”的使用效果。下一轮优先级不是继续堆功能，而是修真实使用路径里的 bug、误触发、义项不准、交互负担和复习效率问题。

v1-mvp 的 Phase 01-05 在旧工程记录中已完成，Phase 05 包含设置页、隐私说明、错误状态、空状态、等价 E2E、构建和 zip 打包。迁入后本目录已经通过 `pnpm lint`、`pnpm test`、`pnpm typecheck`、`pnpm build`。

修复轮次 2（划词 + 离线词典）：

- 修复「划一个词却选中后面整段」的划词浮窗干扰问题（见 [CHANGELOG](./CHANGELOG.md)）。
- 接入完全离线的英汉词库（基于 ECDICT，约 5.6 万高频词），让划词后能给出多个真实候选释义，「先猜后查」真正可用。词库纯本地、不联网。

轮次 4（OALD8 英汉双解 + 真人发音）：

- 主词典换成牛津高阶**英汉双解**（第8版·双语切换版）：划词候选用中文释义，查证显示英文释义 + 中英双语例句。ECDICT 作为未收录词的兜底。
- **真人发音**：从 OALD8 抽取约 3.2 万个英式发音，Listen 按钮播放真人发音，失败时回退浏览器 TTS。
- ⚠️ OALD8 文本与音频为商业版权数据，`public/oald8.json` 与 `public/audio/` 仅供本机个人使用，已 `.gitignore`，不提交、不分发；缺失时自动降级为仅 ECDICT。重新生成见 `scripts/build-oald8-dictionary.py`。
- 构建产物约 121MB（含发音），可用 Chrome 开发者模式加载 `.output/chrome-mv3/`。

## 本地开发

```bash
pnpm install
pnpm dev
pnpm typecheck
pnpm lint
pnpm test
pnpm build
```

构建产物输出到 `.output/chrome-mv3/`，可以用 Chrome/Edge 开发者模式加载该目录。

## 隐私与权限

MVP 默认本地优先：网页原句、生词、复习记录、评分和造句只保存在本机 IndexedDB。当前版本不上传网页内容，不做云同步，也不接入账号系统。

当前 manifest 只声明 `storage` 权限，用于保存用户设置。内容脚本在 `http://*/*` 和 `https://*/*` 页面运行，以支持网页划词；不请求 tabs、history、cookies、clipboard 等高风险权限。

英汉词库随扩展打包为本地资源（`public/dictionary.json`，基于 [ECDICT](https://github.com/skywind3000/ECDICT)），仅在扩展自有 origin 的 background 中加载，查词全程不联网、不上传所选词，网页也无法读取该词库。

## 手动验收建议

1. 运行 `pnpm build`。
2. 在 Chrome/Edge 开发者模式加载 `.output/chrome-mv3/`。
3. 打开 3 个普通英文网页，划选单词，选择“不认识 / 没法猜”，保存到生词本。
4. 打开插件 popup，进入 Review，完成原句识别、填空、自由造句。
5. 打开 Settings，确认导出 JSON、暂停/删除词条、关闭划词浮窗、清空本地数据都可用。

下一步进入 `v1-usability-repair`：先恢复本目录工具链，再用真实网页主路径逐项修到可用。

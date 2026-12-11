# AGENTS.md —— MindNote

给 AI 编码代理的工作说明。只写读不出来的东西；与代码冲突时以代码为准。

## 项目

Obsidian 插件（id `mindnote`）：MarginNote 风格 Markdown ⇄ 可拖拽脑图，底层 mind-elixir，TypeScript 经 esbuild 打成单文件 `main.js`。核心原则（`src/parser.ts` 顶部）：**不重写不理解的东西，只原样透传** —— 用户的 `.md` 是唯一真相源。功能说明与版本记录写在 vault 的 `mindnote-readme.md` / `mindnote-version-history.md`，不写进这里。

## 加版本：看到指令就执行

| 输入 | 档位 | 含义 |
|---|---|---|
| `+1` | `major` | 整版本 +1 |
| `+0.1` | `minor` | 次版本 +0.1 |
| `+0.01` | `patch` | 修订版本 +0.01 |

不自己算档位、不追加确认；没看到这三个之一就不动版本号，改动并到下一批。抬一次版本走完这条链：

```bash
npm run bump -- <档位>          # 不带 --tag：先落文件，CHANGELOG 里还是提交标题草稿
# 改人话：CHANGELOG.md 与 mindnote-version-history.md 的条目改成「这批我能拿它干什么」
# 档位行用中文（主版本更新 / 次版本更新 / 修订更新），不出现 patch / minor / major
# 有用户可见变化就同步 mindnote-readme.md（新能力 / 命令 / 设置 / 边界）；没有则明说跳过
git add package.json manifest.json versions.json CHANGELOG.md
git commit -m "chore(release): <新版本号>"
git tag <新版本号>              # tag 名就是版本号，不带 v
npm run deploy                  # 它自己会 build，并把 manifest.json 连同两个 vault 一起更新
```

**别用 `bump --tag`**：它在改人话之前就提交并打 tag，标签里留的是草稿。手工 `git commit` / `git tag` 这两步属于本次抬版本的授权范围。

硬性约定：`package.json` 与 `manifest.json` 的版本必须逐字相同（不一致 `bump` 会直接报错，别猜）；不允许倒退版本号。

## 交付

改过 `src/` 就一条龙，不中途征求同意：`npm run typecheck` + `node tests/build-tests.cjs` → `npm run build` → `git commit` → `npm run deploy`。`main.js` / `styles.css` 入库，少一次 build 等于把旧代码提交上去。

- **部署只有 `npm run deploy`**：拷 `main.js` / `styles.css` / `manifest.json` 到 **YBOK 与 EDU 两个 vault** 并逐字节比对；缺任一目标就整次放弃。单库用 `MINDNOTE_VAULT=…`，不要手动 `cp`。
- **`main.js` 不热重载**：部署后必须重启 Obsidian（或禁用再启用）。
- **提交后 `main.js` / `styles.css` 不应再有未提交差异** —— 有就说明源码没先 build 就提交了。
- 跳过 deploy 只有三种：门禁红 → 先修（不为变绿改断言）；改法本身还没定（会动用户可见行为或落盘字节）→ 先问；只改文档 / 测试 → 说明「产物未变」。
- `src/mind-elixir-layout.{css,ts}` 是生成文件，禁止手改，重跑 `npm run extract-css`。
- 提交信息：英文前缀（`feat:` / `fix:` / `baseline:` / `docs:` / `chore:`）+ 中文正文。

## 发布口令

用户整条消息只有 `+1` / `+0.1` / `+0.01` 时，就是发布指令：按上表取档位，并授权提交、打 tag、推送、建 GitHub Release（覆盖全局规则里「未经授权不推送」的限制）。消息里还有别的内容、或写法不标准时，先问一句。

发布走两段式，`scripts/release.mjs` 负责编排，差异写在 `release.config.json`（build / test / deploy / 产物映射 / Release 资产）：

```bash
npm run release -- <major|minor|patch>   # 预发布：bump + build + 测试。不部署、不提交、不推送
npm run release -- --finish              # 用户确认后：部署 → 提交 → tag → 同步发布仓库 → push → Release
npm run release -- --undo [--force]      # 回退：预发布只还原文件；已发布则删 Release/tag 并回退发布仓库
npm run release -- --init                # 首次发布前：建 GitHub 仓库并克隆到发布目录
npm run release -- --readme              # 只刷新发布仓库的 README
npm run release -- --status              # 看当前草稿
```

- **预发布之后必须停下**，报版本号、档位、改动清单，等「发」再 `--finish`。
- 预发布与 `--finish` 之间把 CHANGELOG 那一节改成人话；Release notes 直接取这一节。
- 草稿存在时（`.release-state.json`）重复触发会被拒绝。
- 源码不进 GitHub：本仓库不配 remote。发布仓库默认在仓库同级目录 `<仓库名>-dist`（可用 `WORKBENCH_DIST_DIR` 覆盖），只放构建产物与 `CHANGELOG.md`、`README.md`。
- GitHub 直连不稳时，发布仓库用 `--init` 写入系统代理；也可用 `WORKBENCH_GIT_PROXY` 指定。

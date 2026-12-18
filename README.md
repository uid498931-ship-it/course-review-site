# course-review-site

把一门课的网课章节、老师提纲、教材 PDF 和课件，整理成可复习的**单文件 HTML 学习站**：
一份"课程资料"（章-节-目三级目录、搜索、插图）+ 一份"考点清单"（提纲问答、左字右图、聚焦、收藏、批注、编辑、填空测试、知识网络、术语释义浮窗、备份、AI 侧栏、快捷键），可打包安卓 APK，并自动同步到 GitHub Pages。

这是一个 [OpenCode](https://opencode.ai) / Claude Code 等 Agent 可用的 Skill（`SKILL.md`）。

## 在线示例

用这套流程做出来的真实课程复习页：

- https://uid498931-ship-it.github.io/Remote-Sensing-Review/

单文件、离线可用、支持深浅色与手机端。

## 安装

```bash
npx skills add https://github.com/uid498931-ship-it/course-review-site --skill course-review-site
```

或手动：把本仓库的 `SKILL.md` 放到你的 skills 目录（例如 `~/.config/opencode/skills/course-review-site/SKILL.md`）。

## 何时会用到

跟 Agent 说这类话时，它会自动加载本技能：

- "把某门课的资料整理成网页 / 复习页"
- "参考提纲和教材，做一个考点清单"
- "把这份课件整理成能离线打开的 HTML 学习站"
- "给考点清单加插图、聚焦模式、收藏、自测、笔记、术语释义"
- "把这个复习页发布成网站"

## 它规定了什么

| 部分 | 内容 |
| --- | --- |
| 产物结构 | 资料站 + 考点清单 + 教材知识库 + GitHub Pages 仓库 + 同步脚本 + 安卓 APK + 项目日志，全部单文件自包含 |
| 内容规则 | 一题一问、分点编号、分行不加句号、公式放末行、括号附注拆行、字母含义逐行、四级标题去留、不写口诀与"图 X-X"等 |
| 视觉约定 | 手写笔记风：暖纸底、中性墨主色、楷体标题、二级标题波浪线、十色荧光笔、左字右图两栏、收藏左侧轨、SVG 分层遮挡、箭头尖端对齐端点 |
| 交互清单 | 三级目录、搜索、聚焦（桌面左上角栏）、收藏、批注（Ctrl+Z、移动端工具栏在下方）、编辑、填空测试、知识网络导图、术语点击释义浮窗、站长配置备份、AI 侧栏、快捷键 |
| 手机端 | 横竖屏按钮居中、横屏标题两行与签名缩小、刘海避让、菜单与 AI 全屏覆盖、目录与工具双栏独立滚动、WebView APK 验证 |
| 持久化与安全 | localStorage 分键、不硬编码密钥、禁止空 catch、稳定 id 锚点、导入校验、站长配置与恢复本地 |
| 同步 | `sync-site.ps1` + `post-commit` 钩子 + `同步网站.bat`；APK 重建上传 Releases |

## 目录

```
SKILL.md    技能正文（Agent 读取的内容）
README.md   本文件
LICENSE     MIT
```

## 许可证

[MIT](LICENSE)

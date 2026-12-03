# 生字翻翻卡 · 交接

## ⏯️ 目前做到哪
2026-12-03 老师在班上急用，跳过方案关口直接做出可用版：选一／二年级 → 选单元 → 田字格闪卡，点卡翻出拼音＋课名，「再练练／会读了」，结束页列出多练的字。
- 线上：https://kongsi-idea.github.io/tahun1to2-bc-shizi/ （kongsi-idea 的 Vercel 帐号 12-03 整个 DEPLOYMENT_DISABLED／402，所以先放 GitHub Pages）

## 🚦 目前状态
- 课本出处：资料库 一年级华文课本.md、二年级华文课本.md 每课「生字：」行（含拼音，572＋516 字）；二年级第十七～二十二单元每单元只有一篇课文，课本本来如此
- DSKP 对照：待补（只写本机官方 PDF 核对过的代码）

## ➡️ 下一步
1. Vercel 恢复后改部署到 tahun1to2-bc-shizi.vercel.app 并上架 Hub（封面、缩图、tools-status 都还没做；tools-status.json 读出来是空的，疑似 iCloud 未下载）。

## 📋 上架前要备齐（Hub 登记在 kongsi-idea/data/tools.js，规则见 teaching-tools/agents.md）
- [ ] `standards` 能解析出主题（主题标在 dskp-index.js 节点上，同一内容跨年级同一个词；综合复习等例外才用 `topicOverride`）
- [ ] `modes`（全班投影／上台对战／各自练习／回家练习，1–3 个，第一个是主要方式）
- [ ] 缩略图 4 张：封面（看得到教的内容）→ 玩法 → 答对／答错反馈 → 老师端；按 4:3 截
- [ ] 展示名带内容词，同年级套路词不重复；slug／展示名不放月份
- [ ] 复习卷：`collection`／`setLabel` 并登记 TOOL_COLLECTIONS
- [ ] 要老师后台：data/teacher/{slug}.js ＋ TEACHER_TOOLS（不再复制 *-admin.html）

## ⚠️ 注意事项
- 本机测试：`python3 -m http.server 8791 --bind 127.0.0.1`，开 http://127.0.0.1:8791（8765 常被 Hub 本机服务占用）

## 🕐 最后更新
2026-12-03

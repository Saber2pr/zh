---
nav: works
navTitle: 作品
order: 35
rss: false
---

### Todolist App

![Todolist App](https://saber2pr.top/blog-assets/2026/12/works/todolist.webp?v=1)

待办清单原来只给人看。Agent 加入以后，计划变得更快，也越来越难追：它在拆任务、改文件、执行命令，几十轮之后还在继续，人却只能到聊天记录里往上翻。

Todolist 把这份过程放回一个固定界面。任务仍然保存在 `.todo` 文件里，可以在 VS Code 和桌面端编辑；用 Docker 部署后，浏览器里也会出现一块对应的 Web 看板。Agent 通过 HTTP JSON API 读取和写入任务树，**每完成一步就更新状态，页面检测变化后自动刷新**。人打开一个页面，就能看见它当前聚焦哪项、做完了什么，以及还剩哪些步骤。

它对接的不只有某一家 Agent。Claude Code、Codex 或自己写的脚本，只要能配置成 CLI 命令，都可以接到这条执行链路上。桌面端也可以从某条任务直接启动 Agent，把任务内容、关联链接和文件一起交给它，再用实时更新的清单确认进度。

[查看文档](https://docs.aicupa.com/)

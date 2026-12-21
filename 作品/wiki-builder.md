---
nav: works
navTitle: 作品
order: 35
rss: false
---

### wiki-builder

![wiki-builder](https://saber2pr.top/blog-assets/2026/12/works/wiki-builder.png.webp?v=1)

这个博客本身就是由 wiki-builder 生成的。写文章时只维护 Markdown，目录自然长成侧边栏；推送后，GitHub Actions 把内容构建成可以直接部署的静态 HTML。

它没有先给浏览器一个空壳，再让客户端补内容。标题、正文、导航、日期、SEO 信息和 RSS 都会在构建阶段写进 HTML，首次打开和搜索引擎看到的就是完整页面。需要交互的部分，再交给配套的 wiki 渲染器接管，例如无刷新切换文章、搜索、全屏和评论。两边使用相同的阅读栏与间距，静态页切换到 React 后不会跳动。

nav 分组、排序、文章发布时间和更新时间，也都可以从 Markdown 和 Git 历史里得到。真正想保住的原则只有一条：**让内容和目录结构承担主要工作，把构建尽量提前，把运行时的负担留到最少。**

[查看源码](https://github.com/Saber2pr/wiki-builder)

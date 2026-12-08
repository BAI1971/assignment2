# Assignment 2 · 个人博客（2025106140 白名睿）

《新媒体交互设计》第 2 次作业：**用传统方式制作个人博客**。语义化 HTML + 手写 CSS + 原生 JS，不借助任何前端框架、无构建步骤。

形态对齐课程作品站里普遍采用的个人博客结构：文章流、分类、标签、归档、关于、暗色模式、RSS 与站点地图。8 篇文章全部来自本人真实的经历材料（主持播报 / 获奖 / 组织身份 / 爱好游戏），不写空泛的课程笔记。

## 在线访问

- 博客首页：<https://bai1971.github.io/assignment2/>
- 作业 3 个人主页：<https://bai1971.github.io/assignment3/>
- 作业 4 悬疑演示：<https://bai1971.github.io/assignment4/>

## 目录结构

```
assignment2/
├── index.html             首页：刊头 + 最新文章流 + 侧栏（标签可筛选）
├── index01.html           归档页：分类按钮 / 按月归档 / 全部标签
├── index02.html           关于页：自述 + 形象照 + 基本信息
├── index0101.html         文章详情：不下场的时候（爱好与游戏）
├── index0102.html         文章详情：齐越社副社长，和另外三个身份
├── index0103.html         文章详情：三张证书
├── index0104.html         文章详情：配音大赛国一之后
├── index0105.html         文章详情：运动会播音员
├── index0106.html         文章详情：在西咸，一起读《唐诗里的西咸》
├── index0107.html         文章详情：把《唐时明月照我心》念给全场听
├── index0108.html         文章详情：站在台上：我主持过的八场活动
├── images/                logo.png + portrait.png + 8 张文章封面（脚本生成）
├── styles/
│   └── layout.css         全站统一样式表
├── scripts/
│   └── main.js            全站交互脚本
├── 404.html               404 页面
├── feed.xml               RSS 2.0 订阅
└── sitemap.xml            站点地图
```

## 规范自查

- ✅ 语义化标签：`<header>` `<nav>` `<main>` `<section>` `<article>` `<aside>` `<figure>` `<figcaption>` `<footer>` 均有使用
- ✅ HTML / CSS / JS 均带结构注释，页面命名规范（index / index01 / index02 / index0101 起）
- ✅ 目录结构：`images/`、`styles/layout.css`、`scripts/main.js`
- ✅ 全站静态、无框架、无外链依赖、无追踪脚本

## 技术说明

- 视觉：纸感浅色 + 墨黑 + 印章红，衬线标题；`data-theme` 变量切换暗色模式并记忆到 localStorage
- 交互：导航高亮、标签 / 分类筛选、阅读进度条、返回顶部、进场动画
- 内容：8 篇博文分 4 类，封面图为本地脚本生成，形象照为抠图后的透明 PNG 置于深色卡片
- 说明：文章日期为博客发布顺序，非事件发生日；事件名称与奖项均按本人提供材料核对

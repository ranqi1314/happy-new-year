# 爱心留言板 · Heart Board

> 一个零依赖、单文件的爱心留言墙。写下想说的话，让每一句都变成一颗心。

打开即用，不需要安装、不需要服务器、不需要联网 —— 双击 `index.html` 就能开始写留言。

![零依赖](https://img.shields.io/badge/dependencies-0-brightgreen)
![单文件](https://img.shields.io/badge/single--file-index.html-ff5c8a)
![协议](https://img.shields.io/badge/license-MIT-blue)

![界面预览](./docs/preview.png)

## 立即体验

- 在线版（GitHub Pages）：<https://ranqi1314.github.io/heart-message-board/>
- 本地版：下载本仓库，双击 `index.html`

## 功能

- **写留言**：署名 + 内容 + 自选爱心颜色，Ctrl / ⌘ + Enter 可直接送出
- **爱心墙**：卡片自动分栏（3 / 2 / 1 栏自适应），新留言带入场动画
- **点赞**：每条留言可以点亮一颗心，并累计收到的"心"
- **搜索**：按留言内容或昵称实时过滤
- **排序**：最新 / 最热一键切换
- **删除**：只能删除本设备写下的留言
- **备份**：一键导出 `JSON` 备份，也可把备份导回来（按 id 去重合并）
- **纯本地**：数据存在浏览器 `localStorage`，不联网、不上传、无埋点
- **响应式**：手机、平板、桌面都能用；支持 `prefers-reduced-motion`

## 数据说明

所有留言保存在**当前设备的浏览器本地存储**中，键名为 `heartBoard.v1`：

- 换设备、换浏览器、清空浏览器缓存后看不到原来的留言
- 想让留言跨设备同步，需要接入后端（见下方路线图）
- 重要留言建议定期点「导出备份」

## 目录结构

```
heart-message-board/
├── index.html        # 全部页面：HTML + CSS + JS，无外部依赖
├── docs/preview.png  # 界面预览图
├── README.md
├── LICENSE
└── .gitignore
```

## 部署到 GitHub Pages

仓库已开启 Pages，推送到 `main` 分支即自动更新：

1. 仓库 → Settings → Pages
2. Source 选择 `Deploy from a branch`，分支 `main`，目录 `/ (root)`
3. 保存后访问 `https://<用户名>.github.io/heart-message-board/`

## 自定义

| 想改的东西 | 位置 |
| --- | --- |
| 标题 / 副标题 | `index.html` 中 `<header class="hero">` |
| 爱心配色 | 脚本顶部 `COLORS` 数组（`hex` 即颜色） |
| 留言字数上限 | 脚本顶部 `MAX_LEN`，同时改 `<textarea maxlength>` |
| 背景漂浮爱心数量 | `initHearts()` 里的循环次数 `18` |
| 示例留言 | `demoMessages()`，不需要可返回空数组 |

## 路线图

- [ ] 接入 Supabase / Firebase，实现真正的跨设备留言与匿名身份
- [ ] 留言配图与表情
- [ ] 单条留言生成分享卡片
- [ ] 导出为图片长图

## 许可

[MIT](./LICENSE) © 2026 ranqi1314

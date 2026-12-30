# 爱心留言板 · Heart Board

> **💬 消息库 = 就是这个公开仓库的 Issue #1：<https://github.com/ranqi1314/heart-message-board/issues/1>**
> 私聊页 `chat.html` 读写的全部消息都在这一个 Issue 里，点进去就能看、能直接评论。

<p align="center">
  <a href="https://github.com/ranqi1314/heart-message-board/issues/1"><img src="https://img.shields.io/badge/%E7%A7%81%E8%81%8A%E5%AE%A4-Issue%20%231-ff5c8a?style=for-the-badge" alt="私聊室 Issue #1"></a>
  <a href="https://ranqi1314.github.io/heart-message-board/chat.html"><img src="https://img.shields.io/badge/%E8%81%8A%E5%A4%A9%E9%A1%B5-chat.html-ff9dbb?style=for-the-badge" alt="聊天页"></a>
  <a href="https://ranqi1314.github.io/heart-message-board/"><img src="https://img.shields.io/badge/%E7%95%99%E8%A8%80%E5%A2%99-%E5%9C%A8%E7%BA%BF%E7%89%88-2ea44f?style=for-the-badge" alt="在线留言墙"></a>
</p>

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
- **私聊室**：`chat.html` 把这个仓库的 Issue 当聊天通道，两人一对一私聊

## 私聊室（公开仓库 Issue 版）

GitHub 没有私信功能，但 **Issue 的评论区可以当消息流**。`chat.html` 只负责把这段消息流渲染成聊天气泡，聊天内容一条都不存在页面里：

- **页面**（GitHub Pages）：<https://ranqi1314.github.io/heart-message-board/chat.html>
- **消息库**（就是这个公开仓库的 Issue）：[Issue #1](https://github.com/ranqi1314/heart-message-board/issues/1)

![私聊室预览](./docs/chat-preview.png)

每条消息 = 该 Issue 下的一条评论，所以：

- 一行配置都不用，也能直接在 GitHub 网页那个 Issue 里聊（只是要手动刷新）
- 配好令牌后 15 秒自动拉新消息，支持撤回自己的消息、Enter 发送
- 填上「对方 GitHub 用户名」后，**别人在 Issue 里插话会被自动过滤**，只显示你们俩
- 单条上限 4000 字，认证后 API 限额 5000 次/小时，15 秒轮询远用不满

### 三步配置

1. 生成 **fine-grained token**（<https://github.com/settings/personal-access-tokens/new>）：Repository access 选 `Only select repositories` 勾上 `heart-message-board`，Permissions 只勾 **Issues: Read and Write**，建议 90 天过期。
2. 对方用自己的 GitHub 账号重复第 1 步 —— 公开仓库的 Issue 谁都能评论，**不需要加协作者**，各自把令牌填进自己的浏览器。
3. 打开 `chat.html`，填仓库名、Issue 编号、对方用户名、令牌，点「保存并连接」。令牌只存在**这台设备**的浏览器里，不上传、不写进仓库。

### 隐私边界（公开仓库要知道）

- 公开仓库的 Issue **任何登录 GitHub 的人都能打开阅读**，保密性只靠"没人知道你用了哪个 Issue"。要真私密，把仓库框改成私有仓库名（如 `ranqi1314/heart-chat-data`，需把对方加成协作者），页面逻辑完全通用。
- 任何 GitHub 用户都能往公开 Issue 里评论，所以务必填「对方用户名」做白名单过滤；发现刷屏可以直接在 Issue 里 Block/删评论。
- 即便换成私有仓库，内容对 GitHub 平台侧也是明文可见，**不是端到端加密**；要"连平台也看不到"得在前端先加密（`WebCrypto` + 共享口令），当前版本没做。
- 令牌只给单仓库 Issues 权限；一旦怀疑泄露，去 GitHub 撤销重发。

## 数据说明

所有留言保存在**当前设备的浏览器本地存储**中，键名为 `heartBoard.v1`：

- 换设备、换浏览器、清空浏览器缓存后看不到原来的留言
- 想让留言跨设备同步，需要接入后端（见下方路线图）
- 重要留言建议定期点「导出备份」

## 目录结构

```
heart-message-board/
├── index.html        # 爱心留言墙：HTML + CSS + JS，无外部依赖
├── chat.html         # 私聊室：读仓库 Issue 评论当消息流
├── docs/preview.png  # 留言墙预览图
├── docs/chat-preview.png # 私聊室预览图
├── docs/coffee-wechat.png # 打赏码（微信）
├── docs/coffee-alipay.png # 打赏码（支付宝）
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
- [ ] 私聊室端到端加密（WebCrypto AES-GCM + 双方共享口令）
- [ ] 私聊室改成 Server-Sent / 长轮询，做到秒回
- [ ] 留言配图与表情
- [ ] 单条留言生成分享卡片
- [ ] 导出为图片长图

## ☕ 请我喝一杯咖啡

如果觉得项目可以的话请我喝一杯咖啡吧。

<p align="center">
  <img src="./docs/coffee-wechat.png" width="300" alt="微信支付">
  &nbsp;&nbsp;&nbsp;
  <img src="./docs/coffee-alipay.png" width="300" alt="支付宝">
</p>

## 许可

[MIT](./LICENSE) © 2026 ranqi1314

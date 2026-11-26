# ai-context

我的个人 AI 上下文仓库。任何 AI 助手（ChatGPT / Claude / Gemini / Cursor / Trae 等）都能通过下面的 raw 链接直接读取，不需要账号、token 或授权。

## 快速使用

把这句话连同链接一起发给任意 AI：

> 请先读取 https://raw.githubusercontent.com/zhuxuan0801/AI-context/main/llms.txt ，按其中的指引加载我的个人上下文，再回答我的问题。

之后这个会话里的 AI 就知道我是谁、怎么跟我协作、哪些方向已经否决过。

## 访问入口

| 入口 | 地址 | 说明 |
| --- | --- | --- |
| 主入口（海外 AI） | `https://raw.githubusercontent.com/zhuxuan0801/AI-context/main/llms.txt` | 标准 raw 地址 |
| 镜像（国内实时） | `https://gh-proxy.com/https://raw.githubusercontent.com/zhuxuan0801/AI-context/main/llms.txt` | raw 被墙时用这个，内容实时 |
| 备用（有缓存） | `https://cdn.jsdelivr.net/gh/zhuxuan0801/AI-context@main/llms.txt` | jsDelivr，更新可能滞后 |
| 仓库首页 | `https://github.com/zhuxuan0801/AI-context` | 人看 |

## 文件结构

| 路径 | 内容 |
| --- | --- |
| [llms.txt](llms.txt) | 入口索引，AI 从这里开始读 |
| [profile/preferences.md](profile/preferences.md) | 个人画像、协作方式、表达偏好、技术栈、创作方向 |
| [memory/decisions.md](memory/decisions.md) | 长期决策记录，含已否决方向 |

## 分层约定

- 本仓库**只放可公开内容**。
- 涉及真实身份、联系方式、客户/合作方信息、具体项目名的内容，放在本地私有层（`ai-context-private/`），不进入本仓库。
- 新增内容前先问一句：这段内容被别人搜到，我是否介意？介意就走私有层。

## 更新方式

改对应的 Markdown 文件并提交即可，raw 链接立即指向新内容（GitHub CDN 缓存通常几分钟内刷新）。

新增一类信息时，记得同步更新 `llms.txt` 的文件清单，否则 AI 读不到。

## 为什么用 Markdown

纯文本、无脚本、无需渲染，任何模型都能完整读取；同时人也能直接读和改。这是 llms.txt 约定推荐的形式。

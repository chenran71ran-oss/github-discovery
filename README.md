<div align="center">

<img src="public/icon.svg" width="88" alt="GIT Bot">

# GIT Bot

**用中文逛 GitHub：每天收集正在升温的开源项目，一句话讲清它是干什么的。**

不只是 AI，还有好用的工具、自托管服务，以及记账、健身、影音这些生活类项目。

[![CI](https://img.shields.io/github/actions/workflow/status/chenran71ran-oss/github-discovery/discovery-ci.yml?branch=main&label=CI&logo=github)](https://github.com/chenran71ran-oss/github-discovery/actions/workflows/discovery-ci.yml)
[![每日采集](https://img.shields.io/github/actions/workflow/status/chenran71ran-oss/github-discovery/discovery-collect.yml?branch=main&label=%E6%AF%8F%E6%97%A5%E9%87%87%E9%9B%86&logo=githubactions&logoColor=white)](https://github.com/chenran71ran-oss/github-discovery/actions/workflows/discovery-collect.yml)
[![Cloudflare Pages](https://img.shields.io/badge/Cloudflare-Pages-F38020?logo=cloudflare&logoColor=white)](https://radar.chenran71ran.cc/)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/chenran71ran-oss/github-discovery?style=flat&logo=github&label=Star)](https://github.com/chenran71ran-oss/github-discovery/stargazers)

[在线站点](https://radar.chenran71ran.cc/) · [和 Trending 有什么不同](#-和-github-trending-有什么不同) · [功能](#-功能) · [自己部署](#-自己部署) · [常见问题](#-常见问题)

<a href="https://radar.chenran71ran.cc/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/desktop-dark.jpg">
    <img src="docs/screenshots/desktop-light.jpg" alt="GIT Bot 桌面端：左侧是今日榜单，右侧是项目的中文简介、标签与流量数据" width="100%">
  </picture>
</a>

</div>

> [!NOTE]
> 在线站点只对受邀好友开放，用 GitHub 账号登录。想自己用，可以按 [自己部署](#-自己部署) 花十分钟搭一个，Cloudflare 免费额度就够。

## 🤔 和 GitHub Trending 有什么不同

GitHub Trending 每天只有二十来个项目，大半是 AI，全是英文，看名字也猜不出它拿来干什么。想找一个好用的记账工具、一个自托管相册、一个健身 App，Trending 帮不上忙。

| | GitHub Trending | GIT Bot |
| :--- | :--- | :--- |
| 每天的项目数 | 约 25 个 | 约 560 个（去重后） |
| 来源 | 总榜 | 总榜 + 12 种语言榜 + 23 个分类各自的搜索流 |
| 语言 | 英文 | 每个项目一句中文介绍，并标明来源 |
| 分类 | 无 | 4 个领域、23 个细类，按「拿来做什么」分，附判断依据 |
| 增长 | 只有当期新增 | 每个项目的 Star 增长、14 天趋势图、上榜天数、最高名次 |
| 每天回来看 | 要自己记哪些看过 | 「首次上榜」标出新面孔，看过的自动变淡 |
| 收藏 | 只能 Star | 收藏跟着账号走，显示每个项目收藏以来涨了多少 Star |

## ✨ 功能

<table>
<tr>
<td width="62%" valign="top">

### 🔭 发现得更广

除了 Trending 总榜和 12 种语言榜，采集器还为每个分类单独跑一条 GitHub 搜索，专门捞出很少登上总榜的工具类、生活类项目。按「开发 · 工具 · 生活 · 学习」四个领域筛，再细到「理财与金融」「自托管」「影音娱乐」这样的小类。

### 🈶 读得懂的中文

每个项目都有一句中文介绍，说清它是什么、拿来做什么。中文按质量从高到低依次取用，并在页面上标明来源：

| 来源标记 | 怎么来的 |
| :--- | :--- |
| README 解读 | 模型读完 README 后写的解读（可选） |
| 上游速览 | 来自 GithubTrending 每日发布的中文速览 |
| 资料整理 | 维护者手写的介绍 |
| AI 翻译 | 模型根据英文简介、主题和语言写的一句话，默认用 Gemini 免费额度 |
| 机翻 | 兜底的机器翻译，再经术语修订（比如 agent 译为「智能体」而不是「代理」） |

### 📈 一眼看出谁在涨

所有项目都显示 Star 增长，涨红跌绿，越热越红。点开项目能看到今日名次、新增 Star、最近 14 天的 Star 曲线、上榜天数和最高名次。

### 🆕 每天只看新的

「首次上榜」标出今天第一次出现的项目，看过的变淡，一键只看没看过的。看过的记录同步在账号里，换设备也不会重来。

### ⭐ 收藏跟着账号走

收藏保存在账号里，手机、电脑都在。收藏页显示每个项目「收藏以来」涨了多少 Star，项目掉出榜单也不会丢。

</td>
<td width="38%" valign="top">

<img src="docs/screenshots/phone-list.jpg" alt="手机端：生活领域的今日榜单" width="100%">

<img src="docs/screenshots/phone-detail.jpg" alt="手机端：项目详情，含中文简介、标签、流量数据和 14 天趋势" width="100%">

</td>
</tr>
</table>

### ⌨️ 顺手的细节

- `/` 搜索，`J` / `K` 上下切换，`S` 收藏；支持多关键词和中文输入法。
- 筛选条件写进网址，复制链接就能分享同一个视图。
- 往下滑时悬浮栏自动收起，界面只留内容；深浅色一键切换，适配 iPhone，可以添加到主屏幕。
- 站长生成一个邀请链接发给好友，对方点开、用 GitHub 登录就能加入。

## 🧠 GIT Bot 分类

| 领域 | 细类 |
| :--- | :--- |
| 开发 | AI 与智能体 · 开发工具 · 前端与界面 · 后端与 API · 数据与基础设施 · 安全与隐私 · 移动与桌面 · 游戏与图形 |
| 工具 | 效率与办公 · 命令行与系统 · 音视频与图像 · 浏览器与插件 · 自托管 · 自动化与爬虫 |
| 生活 | 理财与金融 · 健康与运动 · 影音娱乐 · 游戏 · 智能家居与硬件 · 社交与通讯 · 出行与生活 |
| 学习 | 教程与资源 · 科研与论文 |

分类看的是「拿来做什么」，而不是「用什么写的」：AI 修图工具归到音视频与图像，再带上 AI 标签；Android 上的 VPN 归到安全与隐私。引擎综合主题、简介、README、语言、技术栈和模型建议打分，每个项目附带次要标签、置信度和判断依据。

效果用人工标注的真实仓库衡量。下面是 60 个没有参与调参的仓库上的结果：

| 方法 | 准确率 |
| :--- | :--- |
| 旧的关键词规则 | 28% |
| GIT Bot，主分类 | 53% |
| GIT Bot，主分类或次要标签 | 72% |

很多项目本来就跨类（比如「给编程智能体用的安全扫描」），所以界面同时展示次要标签。分类体系只有一份 [`shared/taxonomy.json`](shared/taxonomy.json)，前端和采集器共用，方法见 [ARCHITECTURE.md](docs/ARCHITECTURE.md#git-bot-分类引擎)。

## 🏗 工作原理

```mermaid
flowchart LR
  A["GitHub Trending<br/>总榜 + 12 种语言榜"] --> C
  B["GitHub 搜索<br/>每个分类一条搜索流"] --> C
  C["采集器（每天，GitHub Actions）<br/>去重 · 中文介绍 · 分类 · 增长与趋势"] --> D["public/data/*.json"]
  M["AI 翻译（可选）<br/>Gemini 或任意 OpenAI 格式接口"] -.-> C
  D --> E["Cloudflare Pages"]
  F["Pages Functions + D1<br/>GitHub 登录 · 成员 · 收藏 · 看过"] --- E
  E --> G["浏览器 / 手机"]
```

- **采集**：GitHub Actions 每天运行一次 Python 采集器，把榜单写成 JSON 提交到仓库，Cloudflare Pages 随之重新部署。任何一个来源或模型失败都只跳过它本身，不会发布空站，也不会丢掉中文。
- **网站**：前端是静态页面；Pages Functions 拦在所有请求前面做登录检查，成员、收藏和看过记录存在 D1。缺少配置时整站返回 503，不会不设防地放行。

**技术栈**：React 19 · TanStack Router / Query · UnoCSS · Vite · Cloudflare Pages Functions · D1 · Python

## 🚀 快速开始

需要 Node.js 24、pnpm 10.30.3；采集另需 Python 3.11+。

```bash
corepack pnpm install --frozen-lockfile
pnpm dev                      # 仓库里已有采集好的数据，打开即可；本地没有账号层，收藏存在浏览器
```

```bash
pip install -r collector/requirements.txt
python -m collector run       # 采集、中文介绍、分类，写入 public/data/
python -m collector evaluate  # 在人工标注集上衡量分类效果
```

想在本地跑真实的登录与收藏（Workers 运行时 + 本地 D1），见 [运维手册](docs/OPERATIONS.md#账号与成员)。

## 🌐 自己部署

按需要分三步，每一步都可以停下：

**1. 只要榜单。** Fork 本仓库，在 Cloudflare Pages 新建项目并关联它：

| 设置 | 值 |
| :--- | :--- |
| 构建命令 | `npx --yes pnpm@10.30.3 install --frozen-lockfile && npm run build:preview` |
| 输出目录 | `dist` |
| Node 版本 | 24 |

采集器由 [`.github/workflows/discovery-collect.yml`](.github/workflows/discovery-collect.yml) 每天自动运行并提交数据，Pages 自动重新部署。

**2. 加上登录、成员和收藏。**
1. 新建一个 D1 数据库，在 Pages 项目里绑定为 `DB`（表会自动创建）。
2. 新建一个 GitHub App，Callback URL 填 `https://<你的域名>/api/auth/callback`。
3. 在 Pages 的 Production 环境添加下面四个变量，然后重新部署：

   | 变量 | 说明 |
   | :--- | :--- |
   | `GITHUB_CLIENT_ID` / `GITHUB_CLIENT_SECRET` | GitHub App 的凭据 |
   | `SESSION_SECRET` | 随机字符串，至少 32 位 |
   | `ADMIN_GITHUB_LOGIN` | 你的 GitHub 用户名，登录后就是站长 |

4. 打开网站用 GitHub 登录，在头像菜单 →「成员管理」里生成邀请链接发给朋友。

**3. 加上 AI 翻译（可选，免费）。** 在 [Google AI Studio](https://aistudio.google.com/apikey) 创建一个 Gemini API 密钥，填到 Fork 仓库的 Settings → Secrets and variables → Actions，名字为 `AI_API_KEY`。下次采集就会为没有更好中文的项目写介绍，每天优先处理当天的榜单。想换成别的 OpenAI 格式接口或模型，设置 `AI_BASE_URL`、`AI_MODEL` 变量即可，详见 [运维手册](docs/OPERATIONS.md#配置)。

## 📁 项目结构

采集器、前端和账号模块按同样的四层组织，下层不依赖上层：

| 层 | 作用 | 采集器 `collector/` | 前端 | 账号 `edge/` |
| :--- | :--- | :--- | :--- | :--- |
| 类型与配置 | 数据结构、分类体系、常量 | `core/` | `shared/` | `types.ts` `config.ts` |
| 积木 | 可替换的模块与算法 | `blocks/` | `src/components/discovery/` | `session.ts` `github.ts` `store.ts` |
| 实验 / 策略 | 组合成流程与规则，并衡量效果 | `lab/` | `model.ts` | `access.ts` `admin.ts` `favorites.ts` |
| 外交 | 配置、日志、调度、读写 | `app/` | `api.ts` | `http.ts` `pages.ts`、`functions/` |

## 🗺 路线图

- [x] 更广的采集范围：语言榜与分类搜索流
- [x] GIT Bot 分类引擎与标注集评估
- [x] GitHub 登录、受邀成员、邀请链接
- [x] 收藏与看过记录同步到账号
- [x] 全量增长（涨红跌绿）、首次上榜、14 天趋势图
- [x] 机翻术语修订、AI 翻译（默认 Gemini，任意 OpenAI 格式接口）
- [ ] 为更多项目生成基于 README 的中文解读
- [ ] 「在 GitHub 上 Star」按钮
- [ ] 独立的 Rising 排名算法与推送订阅
- [ ] 历史数据瘦身

## ❓ 常见问题

<details>
<summary>为什么有的项目还是「机翻」？</summary>

AI 翻译每次采集最多处理约 120 个项目，当天的日榜优先，其余的分几天陆续覆盖；处理过的按简介缓存，简介不变就不会重复请求。没覆盖到或模型暂时不可用时，先用经过术语修订的机翻兜底。
</details>

<details>
<summary>分类或翻译不准怎么办？</summary>

质量主要靠自动改进：模型写的每一句都要通过校验，机翻会经过术语修订，分类引擎在人工标注集上持续衡量。发现成批出现的错法，欢迎提 PR 修改术语规则（`collector/blocks/polish.py`）或维护者的修正表（`collector/corrections.json`），之后所有项目一起受益。
</details>

<details>
<summary>打开网站显示「榜单暂时没有加载成功」？</summary>

多半是浏览器缓存里还是旧版页面。先打开 `/login` 登录，再按 Ctrl+Shift+R（Mac 为 Cmd+Shift+R）强制刷新。页面上的错误信息会附带 HTTP 状态和原因，例如 `missing DB（HTTP 503）` 表示部署环境缺少配置。
</details>

<details>
<summary>点「使用 GitHub 登录」后连接失败或 404？</summary>

连接失败说明当前网络打不开 github.com。404 通常是 `GITHUB_CLIENT_ID` 填错，或者 GitHub App 的 Callback URL 里没有当前网址的 `/api/auth/callback`。
</details>

<details>
<summary>站长能看到成员的收藏吗？</summary>

不能。收藏和看过记录按 GitHub 账号隔离，接口只返回当前登录者自己的数据；移除成员时一并删除。
</details>

## 📚 文档

| 文档 | 内容 |
| :--- | :--- |
| [ARCHITECTURE.md](docs/ARCHITECTURE.md) | 四层架构、数据流、中文来源、分类引擎与评估、账号模块 |
| [DISCOVERY-UI.md](docs/DISCOVERY-UI.md) | 界面布局、交互、动效与验证记录 |
| [OPERATIONS.md](docs/OPERATIONS.md) | 运行状态、环境变量、自动采集、部署、账号配置与回滚 |
| [CONTRIBUTING.md](CONTRIBUTING.md) | 分支约定、合并前检查、模块边界 |
| [UPSTREAM.md](UPSTREAM.md) | 上游来源与改动说明 |

## 🤝 参与贡献

欢迎提 PR。分支命名为 `feat/`、`fix/`、`chore/`，合并前请跑一遍 [CONTRIBUTING.md](CONTRIBUTING.md#合并前检查) 里的检查；改分类词表时，留出集准确率不能下降。

如果 GIT Bot 帮你找到了好项目，点个 ⭐ 就是最好的支持。

<a href="https://star-history.com/#chenran71ran-oss/github-discovery&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=chenran71ran-oss/github-discovery&type=Date&theme=dark">
    <img alt="Star History" src="https://api.star-history.com/svg?repos=chenran71ran-oss/github-discovery&type=Date" width="600">
  </picture>
</a>

## 致谢与许可

基于 [NewsNow](https://github.com/newsnext/newsnow)（MIT）二次开发，复用 [GithubTrending](https://github.com/Ibook000/GithubTrending)（Apache-2.0）的榜单解析器，「上游速览」来自 GithubTrending 每天发布的数据。两份许可都保留在仓库中（根目录 `LICENSE`、`collector/vendor/LICENSE`）。本项目不是 GitHub 平台上的正式 Fork，也不代表上游认可本项目，详见 [UPSTREAM.md](UPSTREAM.md)。

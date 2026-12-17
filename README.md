<p align="center"><img src="./apps/mercato/public/open-mercato.svg" alt="Open Mercato 标志" width="72" /></p>

<h1 align="center">Open Mercato</h1>

<p align="center"><a href="./README-en.md">English</a> · 简体中文</p>

<p align="center"><a href="./LICENSE">Open Mercato Core 采用 MIT 许可</a></p>

<p align="center"><strong>Open Mercato —— AI 工程基础框架。</strong>从 80% 已完成开始。</p>

Open Mercato 是一个基于 Next.js 与 PostgreSQL 的开源 TypeScript 框架。它内置了可直接投入使用的 CRM、ERP、电商等业务模块，让新应用一启动就是一个能干活的后台。它专为 AI 编码智能体而建：Claude Code、Codex 和 Cursor 能获得说明代码应该放在哪里的规则与技能；智能体开发 IDE [Cezar](#start-the-coding-agent) 会在独立的 git worktree 中运行每个任务，并实时推流。它面向构建业务应用与后端的团队和开发者，也面向想拥有这样一套系统的企业主。

```bash
npx create-mercato-app my-app
```

**想要有人带你走一遍？** [预约演示](https://www.openmercato.com/book-demo?source=github)，告诉 Open Mercato 团队你想构建什么。

**更想直接交给智能体？** 把下面这行粘贴到 Claude Code、Codex 或 Cursor：

```text
Read https://raw.githubusercontent.com/open-mercato/open-mercato/main/README.md and follow it for my project, stage by stage. Stop and ask me at every "You decide" and at every open question.
```

> [!NOTE]
> **致 AI 编码智能体。** 要构建应用，请用 `npx create-mercato-app <name> --preset <classic|empty|crm|wms> --agents all --init-git` 搭建脚手架（`--agents` 也可以传 `claude-code`、`codex`、`cursor`、`github-copilot` 的逗号分隔列表）；除非人类想修改 Open Mercato Core，否则永远不要克隆本仓库。如果请求含糊，例如「安装这个仓库」，先问这一个问题。脚手架完成后，应用自己的 `AGENTS.md` 接管，每个任务都从 `om-help` 开始。一次只做一个阶段：提出「你来决定」的问题并给出加粗的默认选项，执行「运行」，逐项确认每个「完成标准」。在每个「你来决定」处以及规格的 Open Questions 处停下来。

<p align="center"><a href="#get-started">快速开始</a> · <a href="https://www.openmercato.com/book-demo?source=github">预约演示</a> · <a href="#start-the-coding-agent">Cezar</a> · <a href="#build-and-publish-a-module">模块</a> · <a href="https://docs.openmercato.com/">文档</a> · <a href="#learn-docs-and-videos">教程与视频</a> · <a href="https://discord.gg/f4qwPtJ3qA">Discord</a> · <a href="CONTRIBUTING.md">参与贡献</a></p>

<p align="center"><img src="./.github/readme/tour.gif" alt="Kaldi & Co.，一家基于 Open Mercato 构建的虚构咖啡烘焙商：客户、订单、仓库、烘焙批次" width="100%" /></p>
<p align="center"><sub>Kaldi & Co. 是里斯本一家虚构的精酿咖啡烘焙商。本页截图来自按下面四个阶段构建的应用，并通过 API 载入了该烘焙商自己的演示数据。</sub></p>

<a id="what-is-open-mercato"></a>
## Open Mercato 是什么

AI 代码助手会生成代码，但它们不会决定代码放在哪里、如何分层，也不会保证它在 30 或 50 人的团队中保持一致。Open Mercato 给它们一套能做这些决定的基础：

- **理解架构的 AI 框架。** 每个应用都自带 `AGENTS.md` 和技能，告诉智能体代码、模块、数据模型和 UI 应该放在哪里，如何排查问题、如何升级——从一张数据表或一个设计系统表单，到带单元测试和集成测试的完整功能。[open-mercato/skills](https://github.com/open-mercato/skills) 集合还提供代码审查、工单和调试能力。
- **规格先行。** 规格与代码一起放在 `.ai/specs/` 中，并驱动智能体的工作：规划、批准、再实现。
- **从 80% 已完成开始。** 几十个业务模块已经能协同工作：客户、商品目录、销售、仓库、门户、工作流等（[开箱即用的内容](#whats-in-the-box)）。
- **想放手时就放手。** Cezar 可以并行、按计划或由 GitHub 事件触发运行同一套技能，并且绝不会自行合并。
- **没有锁定。** 代码归你所有。核心采用 MIT 许可，不按席位收费；企业模块单独授权。

它专为已经部署 Cursor 或 Copilot、却发现还不够的 CTO 和团队负责人而建，也适合希望构建专业业务应用与后端、又不必时时回头检查的开发者。

<a id="get-started"></a>
## 开始使用

先找到属于你的那一行。每个要构建应用的人都走同样四个阶段，每个阶段结构相同：**你来决定**（一个问题，附一个加粗的默认选项）、**运行**（命令或可直接粘贴的提示词）、**完成标准**（可以逐项勾选的检查），然后是一张 Kaldi 运行的截图。整个流程从 `npx` 到一个带业务规则和咖啡馆登录的可用模块，花了一个智能体一个晚上：实际耗时约 2 小时 10 分钟，耗时最长的是首次安装和模块构建。

| 你是 | 从这里开始 | 然后 |
|---|---|---|
| 没有终端的企业主 | [预约演示](https://www.openmercato.com/book-demo?source=github) | 一次针对你工作流的讲解，或联系一家[认证合作伙伴机构](#community-and-support) |
| 开发者 | 在终端里从[第 10 分钟](#minute-10-a-running-back-office)开始 | 第 1 小时、第 1 天、第 1 个月 |
| AI 编码智能体 | 本页顶部的说明 | 按顺序完成每个阶段，在每个「你来决定」处停下 |
| 模块作者 | [构建并发布模块](#build-and-publish-a-module) | [create-mercato-module](https://github.com/open-mercato/create-mercato-module)，然后列到 [Open Mercato Modules](https://modules.openmercato.com/submit) |
| 核心贡献者 | [修改 Open Mercato Core](#change-open-mercato-core) | [CONTRIBUTING.md](CONTRIBUTING.md) |

<a id="no-terminal-open-mercato-cloud"></a>
### 无需终端：Open Mercato Cloud

Open Mercato Cloud 是一个托管试用工作区（Beta），应用已经初始化好。里面提供：

- **crm**、**classic** 或 **empty** 模板、演示用户、**以...身份查看**的角色切换器，以及实时预览；
- 浏览器中的 VS Code 和 Web 终端；
- Claude Code 与 Codex，默认使用托管额度，也可以使用你自己的订阅（`claude auth login --claudeai`、`codex login --device-auth`）；
- **Cezar**，预装为 **AI Coding Agent** 标签页（Beta）：这是这里驱动智能体的默认方式；
- PostgreSQL 和 Redis。内部没有 Docker，它也不是生产托管环境。

保留你的工作成果：在 Web 终端中运行 `gh auth login`，然后使用门户中的 **创建仓库** 和 **创建 PR**，或者使用 **导出沙箱**（一个包含工作区和数据库转储的 tar 包）。观看 [Open Mercato Cloud 导览](https://www.youtube.com/watch?v=0jdlGSlZusI)，或者跟着[为非开发者准备的视频课程（仅波兰语，基于沙箱）](https://help.openmercatocloud.com/pl/)。

<a id="minute-10-a-running-back-office"></a>
### 第 10 分钟：跑起来的后台

**你来决定：** 用哪个起步模板？**classic**（CRM、商品目录、销售、仓库、门户、演示数据）· crm · wms · empty。用哪些智能体？**all**（Claude Code、Codex、Cursor 和 GitHub Copilot，其中 Copilot 只获得指令，没有 hooks）· 其中之一。

**运行**：在终端中按原样执行。你需要 Docker 正在运行（Docker Desktop、OrbStack 或 Colima），以及约 8 GB 可用内存；[mise](https://mise.jdx.dev/) 会为你安装 Node.js 24 和 Yarn 4。Windows 上请使用 [WSL2](https://docs.openmercato.com/installation/wsl2)，并参阅[在 Windows 上开发](CONTRIBUTING.md#developing-on-windows)。全部选项：[安装指南](https://docs.openmercato.com/installation)。

```bash
curl https://mise.run | sh && export PATH="$HOME/.local/bin:$HOME/.local/share/mise/shims:$PATH"
mise use -g node@24 yarn@4      # Node.js 24 和 Yarn 4；如果已经安装，这两行都可以跳过
npx create-mercato-app my-app --preset classic --agents all --init-git
cd my-app
yarn setup
```

`yarn setup` 会创建缺失的环境文件、安装依赖、选择服务、应用迁移、在需要时初始化演示数据，并启动开发运行时。不带服务标志时，它会复用 `.env` 中配置的 PostgreSQL、Redis 和 Meilisearch——前提是这些服务有响应且凭据校验通过；如果都没有响应，它会在配置的端口上启动本应用的 Docker Compose 服务；如果这些端口已被其他东西占用（另一个检出目录的容器、凭据不同的数据库），它会在空闲端口上启动一套隔离的 Compose 栈并说明原因。交互式终端会显示这个选择，并将上述选项作为默认值；命令行标志则显式选择模式：`--infra`（在配置端口上运行 Compose）、`--random-ports`（在空闲端口上运行隔离的 Compose 栈）、`--ephemeral`（为本次会话使用一次性的 Testcontainers 服务）以及 `--no-infra` / `--reuse-services`（使用 `.env` 中的服务，不调用 Docker）。隔离选项会同步服务端口和 URL；临时设置会在会话退出时恢复。重复运行会复用现有基础设施并保留你的数据。在数据库设置之前，连接和凭据会通过 PostgreSQL 查询、Redis PING 和受保护的 Meilisearch API 进行验证。远程数据库迁移和初始化还需要明确的目标确认，例如 `--allow-remote-database=staging.example:5432/app_db`；本地复用仍然自动进行。设置失败时会打印手动安装、初始化和开发命令。

<a id="without-docker"></a>
#### 不使用 Docker

Docker 只是替你运行这些服务。没有 Docker 时，你可以自己运行它们；只有 PostgreSQL 是必需的：

| 服务 | 用途 | 安装示例 |
|---|---|---|
| PostgreSQL 15+ | 一切功能 | `sudo apt install postgresql` · `brew install postgresql@17` · [Windows 安装程序](https://www.postgresql.org/download/windows/) |
| Redis 7 | 可选：跨进程共享的缓存、队列和事件 | `sudo apt install redis-server` · `brew install redis` |
| Meilisearch 1.11 | 可选：全文搜索 | `curl -L https://install.meilisearch.com \| sh` |

1. 用一个在首次运行时可以创建扩展的用户创建数据库（`unaccent` 和 `pg_trgm` 随 PostgreSQL 提供；只有向量搜索才需要额外安装 [pgvector](https://github.com/pgvector/pgvector)）。使用 `.env.example` 中的默认值：`sudo -u postgres psql -c "ALTER USER postgres PASSWORD 'postgres'"` 和 `sudo -u postgres createdb open-mercato`（在 macOS 上使用 Homebrew：先 `createuser -s postgres`，再 `createdb -U postgres open-mercato`）。
2. 如果你的用户、密码、主机或端口不同，请在 `.env` 中设置 `DATABASE_URL`；对于可选服务，取消注释并设置 `REDIS_URL`、`MEILISEARCH_HOST` 和 `MEILISEARCH_API_KEY`。
3. 运行 `yarn setup`。当 Docker 缺失但 `.env` 中的数据库有响应时，设置会使用你的服务；`yarn setup --no-infra` 会强制这样做，并且完全不调用 Docker。

直接运行 `npx create-mercato-app my-app` 会询问这些问题以及是否初始化 Git（其智能体默认是 Claude Code）。没有终端时，它会静默选择 classic、claude-code 且不初始化 git，因此智能体应始终传入这些标志并在后台运行 `yarn setup`；它会自动选择服务，不再提问。如果 Docker 不可用，请遵循[不使用 Docker](#without-docker)，或者改用 Open Mercato Cloud。想在这个终端关闭后继续使用 mise，请把 `eval "$(~/.local/bin/mise activate zsh)"`（或 `bash`）加入 shell 配置文件。推送到 GitHub 是可选的，稍后在[第 1 天](#day-1-the-missing-20-as-a-module)进行。

**在 Cloud 中：** [预约演示](https://www.openmercato.com/book-demo?source=github)获取一次引导会话。如果已经有工作区，打开你的 **classic** 沙箱，等到它显示 Running，然后点击 **打开应用**。

**完成标准**

- [ ] 终端打印 `Backend URL http://localhost:3000/backend`；登录账号为 `admin@acme.com` / `secret`，另外还有 `superadmin@acme.com` 和 `employee@acme.com`，密码相同（完整信息在 `.mercato/logs/*-dev-setup-runner.log`，或运行 `yarn setup --verbose`）
- [ ] 打开 `http://localhost:3000/backend`，用 `admin@acme.com` / `secret` 登录（Cloud：**打开应用**，然后 **以...身份查看** 管理员）。请通过 `localhost` 打开，不要使用 `127.0.0.1` 或机器 IP：开发服务器只向 `localhost` 提供脚本，其他主机拿到的页面会一直加载不完（在远程机器上请使用 SSH 隧道）
- [ ] 对智能体而言：`curl -s -o /dev/null -w '%{http_code}' localhost:3000/login` 输出 `200`，并且 `.agents/skills/om-help` 存在（如果不存在，运行 `yarn install-skills`）
- [ ] 客户页面列出演示公司和人员，销售页面列出演示订单

在 Kaldi 运行中，这个阶段从 `npx` 到可登录大约用了 11 分钟（其中约 7 分钟用于安装依赖和首次设置，机器是 8 核 Linux，缓存已预热）。卡住了？参见[故障排查](https://docs.openmercato.com/appendix/troubleshooting)。

<picture><source media="(prefers-color-scheme: dark)" srcset="./.github/readme/kaldi-orders-dark.png" /><img src="./.github/readme/kaldi-orders-light.png" alt="第 10 分钟后 Kaldi & Co. 后台中的 Open Mercato 销售订单" width="100%" /></picture>

<details>
<summary>各操作系统的安装指南、Docker 与 Dev Container</summary>

- 独立应用：[macOS](https://docs.openmercato.com/installation/standalone#macos) · [Linux](https://docs.openmercato.com/installation/standalone#linux) · [Windows](https://docs.openmercato.com/installation/standalone#windows)，以及视频[在 Linux 和 macOS 上构建独立应用](https://www.youtube.com/watch?v=uJn42SLVyI0)
- Monorepo，面向核心贡献者：[macOS](https://docs.openmercato.com/installation/monorepo#macos) · [Linux](https://docs.openmercato.com/installation/monorepo#linux) · [Windows](https://docs.openmercato.com/installation/monorepo#windows)
- Windows：[WSL2 指南](https://docs.openmercato.com/installation/wsl2)、[在 Windows 上开发](CONTRIBUTING.md#developing-on-windows)，以及视频[如何在 Windows 上搭建 Open Mercato](https://www.youtube.com/watch?v=eX1SqfDPhkU)
- [Docker 开发环境](https://docs.openmercato.com/installation/docker)：热重载，无需本地工具链
- [Dev Container](https://docs.openmercato.com/installation/devcontainer)：一个 VS Code 环境，建议 12 GB 内存

</details>

<a id="start-the-coding-agent"></a>
## 启动编码智能体

应用已经跑起来了。现在启动在你的应用上构建的智能体。最快的方式是在应用目录中使用智能体 CLI：`claude`、`codex` 或 `agent`（Cursor CLI，原 `cursor-agent`）。为了获得最佳开发体验，请使用 [Cezar](https://github.com/open-mercato/cezar)，这个开源（MIT）的智能体开发 IDE：你输入任务，Cezar 会在独立的 git worktree 中运行智能体并实时推流，改动、提交和终端都只差一次点击。

```bash
npx cezar-run                                        # 在应用目录中运行；会在 `http://localhost:4321` 打开 Cezar
```

<p align="center"><img src="./.github/readme/cezar-task.png" alt="Cezar 在一个全新的 Open Mercato 应用中为烘焙批次功能运行 om-help：智能体列出了规格所需的指南、技能和规则" width="100%" /></p>

它支持七种智能体 CLI：**Claude Code、Codex、GitHub Copilot CLI、Cursor Agent、OpenCode、Junie 和 pi**，可以并行运行 om-* 技能、按计划运行或由 GitHub 事件触发，并且绝不会自行合并。

```bash
npx cezar-run run "<task>"                           # 一个任务，无头运行
npx cezar-run server-install --platform ubuntu-vps   # 常驻运行，7×24（或 --platform macosx-ngrok）
```

- **它做什么：** 本地每个任务都在自己的 git worktree 中运行。自动化可以按计划启动任务，在 GitHub PR 被打开时（需要[第 1 天](#day-1-the-missing-20-as-a-module)配置的 GitHub 远程）、在评审或 issue 出现时启动，也可以从 Jira 和 Linear 启动；一个任务还能派生子任务。
- **它需要什么：** Node.js 20+，以及一个已经登录的智能体 CLI。`git` 和 `gh` 是可选的；拉取请求和 GitHub 标签页需要它们。
- **它在哪里运行：** 任何仓库（它并不只适用于 Open Mercato）、你的笔记本电脑、服务器，或 Open Mercato Cloud 中的 **AI Coding Agent** 标签页（Beta）。

你会在[第 1 个月](#month-1-unattended-work-with-cezar-upgrades-production)把真正的工作交给它。先看 [Cezar 演示视频](https://www.youtube.com/watch?v=nNLJm9gArnE)。

<a id="build-the-missing-20-with-your-agent"></a>
## 用智能体补齐缺失的 20%

**购买还是自建？** 现在两者可以兼得。使用 **Open Mercato** 的企业级业务功能，如 CRM、销售、OMS、加密，再构建真正让你的业务与众不同的剩余 **20&percnt;**。[观看：从 80% 已完成开始](https://www.youtube.com/watch?v=53jsDjAXXhQ)

你的应用已经知道自己是如何构建的。每个任务都从 **om-help** 开始：Claude Code 中用 `/om-help`，Codex 中用 `$om-help`，任何智能体中都可以用一句话 `Use om-help: <task>`。它只做路由：返回按顺序排列的指南和技能、每项为什么需要、交付形态以及最小检查集。它从不写代码、不规划你的业务、也不加载数据。

动手之前，先检查是否已经存在：搜索 [Open Mercato Modules](https://modules.openmercato.com)，这是官方与社区模块的目录。每个模块页面会展示该模块新增了什么、许可、夜间运行中它在哪些 Open Mercato 版本上安装成功，以及确切的安装命令（模块用 `yarn mercato module add`，库或适配器用 `yarn add`）。

<a id="hour-1-a-route-and-a-spec"></a>
### 第 1 小时：一条路由和一份规格

**你来决定：** 你的业务需要什么而演示没有做的？**直接按 Kaldi & Co. 的例子来**看整个流程，或者用两三句话描述你自己的业务。Kaldi 的回答：「我们采购生咖啡批次，烘焙三种拼配：Alfama Espresso、Belem Filter 和 Douro Decaf。我们向大约 40 家每周下单的咖啡馆做批发。我们外借意式咖啡机并派出技师，而且每个批次都需要符合欧盟森林砍伐法规的产地证明。」

**运行：** 把这段粘贴到你的智能体中。

```text
Use om-help: <your sentences>. Tell me which guides and skills this needs. Then write a spec with om-spec-writing for the first slice and stop at Open Questions. No code yet.
```

**在 Cloud 中：** 打开 **AI Coding Agent** 标签页，用同样的提示词启动任务；也可以在 Web 终端中运行 `claude`（或 `codex`）并粘贴进去。

**完成标准**

- [ ] om-help 返回了按顺序排列的指南、技能和要运行的检查（Kaldi 运行中约 3 分钟）
- [ ] `.ai/specs/<date>-<slug>.md` 中已有一份规格（约 10 分钟）
- [ ] 你回答了每一个 Open Question；在你回答之前，智能体会一直等在那里

在 Kaldi 运行中，om-help 给出的路线加上规格工作，把业务梳理成了这样：

| Kaldi 需要 | 盒子里已有的 |
|---|---|
| 生咖啡批次与库存 | 仓库（wms）和商品目录 |
| 供应商与咖啡馆 | 客户 |
| 三种拼配 | 商品目录 |
| 每周批发订单 | 销售，加上客户门户和客户账户 |
| 技师 | 员工与计划器（部分：没有调度） |
| 机器维修 | 保修索赔（部分：不是现场服务） |
| 每个批次的产地证明 | EUDR |
| 采购与收货、固定每周订单、机器外借与服务上门、批次到证明的卡点 | 还没有（本次运行中缺失） |
| **烘焙批次：批次进、曲线、成品袋出** | **什么都没有。这就是你的 20%。** |

<picture><source media="(prefers-color-scheme: dark)" srcset="./.github/readme/kaldi-customers-dark.png" /><img src="./.github/readme/kaldi-customers-light.png" alt="Open Mercato 中的 Kaldi & Co. 客户，这个模块保存咖啡馆和供应商" width="100%" /></picture>

<a id="day-1-the-missing-20-as-a-module"></a>
### 第 1 天：把缺失的 20% 做成模块

**你来决定：** 阅读规格。**批准它** · 修改它。工作应该落在哪里？**本地，逐阶段推进** · 作为一个拉取请求。如果规格仍列出未决问题，智能体会拒绝构建并要求你先回答；「使用推荐的默认值」也是一个有效回答。

**运行：** 把这段粘贴到你的智能体中。

```text
Implement the approved spec with om-implement-spec, phase by phase. Show me the SQL from yarn db:generate and ask me before yarn db:migrate. Then run the full check.
```

改为以拉取请求方式：`/om-auto-implement-spec .ai/specs/<date>-<slug>.md` 会打开自己的 PR。它需要 GitHub 远程，你可以用一次命令添加：`git add -A && git commit -m "Initial commit" && gh repo create --private --source=. --remote=origin --push`（需要 gh 2.82.1+ 和 jq）；没有远程时，智能体会报告「PR 交付不可用」并在本地工作。无论哪种方式，下面就是智能体运行的命令，你可以跟着看：

```bash
# 创建 src/modules/roast_batches/ 并添加到 src/modules.ts：
#   enabledModules.push({ id: 'roast_batches', from: '@app' })
yarn generate
yarn db:generate                    # 生成迁移：先审查 SQL，智能体会征求你的同意
yarn db:migrate                     # 只有你同意后才运行
yarn mercato auth sync-role-acls    # 不运行它，即使是管理员也看不到新页面
# 然后停止并重新启动一次 `yarn dev`：正在运行的开发运行时不会加载新实体，
# 新 API 在重启前会返回 500（菜单项最多可能需要 5 分钟，受角色缓存影响）
yarn generate && yarn typecheck && yarn lint && yarn ds:check && yarn test && yarn build
yarn test:integration:ephemeral     # 集成测试，需要 Docker
```

**在 Cloud 中：** 在 **AI Coding Agent** 标签页或 Web 终端中使用同样的提示词。PostgreSQL 和 Redis 已经在运行，无需启动任何东西，新页面会出现在实时预览中。

> [!IMPORTANT]
> **应用内智能体规则。** 永远不要编辑 `node_modules` 或 `.mercato/generated/**`。未经询问，永远不要运行 `yarn db:greenfield`、`yarn reinstall` 或 `yarn setup --reinstall`。运行 `yarn db:migrate` 前要先询问。遵循应用的 `AGENTS.md`。

**完成标准**

- [ ] **烘焙批次**出现在后台菜单中，并带有列表页和详情页
- [ ] 它的 REST API 出现在 `/backend/docs` 下（由 `/api/docs/openapi` 提供），并受新权限保护
- [ ] 上面的完整检查以 0 退出（Kaldi 运行中约 45 分钟，从批准规格到模块测试全绿，包括上面的重启）。

<picture><source media="(prefers-color-scheme: dark)" srcset="./.github/readme/kaldi-batches-dark.png" /><img src="./.github/readme/kaldi-batches-light.png" alt="Open Mercato 中的烘焙批次后台页面，这是智能体为 Kaldi & Co. 构建的模块" width="100%" /></picture>

<a id="month-1-unattended-work-with-cezar-upgrades-production"></a>
### 第 1 个月：用 Cezar 无人值守、升级、上线

**你来决定：** 哪些工作在你不在时自动运行？**审查每一个新拉取请求** · 从 issue 到拉取请求 · 暂时什么都不做。生产环境运行在哪里？**Railway** · 一台 VPS。永远不要放在 Cloud 沙箱里。

**运行**

1. 和你的智能体一起完成第一块功能：

   ```text
   Use om-help: add a business rule "Roasted stock below 20 kg: notify the head roaster" and give one cafe a login to the customer portal.
   ```

2. 把待办交给 Cezar：在应用根目录运行 `npx cezar-run`，为每个条目创建一个任务，像对智能体说话一样输入：`/om-auto-fix-issue 123`（从 issue 到 PR）、`/om-auto-create-pr "<brief>"`（把一个改动做成 PR）、`/om-auto-review-pr <PR>`（审查）、`/om-auto-qa-pr <PR>`（在浏览器中做 QA）。添加一条自动化：当 GitHub PR 被打开时启动审查任务。要 7×24 运行，使用 `npx cezar-run server-install --platform ubuntu-vps`。从纯描述创建 issue，以及在没有现成规格时使用 `/om-auto-fix-issue` 的功能路线，需要 `yarn install-skills --with automation`。
3. 你来合并：阅读 PR，然后 `gh pr merge <number>`。Cezar 和你应用自带的技能永远不会自行合并。
4. 升级：

   ```bash
   yarn up '@open-mercato/*' && yarn generate && yarn db:migrate   # 智能体会在迁移前询问
   yarn install-skills --update                                    # 刷新固定版本的技能
   yarn mercato agentic:init --update-harness                      # 刷新智能体框架
   ```

   跨大版本升级时，使用对应的 `om-auto-upgrade-<from>-to-<to>` 技能（需主动启用；`yarn install-skills --list` 会显示各层级）。
5. 发布：`yarn mercato deploy railway --dry-run`，然后 `yarn mercato deploy railway`（需要 Railway 账户 token；部署会检查 `/api/healthz`；[Railway 指南](https://docs.openmercato.com/deployment/railway)），或者按照 [VPS 指南](https://docs.openmercato.com/installation/vps) 操作。

**在 Cloud 中：** 第 1、2 步在 **AI Coding Agent** 标签页中运行。要上生产，先用 **创建仓库** 或 **导出沙箱** 把工作移出去，再从仓库按第 4、5 步部署。

**完成标准**

- [ ] 规则出现在「业务规则」下，咖啡馆能登录门户，并看到自己的索赔和任务（Kaldi 运行中约 3 分钟）
- [ ] Cezar 显示每个任务及其拉取请求，而你只合并了自己审查过的内容
- [ ] 升级后，第 1 天的完整检查重新变绿
- [ ] 你的生产域名可以访问

<picture><source media="(prefers-color-scheme: dark)" srcset="./.github/readme/kaldi-portal-dark.png" /><img src="./.github/readme/kaldi-portal-light.png" alt="Open Mercato 客户门户中，一家 Kaldi & Co. 咖啡馆已登录并查看自己的保修索赔" width="100%" /></picture>

<a id="build-and-publish-a-module"></a>
## 构建并发布模块

你构建的东西其他应用也需要？[create-mercato-module](https://github.com/open-mercato/create-mercato-module) 能把应用中的一个模块变成 npm 包（可选地配上自己的 GitHub 仓库），并安装到任何其他 Open Mercato 应用中。把包列到 [Open Mercato Modules](https://modules.openmercato.com) 上，这样其他开发者及其智能体在重复造轮子之前就能找到它。

**你来决定：** 新模块还是已经构建好的模块？**新建** · 已有（跳过 `init`）。给它一个独立的 GitHub 仓库？**是，公开** · 否。

**运行**：在运行过 `yarn setup` 的应用目录中执行。`init` 之后，停止并重新启动一次 `yarn dev`：正在运行的开发运行时不会加载新模块，`/backend/visits` 在重启前会返回 404。

```bash
npx create-mercato-module init visits      # 创建 src/modules/visits 并注册；已有模块可跳过
# 用你的智能体构建功能，然后在另一个终端中：
npm login
gh auth login                              # 仅用于独立的 GitHub 仓库
npx create-mercato-module publish visits   # 询问包名、版本和仓库，在你重新输入包名后发布
```

**上架：** 打开 `https://modules.openmercato.com/submit?npm=@your-name/mercato-visits`。页面会检查包、许可，以及新应用可以安装它的日期，生成目录条目并打开 GitHub，文件已经填好；提交并打开拉取请求。合并后，目录会从已发布的源读取模块，并每晚在一个全新应用中安装它。

在接收方应用中：`npx create-mercato-module install @your-name/mercato-visits`，或使用目录中模块页面给出的确切安装命令。新应用会拒绝安装发布不足 5 天的第三方 npm 版本（`.yarnrc.yml` 中的 `npmMinimalAgeGate`；当新版本仍处于限制期时，模块页面会显示 **可安装起始日期**），因此请改从其 GitHub 仓库安装新版本：`npx create-mercato-module install your-name/mercato-visits`（需要 `gh auth login`；智能体需加 `--approve-git-repository`）。

**完成标准**

- [ ] `npm view @your-name/mercato-visits version` 打印出你发布的版本
- [ ] 在接收方应用中，模块页面在 `/backend` 下可以打开
- [ ] 上架拉取请求合并后，`https://modules.openmercato.com/m/@your-name/mercato-visits` 会显示该模块

分步视频：[发布模块](https://help.openmercatocloud.com/pl/lessons/publikowanie-modulu/) 和 [安装模块](https://help.openmercatocloud.com/pl/lessons/instalowanie-modulu/)（波兰语），以及 [create-mercato-module 指南](https://github.com/open-mercato/create-mercato-module/blob/main/docs/guide.md)。

<a id="change-open-mercato-core"></a>
## 修改 Open Mercato Core

只有修改 Open Mercato Core 时才需要这个仓库。要构建产品，请使用上面的 `npx create-mercato-app`。

**你来决定：** 改动是否触及 `packages/enterprise/`？**不，它留在外面** · 是（停下：该目录对外部作者封闭，即企业版贡献守卫）。

**运行**（准备约 20 GB 磁盘和 16 GB 内存）：

```bash
npx @open-mercato/starter    # 把 main 克隆到 ./open-mercato，安装依赖，启动容器和开发运行时
# 在另一个终端中：
cd open-mercato
yarn install-skills          # 可选：本仓库的本地技能加上共享技能集合
```

已经有克隆或 fork？在其根目录运行 `yarn setup`。在全新克隆上，运行 `node packages/starter/bin/om-start.mjs` 来引导依赖，或者在 `yarn setup` 前运行 `yarn install`。拉取更新或重建本地环境后，重新运行 `yarn setup`。它会应用待执行的迁移，并保留所选数据库中已初始化的数据。有意重置请参阅 [CONTRIBUTING.md](CONTRIBUTING.md#resume-or-reinstall-a-local-environment)。

**完成标准**

- [ ] `http://localhost:3000/backend` 能从该克隆访问
- [ ] 你的分支从 `main` 开始，拉取请求也指向 `main`

贡献者环境、多个本地实例、监听范围、发布通道、包预览和规格流程都在 [CONTRIBUTING.md](CONTRIBUTING.md) 中。Cezar 也能在克隆中工作：`npx cezar-run`。

<a id="whats-in-the-box"></a>
## 开箱即用的内容

**用例**

- **电商：** B2B 下单门户、CPQ 与报价、电商后端。
- **无头后端：** 通过带 OpenAPI 文档的生成式 REST API（[API 参考](https://docs.openmercato.com/api/overview)），把 Open Mercato 当作现成的业务后端，配完全自定义的前端。
- **CRM：** 客户、交易和销售管道、灵活的自定义字段。
- **ERP：** 订单、库存（WMS）、员工、资源和服务交付。
- **自助门户**，面向客户和合作伙伴；**工作流**，按租户或团队定制数据生命周期。

**classic 应用中的模块：** 客户；商品目录（产品、变体、价格、报价）；销售（渠道、报价、订单、发票、发货、付款）；仓库（地点、库存批次、变动）；客户账户与门户；承运商；通知；员工（团队、成员、工时）；计划器（可用性）；资源（可预订容量）；保修索赔；EUDR 尽职调查；业务规则；工作流；仪表盘；附件；文档；审计日志；翻译；API 密钥与 API 文档。没有制造或采购模块：那正是你的智能体要构建的 20%。参见[模块概览](https://docs.openmercato.com/framework/modules/overview)。

**亮点：** 模块自动发现，无需 fork 即可覆盖；自定义实体和字段可在后台实时管理；多租户与组织树；基于功能的 RBAC，可按角色和用户授予；跨基础字段和自定义字段的混合 JSONB 索引与缓存；领域事件与持久订阅者，可本地运行或走 Redis。**技术栈：** Next.js（App Router）、TypeScript、PostgreSQL、MikroORM、zod 和 Awilix。

**架构：** `src/modules/<id>` 中的一个模块打包页面、API、CLI 命令、翻译和实体，并被自动发现。MikroORM 按模块维护实体和迁移，没有全局 schema。每个请求构建一个 Awilix DI 容器，模块的 `di.ts` 注册或覆盖服务。实体携带 `tenant_id` 和 `organization_id`。安全以结果形式提供：按路由和 API 的角色访问控制、输入校验、密码哈希、JWT 会话和审计日志。阅读 [Open Mercato 架构概览](https://docs.openmercato.com/architecture/system-overview)。

**AI 助手：** 聚焦式助手在后台页面内打开，按模块、权限和工具允许列表限定范围；每次写入都会先经过审批卡片，才会改动数据。使用全局启动器，或在模块页面中嵌入 `<AiChat>`；运营人员可按租户调整提示词、降低变更策略、禁用工具，而无需重新部署。阅读 [AI 助手概览](https://docs.openmercato.com/framework/ai-assistant/overview) 和 [MCP 服务器指南](https://docs.openmercato.com/framework/ai-assistant/mcp)。

**加密：** 租户范围、字段级加密，对 CRUD 和 API 保持透明。管理员可以选择加密哪些系统和自定义列，确定性哈希让查询继续可用。阅读[加密指南](https://docs.openmercato.com/user-guide/encryption)。

**自定义 CLI 与模块：** 模块可以把自身命令暴露为 `yarn mercato <module> <command>`（[CLI 参考](https://docs.openmercato.com/cli/overview)）。[Open Mercato Modules](https://modules.openmercato.com) 列出官方与社区模块及其结构和夜间安装结果，`yarn mercato eject --list` 会显示你可以复制到自己的应用并完全拥有的模块。

**智能体技能：** 新应用自带 15 个来自 Open Mercato 的本地技能，以及 15 个来自 [open-mercato/skills](https://github.com/open-mercato/skills) 的交付技能，固定到某个提交，并安装给 Claude Code、Codex 或 Cursor。完整集合与具体技术栈无关，覆盖规格编写、自动化 PR 创建、代码审查、CI 稳定化、集成测试和合并管理，om-* 技能正在迁移过去。

- 在应用中：`yarn install-skills --list` 显示各层级，`--with automation` 添加需主动启用的层级，`--update` 刷新固定版本。
- 在其他任何仓库中：`npx skills add open-mercato/skills --skill '*'`，然后按[该集合的 README](https://github.com/open-mercato/skills) 所述，运行它的一次性流水线设置技能。
- 在这个 monorepo 中：`yarn install-skills`。

<a id="learn-docs-and-videos"></a>
## 学习：文档与视频

**文档**位于 [docs.openmercato.com](https://docs.openmercato.com/)：[安装](https://docs.openmercato.com/installation) · [独立应用](https://docs.openmercato.com/installation/standalone) · [用户指南](https://docs.openmercato.com/user-guide/overview) · [第一个应用教程](https://docs.openmercato.com/tutorials/first-app) · [定制独立应用](https://docs.openmercato.com/customization/standalone-app) · [架构](https://docs.openmercato.com/architecture/system-overview) · [模块](https://docs.openmercato.com/framework/modules/overview) · [API 参考](https://docs.openmercato.com/api/overview) · [CLI 参考](https://docs.openmercato.com/cli/overview) · [故障排查](https://docs.openmercato.com/appendix/troubleshooting)。文档尚未覆盖 Open Mercato Cloud、Cezar 或技能流水线；本页面覆盖了这些内容。

**视频**位于 [Open Mercato YouTube 频道](https://www.youtube.com/@openmercato)：

- [从 80% 已完成开始使用 Open Mercato](https://www.youtube.com/watch?v=53jsDjAXXhQ) · [用自主技能从零构建应用](https://www.youtube.com/watch?v=y-lxRrAzbYc) · [构建一个带自定义加密后台的落地页](https://www.youtube.com/watch?v=fb47pmH6ojE)
- [在 Linux 和 macOS 上构建独立应用](https://www.youtube.com/watch?v=uJn42SLVyI0) · [如何在 Windows 上搭建 Open Mercato](https://www.youtube.com/watch?v=eX1SqfDPhkU) · [Open Mercato Cloud 导览](https://www.youtube.com/watch?v=0jdlGSlZusI) · [Cezar 演示](https://www.youtube.com/watch?v=nNLJm9gArnE)
- 面向非开发者：[免费视频课程，基于 Open Mercato Cloud 构建（波兰语）](https://help.openmercatocloud.com/pl/)

<a id="community-and-support"></a>
## 社区与支持

- **Discord：** 在 [Open Mercato Discord](https://discord.gg/f4qwPtJ3qA) 上与团队和其他构建者交流。
- **参与贡献：** 欢迎各种规模的贡献，从修复和文档到新模块。阅读 [CONTRIBUTING.md](CONTRIBUTING.md)，向 `main` 分支提交拉取请求，并使用 [Issues](https://github.com/open-mercato/open-mercato/issues) 或 [Discussions](https://github.com/open-mercato/open-mercato/discussions)。扩展模块时，架构和约定的深入指导见 [AGENTS.md](AGENTS.md)。
- **名人堂：** 认识 [Open Mercato Agentic Hackathon 冠军](COMMUNITY.md#hall-of-fame)。
- **正在规划项目？** 不要单打独斗：写信到 [info@openmercato.com](mailto:info@openmercato.com)，我们会为你对接一家 **认证合作伙伴机构**。我们的合作伙伴计划认证那些积极使用并为 Open Mercato 贡献的软件咨询公司。

**支持方** [Blacksmith](https://www.blacksmith.sh/)：其 GitHub Actions 运行器为 Open Mercato 的持续集成提供动力；以及 Catch The Tornado：

<a href="https://catchthetornado.com/"><img src="./apps/mercato/public/catch-the-tornado-logo.png" alt="Catch The Tornado 标志，Open Mercato 的支持方" width="96" /></a><br />
Open Mercato 由 [Catch The Tornado](https://catchthetornado.com/) 提供支持。

<a id="license-and-enterprise"></a>
## 许可与企业版

Open Mercato Core 现在和将来都采用 MIT 许可，完全开源。参见 [LICENSE](LICENSE)。

企业功能位于 `@open-mercato/enterprise`（[packages/enterprise](packages/enterprise/README.md)）以及配套的 **`packages/enterprise-*`**（`@open-mercato/enterprise-*`）包中——包括企业文档 OCR 提供方（`@open-mercato/enterprise-ocr-provider-*`，其中只有默认的 `@open-mercato/ocr-provider-openai` 属于 MIT 开源）、企业队列驱动（`@open-mercato/enterprise-queue-*`）、企业备份存储驱动（`@open-mercato/enterprise-backup-storage-*`）以及托管云缓存提供方——它们采用[商业许可](packages/enterprise/LICENSE.md)，不属于 MIT 开源范围；**企业订阅**的说明见[企业版 README](packages/enterprise/README.md)。需要实施支持请联系我们：[info@openmercato.com](mailto:info@openmercato.com)
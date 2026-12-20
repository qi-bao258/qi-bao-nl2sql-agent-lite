<div align="center">
  <h1>电商问数 Lite · 2 核 2G 轻量版</h1>
  <h4>qi-bao-nl2sql-agent-lite</h4>
  <p><em>用中文查询订单与退款，沿着图表、SQL 和指标口径核对每个数字。</em></p>

![NL2SQL](https://img.shields.io/badge/AI-NL2SQL-176553)
![LangGraph](https://img.shields.io/badge/LangGraph-Agent-1C3C3C)
![FastAPI](https://img.shields.io/badge/FastAPI-SSE-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-TypeScript-3178C6?logo=react&logoColor=white)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

[2 核 2G 轻量部署](docs/deployment-lite.md) • [快速开始](#quick-start) • [核心能力](#features) • [功能截图](#screenshots) • [完整版仓库](https://github.com/qi-bao258/qi-bao-nl2sql-agent)

</div>

面向 2 核 2 GB Linux 服务器的独立版本。使用 MySQL 和 BM25 检索字段值，Qdrant 存储向量，默认使用本地词法向量，也可连接云端向量服务。无需部署 Elasticsearch 或本地 TEI。聊天模型需要单独配置 API Key。

![电商问数工作台，含分类示例、历史会话、收藏和管理员入口](docs/screenshots/workspace-home.png)

<a id="project-introduction"></a>

## 从一句经营问题到一张可核对的报表

**“2025 年各渠道的销售额是多少？”** 在工作台输入这个问题，查看各渠道的排名和金额，再追问“只看华东，按月拆分”。如果某个月的表现异常，可以继续比较上月，检查哪些渠道或品类贡献了变化。

核对结果时，展开 SQL 看时间范围与分组，打开「指标口径」确认销售额是否扣除退款，最后筛选明细并导出 CSV。仓库提供电商样例数仓、指标定义和评测用例，便于在本地复现这条分析路径。

[工作台使用指南与 FAQ](docs/workspace-guide.md) · [指标与计算口径](docs/metric-semantics.md) · [评测方法与结果](docs/agent-validation.md) · [完整图集 · 25 张](docs/screenshots/README.md)

<a id="features"></a>

## ✨ 核心能力

- **会话式问数**。用时间、指标和维度组合问题。系统结合历史补全追问，遇到歧义时可请求澄清，也能直接回答指标解释类问题。
- **业务口径与 SQL 生成**。并行检索字段、字段取值、业务指标和相似 SQL 示例，筛选候选表与指标，补充关联条件后生成查询。
- **可核对的分析结果**。工作台分步显示执行进度、SQL、表格、图表和文字解读。表格支持排序、筛选和 CSV 导出。
- **变化归因**。围绕比较周期与基准，按维度拆解差异。贡献值用于定位变化来源，业务原因仍需结合活动、库存等外部证据判断。
- **成员与数据管理**。管理员可创建或删除其他账号、导入业务数据、配置全站模型。分析师从脱敏视图查询数据。
- **日常复用**。历史和收藏按账号区分。桌面端可收起侧栏，手机端可从菜单回到之前的会话。

<a id="screenshots"></a>

## 🖼️ 功能截图

> 截图来自隔离演示会话。图表和表格使用仓库样例数据及评测 SQL 计算，流程、解读、归因和管理操作使用演示回放。截图不包含真实用户凭据。

### 提问、追问与归因

![问数回答中的渠道对比、数据表格与解读](docs/screenshots/workspace-results.png)

| 组合提问 | 继续追问 | 分析变化 |
| --- | --- | --- |
| ![组合时间、指标和维度](docs/screenshots/workspace-builder.png) | ![会话追问](docs/screenshots/workspace-followup.png) | ![比较基准与归因](docs/screenshots/workspace-diagnosis.png) |

### 核对数据与管理工作台

| 查看执行流程 | 核对 SQL | 筛选与导出 |
| --- | --- | --- |
| ![执行流程](docs/screenshots/workspace-flow.png) | ![SQL](docs/screenshots/workspace-sql.png) | ![筛选与导出](docs/screenshots/workspace-filter.png) |

| 用户管理 | 工作台模型配置 |
| --- | --- |
| ![开通账号与成员列表](docs/screenshots/workspace-members.png) | ![主模型和轻量模型的配置表单](docs/screenshots/workspace-models.png) |

[注册账号](docs/screenshots/workspace-register.png) · [删除成员](docs/screenshots/workspace-delete.png) · [使用说明](docs/screenshots/workspace-accounts.png) · [数据导入](docs/screenshots/workspace-data.png) · [移动端](docs/screenshots/README.md#移动端) · [全部截图](docs/screenshots/README.md)

<a id="quick-start"></a>

## 快速开始

在开发机上准备 Python 3.12+、Node.js 24 和 pnpm。将前端编译好再上传，减少服务器内存占用。

```bash
git clone https://github.com/qi-bao258/qi-bao-nl2sql-agent-lite.git
cd qi-bao-nl2sql-agent-lite
corepack pnpm --dir frontend install --frozen-lockfile
corepack pnpm --dir frontend run build
python scripts/package_lite.py
```

将 `release/` 下的压缩包和校验文件上传到已安装 Docker Compose 的服务器，在上传目录中执行以下命令。

```bash
sha256sum -c shopkeeper-lite.tar.gz.sha256
tar -xzf shopkeeper-lite.tar.gz
cd shopkeeper-lite
bash scripts/lite.sh init
bash scripts/lite.sh deploy
bash scripts/lite.sh health
```

默认入口为服务器本机的 `127.0.0.1:18088`。通过 [SSH 隧道或 HTTPS 反向代理](docs/deployment-lite.md) 访问。初次登录使用 `admin` 和服务器端 `.env.lite` 中的 `AUTH_ADMIN_PASSWORD`。请勿提交该文件。

## 工作台管理

- [修改密码](docs/workspace-guide.md#修改密码) 在侧栏底部验证当前密码，修改后所有设备需重新登录，会话和收藏保留。
- 用户管理支持创建、停用、启用、重置密码和删除其他账号，可查看今日用量。默认关闭公开注册。
- 模型配置支持聊天和向量服务。修改向量设置后执行 `bash scripts/lite.sh reindex`。
- [部署与维护](docs/deployment-lite.md) 涵盖低内存配置、限流、备份和升级。完整版和轻量版各自维护数据卷、账号与密钥。

## 🚧 能力边界

样例数仓覆盖订单、退款及相关维度。利润、广告回报和访问转化率需要额外的成本、投放或流量数据。图表最多展示前 20 行，筛选表格只影响当前结果与导出。重要经营判断请核对 SQL、时间范围和原始数据。

<a id="license"></a>

## 独立开发与开源许可

电商问数工作台的当前版本由 [qi-bao258](https://github.com/qi-bao258) 独立开发和维护，采用 [MIT 许可证](LICENSE) 开源。

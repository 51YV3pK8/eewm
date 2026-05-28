# WebIndexCore

WebIndexCore 是一个面向开发人员与技术研究者的结构化网络资源聚合与导航工具。项目定位于将分散于多个垂直领域的实用网站、技术文档站点与行业资源进行集中索引、分类与版本化管理，解决个人知识管理过程中链接失效、信息孤岛与检索效率低下的问题。目标用户包括全栈工程师、运维人员、技术调研团队以及需要长期维护外部依赖清单的软件项目管理者。

## 功能概览

- **多源资源聚合**：支持手动录入与批量导入外部 URL，自动抓取标题与元数据，生成统一资源清单。
- **分类标签系统**：基于域名、内容类型与行业主题进行多级标签标记，支持自定义分类视图。
- **可用性监控**：定时对已收录链接发起 HTTP 请求，标记失效资源并生成变更日志。
- **全文检索**：基于资源标题、描述与标签的本地全文搜索，响应时间低于 200 毫秒。
- **导出为标准格式**：支持将资源列表导出为 JSON、YAML 或静态 HTML 目录页。
- **访问统计**：记录每个链接的点击次数与最后访问时间，辅助资源价值评估。
- **RSS 订阅集成**：为更新频繁的资源站点生成合并 RSS 源，支持 OPML 导入导出。
- **CLI 管理端**：提供命令行接口用于资源的增删改查、批量校验与配置备份。

## 应用场景

1. **技术团队内部文档中心**：团队 Leader 可使用 WebIndexCore 汇总云服务商控制台地址、内部监控系统链接与第三方 API 文档，新成员入职时一键同步资源清单。

2. **个人知识库外部依赖管理**：在搭建个人 Wiki 或博客时，将引用的所有外部技术文章、工具站与数据源纳入索引，避免两年后链接大面积失效。

3. **行业调研与竞品监控**：市场分析人员可分类保存竞争对手官网、行业资讯平台与标准规范页面，通过可用性监控第一时间发现站点改版或关闭。

4. **开源项目 README 链接维护**：维护者将项目依赖的外部资源（如参考实现、数据集、许可证原文）统一托管于 WebIndexCore，生成动态链接表并定期校验。

5. **本地开发环境资源导航**：在隔离开发环境中部署 WebIndexCore，作为访问内部 GitLab、镜像仓库、制品库与日志系统的统一入口。

## 快速开始

执行以下命令在 Linux 或 macOS 环境下完成部署并启动服务。

```bash
# 克隆仓库至本地
git clone https://github.com/webindexcore/webindexcore.git
cd webindexcore

# 安装依赖（使用 pip 与虚拟环境）
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# 初始化数据库并运行开发服务器
python manage.py migrate
python manage.py runserver 0.0.0.0:8000
```

## 安装要求

| 依赖项        | 必需  | 说明                                                                 |
|---------------|-------|----------------------------------------------------------------------|
| Python        | 是    | 版本 3.9 至 3.11，推荐 3.10，提供 asyncio 与类型提示支持             |
| SQLite        | 是    | 系统自带，用于存储资源元数据与标签关系，生产环境可切换为 PostgreSQL  |
| Redis         | 否    | 启用缓存与任务队列时需要，版本 6.0 以上，用于可用性监控的异步调度     |
| curl          | 是    | 命令行 HTTP 工具，版本 7.68 以上，用于外部链接连通性检测              |
| Git           | 是    | 版本 2.25 以上，用于拉取远程资源列表模板与自动提交变更日志            |
| make          | 是    | GNU Make 3.82 以上，用于执行自动化任务（资源校验、导出）              |

## 文档导航

| 层面         | 目录                      | 回答的问题                                                       |
|--------------|---------------------------|------------------------------------------------------------------|
| 用户手册     | docs/user/quickstart.md   | 如何添加第一个链接、创建分类标签、设置可用性监控周期？           |
| 管理指南     | docs/admin/deployment.md  | 在生产环境使用 Nginx + Gunicorn + PostgreSQL 部署的完整配置？    |
| 开发者文档   | docs/dev/api.md           | 资源增删改查的 REST API 规范是什么？如何编写自定义校验钩子？     |
| 扩展开发     | docs/ext/monitor.md       | 如何增加对新协议（如 FTP、Gemini）的可用性检测支持？             |

## 资源列表

### 机械与工业技术
- [https://www.liduojixie.com](https://www.liduojixie.com)

### 建材与土木工程
- [https://www.ccmbw.com](https://www.ccmbw.com)

### 综合资讯与技术文档
- [https://www.jiajiaf.com](https://www.jiajiaf.com)

### 电气与自动化
- [https://www.lhfeng.com](https://www.lhfeng.com)

### 制造与供应链
- [https://www.ljzyzx.com](https://www.ljzyzx.com)

## 项目结构

```
webindexcore/
├── manage.py                # Django 项目入口，用于运行服务与数据库迁移
├── requirements.txt         # Python 依赖清单，包含 Django、requests、celery 等
├── config/                  # 项目配置目录
│   ├── settings.py          # 主配置文件（数据库、时区、中间件）
│   ├── urls.py              # 路由声明，定义 API 端点与静态页面路径
│   └── celery.py            # 异步任务配置，用于定时校验链接
├── apps/                    # 核心业务模块
│   ├── resources/           # 资源管理子应用（模型、视图、序列化器）
│   │   ├── models.py        # Resource、Tag、CheckRecord 数据模型
│   │   └── validators.py    # URL 规范化与黑名单过滤逻辑
│   ├── monitor/             # 可用性监控子应用
│   │   ├── checker.py       # 基于 curl 与 aiohttp 的并发检测器
│   │   └── scheduler.py     # 周期任务触发器，配合 Celery Beat
│   └── export/              # 导出模块，支持 HTML/JSON/Markdown 渲染
│       └── renderers.py     # Jinja2 模板引擎适配与目录生成器
├── scripts/                 # 运维脚本与 CLI 工具
│   ├── import_batch.sh      # 从 CSV 或 OPML 批量导入链接
│   └── health_check.sh      # 检查数据库连接与 Redis 状态
├── static/                  # 前端静态文件（CSS、JS、图标）
│   ├── style.css            # 响应式布局，适配移动端与暗色主题
│   └── search.js            # 前端全文检索防抖实现
└── templates/               # HTML 模板目录
    └── index.html           # 资源聚合主页，展示分类导航与最新失效链接
```

## 贡献指南

1. **报告缺陷或提议功能**：在 GitHub Issues 页面选择对应模板，填写系统环境（Python 版本、数据库类型）与复现步骤，功能提议需附带至少一个同类工具参考。

2. **本地开发环境搭建**：Fork 本仓库后执行快速开始中的脚本，运行 `python manage.py test` 确保所有单元测试通过，新增代码需包含对应的测试用例（位于 `apps/*/tests/`）。

3. **提交拉取请求**：从 `main` 分支创建特性分支（命名格式 `feature/功能简述` 或 `fix/问题编号`），提交前运行 `make lint` 与 `make format` 统一代码风格（基于 Black 与 isort），PR 描述中需指明是否影响现有资源数据结构。

## 常见问题

**问：校验外部链接时出现大量超时，如何调整检测策略？**  
答：在 `config/settings.py` 中修改 `CHECK_TIMEOUT`（默认 5 秒）与 `CHECK_RETRY`（默认 2 次）。对于已知响应较慢的站点，可在资源编辑页面将该链接的“超时阈值”单独设置为 15 秒。同时建议将可用性监控任务调度至非业务高峰期（例如凌晨 3 点）。

**问：资源列表导出为 JSON 后，再导入时标签关联会丢失吗？**  
答：导出 JSON 时默认包含资源的所有字段以及关联的标签名称（而非内部 ID）。导入脚本会按名称查找或创建标签，因此只要标签名称一致即可正确还原。若需跨项目迁移，请同时导出标签定义表。建议使用 `python manage.py dumpdata --natural-foreign` 生成完整迁移包。

## 许可证

MIT

> 外链数量: 5 | 生成时间: 2026-05-28 18:54:35

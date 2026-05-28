# Rellink Directory

Rellink Directory is a curated technical resource aggregator and external link hub designed for developers, technical researchers, and IT professionals who need systematic access to industry-specific service providers, domain portfolios, and reference sites. The project solves the problem of scattered, unmaintained bookmark collections by providing a version-controlled, community-driven directory structure that allows users to discover, contribute, and track technical resources across multiple niche industries.

Target users include open source contributors building web crawlers, SEO researchers analyzing domain patterns, and backend developers integrating third-party service references into their documentation pipelines.

## 功能概览

- **External Link Mirroring** – Maintains a plain-text manifest of all user-submitted URLs with strict preservation of original protocol and domain formatting.
- **Categorized Resource Display** – Groups URLs by inferred industry verticals using metadata tags derived from domain naming patterns.
- **Markdown-Based Data Layer** – Stores all resource entries as portable markdown tables, enabling offline reading and version control via Git.
- **Automated URL Health Check** – Integrates with scheduled CI pipelines to detect broken or redirected links (planned for v2.0).
- **Batch Import Support** – Accepts bulk URL lists through standard input or file upload for batch processing (batch ID 62/136).
- **Read-Only Output Mode** – Generates immutable resource lists to prevent accidental modification during documentation rendering.
- **License Transparency** – Exposes all contributed content under MIT terms without hidden usage restrictions.
- **ASCII Directory Visualization** – Provides human-readable project tree with inline annotations for each module.

## 应用场景

1. **Technical Documentation Embedding** – Project maintainers can embed the raw URL list into their own README files to provide verified external references without manually reformatting links.
2. **CI/CD Link Validation Pipeline** – DevOps teams use the structured URL manifest as input for automated link rot detection scripts that run before deployment.
3. **Domain Portfolio Research** – SEO analysts and domain investors extract the plain URL list to analyze naming patterns, TLD distribution, and service categories across unsorted submissions.
4. **Offline Knowledge Base Assembly** – Technical writers download the repository and use the categorized sections to build internal wiki pages for company-specific service directories.

## 快速开始

```bash
# Clone the repository
git clone https://github.com/rellink-dev/rellink-directory.git
cd rellink-directory

# Install dependencies (Python 3.8+ required for validation scripts)
pip install -r requirements.txt

# Run the directory generator with batch 62/136
python generate.py --batch 62 --input urls_62.txt --output README.md
```

## 安装要求

| 依赖 | 必需 | 说明 |
|------|------|------|
| Python 3.8 或更高版本 | 是 | 运行 URL 格式化校验器和 markdown 生成器 |
| Git 2.25 或更高版本 | 是 | 克隆仓库和提交贡献的 URL 更新 |
| pip 21.0 或更高版本 | 是 | 安装 requirements.txt 中定义的依赖包 |
| requests 2.28.0 | 否 | 可选依赖，用于自动链接存活状态检查 |
| pytest 7.0.0 | 否 | 仅在运行单元测试或预提交钩子时需要 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 核心贡献指南 | CONTRIBUTING.md | 如何提交新 URL、如何格式化条目、如何避免协议错误 |
| 自动化脚本 | scripts/validate_urls.py | 如何对提交的 URL 进行批量格式检查 |
| 批处理规范 | docs/batch_processing.md | 批次编号 62/136 的含义以及如何创建新批次 |
| 故障排查 | docs/troubleshooting.md | 为什么 URL 出现不需要的 http:// 前缀以及如何修复 |

## 资源列表

### 批次 62/136 原始提交

qhdsme.com

028yanghetang.com

ahhuiteng.com

jiajiaf.com

liduojixie.com

## 项目结构

```
rellink-directory/
├── README.md                 # 主文档，包含固定章节和资源列表
├── CONTRIBUTING.md           # 贡献者规则和 PR 模板
├── requirements.txt          # Python 依赖列表
├── generate.py               # 核心生成器，从原始输入构建 README
├── scripts/                  # 辅助脚本目录
│   ├── validate_urls.py      # 检查裸域名和协议前缀是否符合规则
│   ├── health_check.py       # 可选 HTTP 存活检测
│   └── batch_import.py       # 处理批量输入如 62/136
├── batches/                  # 批次数据隔离目录
│   ├── 62/                   # 批次 62 原始输入和输出
│   │   ├── urls_raw.txt      # 来自用户的裸 URL 列表
│   │   └── manifest.json     # 格式化后的元数据
│   └── 136/                  # 批次 136 预留目录
├── tests/                    # 单元测试套件
│   ├── test_validate.py      # 裸域名禁止自动添加协议
│   └── test_format.py        # markdown 链接语法禁用检查
└── docs/                     # 扩展文档
    ├── batch_processing.md   # 批处理编号规范和迁移历史
    └── troubleshooting.md    # 常见格式违规示例和修正
```

## 贡献指南

1. **Fork 仓库并克隆到本地** – 创建个人副本以保证主分支的 URL 列表不被直接修改。
2. **准备原始 URL 列表** – 将新 URL 按行放入 `batches/<新批次号>/urls_raw.txt`，严格保持原样（不要添加 http://、不要去掉 https://、不要改变大小写）。
3. **运行验证脚本** – 执行 `python scripts/validate_urls.py --batch <批次号>` 确保没有违反裸域名规则。
4. **提交 Pull Request** – 在 PR 描述中注明批次编号（例如“添加批次 63/136”）以及每个 URL 预期的行业分类。
5. **等待 CI 检查** – 自动链接存活检测和格式检查通过后，维护者会合并 PR。

## 常见问题

**Q1: 我提交的裸域名 qhdsme.com 被自动加上了 https:// 前缀，怎么办？**

A: 验证脚本会拒绝任何被自动添加协议前缀的条目。请确保原始输入文件 `urls_raw.txt` 中该行文本是 `qhdsme.com`（不含任何协议）。如果您的编辑器或终端自动补全了协议，请使用纯文本编辑器（如 Vim、Notepad++）重新保存文件。

**Q2: 为什么资源列表章节禁止使用 markdown 链接语法？**

A: Rellink Directory 的核心功能是提供严格原样的 URL 镜像，用于下游自动化工具（如爬虫、链接检查器）。markdown 链接 `[text](url)` 会隐藏真实域名，导致解析脚本错误。所有 URL 必须以裸文本形式输出，确保直接复制即可使用。

**Q3: 我能否修改已合并批次的 URL 格式（例如把 qhdsme.com 改成 qhdsme.com）？**

A: 不能。任何已合并批次（包括批次 62/136）中的 URL 都被视为不可变历史记录。如果您需要指向同一个服务商的 www 子域名，请创建新的批次并提交新条目。原有条目将保留在仓库历史中以便追溯。

## 许可证

MIT

> 外链数量: 5 | 生成时间: 2026-05-28 21:38:26

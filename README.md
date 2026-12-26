<div align="center">
  <h1>AI Quorum</h1>
  <p><strong>让多个大模型围绕同一议题独立发言、互相质询，并把共识与分歧讲清楚。</strong></p>
  <p><a href="https://github.com/u2tt/ai-quorum"><strong>查看源码</strong></a> &nbsp;·&nbsp; <a href="#快速开始"><strong>开始使用</strong></a></p>
  <p>
    <a href="https://github.com/u2tt/ai-quorum"><img src="https://img.shields.io/badge/Python-%3E%3D3.12-3776AB?logo=python&amp;logoColor=white&amp;style=flat-square" alt="Python 3.12 或更新版本"></a>
    <a href="https://github.com/u2tt/ai-quorum/blob/main/LICENSE"><img src="https://img.shields.io/github/license/u2tt/ai-quorum?style=flat-square" alt="MIT License"></a>
    <a href="https://github.com/u2tt/ai-quorum/stargazers"><img src="https://img.shields.io/github/stars/u2tt/ai-quorum?style=flat-square" alt="GitHub Stars"></a>
    <a href="https://github.com/u2tt/ai-quorum/blob/main/pyproject.toml"><img src="https://img.shields.io/badge/package%20manager-uv-6f5cff?style=flat-square" alt="uv"></a>
    <img src="https://img.shields.io/badge/interfaces-CLI%20%2B%20Web-4c8bf5?style=flat-square" alt="CLI 与 Web 界面">
    <img src="https://img.shields.io/badge/storage-SQLite-003B57?style=flat-square" alt="SQLite 本地存储">
  </p>
</div>


<p align="center">
  <img src="docs/screenshots/01-config.png" alt="AI Quorum Web 辩论台的辩题、轮数与正反方席位配置界面" width="820">
  <br><sub>在浏览器中配置辩题、双方席位与模型</sub>
</p>

AI Quorum 提供 **Python 命令行**和**本机 Web 辩论台**。可组合云端模型、本地模型及自定义 OpenAI 兼容端点，让不同模型先独立表达，再围绕彼此观点讨论或进行正反辩论，最后输出结论与分歧。

## 功能概览

- **七种讨论结构**：标准圆桌、牛津辩论、魔鬼代言人、苏格拉底追问、德尔菲评估、头脑风暴、权衡对比。
- **CLI 与 Web 两种入口**：CLI 支持交互式选择或命令行执行；Web 提供正反方多席位对辩、流式发言、可选裁判及历史回看。
- **混合模型来源**：包含云端与本地 provider 预设，也可配置自定义 OpenAI 兼容服务。
- **保留分歧**：讨论结论可以区分共识、分歧和待解决问题，不要求模型强行达成一致。

## 界面预览

<p align="center">
  <img src="docs/screenshots/03-running.png" alt="AI Quorum Web 辩论进行中的流式发言界面" width="820">
  <br><sub>辩论进行中，按发言顺序呈现双方观点</sub>
</p>

<p align="center">
  <img src="docs/screenshots/04-verdict.png" alt="AI Quorum Web 辩论结束后的裁决卡片" width="820">
  <br><sub>裁判结果与双方论点回顾</sub>
</p>

<p align="center">
  <img src="docs/screenshots/05-history.png" alt="AI Quorum Web 的历史会话列表界面" width="820">
  <br><sub>查看并管理已保存的会话</sub>
</p>

<p align="center">
  <img src="docs/screenshots/06-mobile.png" alt="AI Quorum Web 在窄屏设备上的辩论台布局" width="420">
  <br><sub>窄屏布局示例</sub>
</p>

## 快速开始

要求 **Python ≥3.12**，使用 [uv](https://docs.astral.sh/uv/) 管理环境。

```bash
git clone https://github.com/u2tt/ai-quorum.git
cd ai-quorum
uv sync
mkdir -p ~/.quorum
cp .env.example ~/.quorum/.env
```

在 `~/.quorum/.env` 中填写至少一个云端 provider 的 API Key；或者启动并配置可用的本地模型服务。`.env.example` 中的 key 均为占位符，不能直接用于请求。

启动本机 Web 辩论台：

```bash
uv run debate
```

默认打开 `http://127.0.0.1:8770`。也可运行 `uv run debate --port 9000 --no-browser` 指定端口并关闭自动打开浏览器。

## 使用方式

### 命令行

```bash
# 查看当前可用模型与讨论方法
uv run aiq --list-models
uv run aiq --list-methods

# 用前两个模型进行标准圆桌讨论
uv run aiq "远程办公是否应成为默认" -m 1,2 -M standard -r 2

# 只查看执行计划，不调用模型
uv run aiq "该不该读博" -m 1,2 -M oxford --dry-run
```

`-m/--models` 可用序号、模型名或 `all` 选择模型；`-M/--method` 选择方法。CLI 还支持报告格式、超时、token 上限以及串行/并行执行选项，可通过 `uv run aiq --help` 查看完整参数。

### Web 辩论台

```bash
uv run debate                    # 默认监听 127.0.0.1:8770
uv run debate --port 9000        # 使用其他端口
uv run debate --no-browser       # 不自动打开浏览器
```

在页面中设置辩题、轮数、正反方模型席位和可选裁判后即可开始。总席位数需为偶数，正反双方都至少有一名参与者；单场轮数为 1–12。

### 讨论方法

| 方法 | 主要流程 |
| --- | --- |
| `standard` | 独立陈述 → 多轮讨论 → 综合结论 |
| `oxford` | 正反立论 → 交替反驳 → 交叉质询 → 结辩与裁决 |
| `advocate` | 提出方案 → 收敛共识 → 集中攻击 → 辩护与修订 |
| `socratic` | 连续追问 → 修正回答 → 收束结论 |
| `delphi` | 匿名估计 → 匿名互评 → 二次估计 → 汇总 |
| `brainstorm` | 独立发散 → 基于他人点子构建 → 聚类与筛选 |
| `tradeoff` | 拆解方案与维度 → 逐项评分 → 分场景建议 |

## 配置与隐私

配置文件查找顺序为：命令行 `--env <path>`、当前目录 `.env`、`~/.quorum/.env`；进程环境变量中的对应值会覆盖文件值。完整 provider 字段和行为参数见 [`.env.example`](.env.example)。

**本地运行不代表密钥经过加密。** 当前实现中：

- 写入 `.env` 文件的 API Key 以明文保存。仅通过进程环境变量提供的 key 会在该进程中读取，不会写回 `.env`。
- Web 界面新增的模型连接信息和 API Key 会以明文写入 SQLite 默认数据库 `~/.quorum/web.db`；会话参与者记录也会保存 API Key。数据库还会保存辩题、参与者提示词、讨论消息、结果和错误。
- 程序没有对这些密钥做加密，也没有显式设置数据库或配置文件的权限；文件权限取决于运行环境和系统 umask。
- Web 界面与 API 没有内置身份验证或访问控制，默认只监听 `127.0.0.1`。如果绑定到其他网络接口，不要直接暴露给不受信任的网络；应先在外层配置访问控制，并保护本机配置和数据库文件。
- 选择云端模型时，讨论内容会发送给对应模型服务商；使用本地模型时，请求发往你配置的本地推理服务。

请勿把真实密钥提交到仓库，也不要在共享或不受信任的设备上保存凭据。

## 开发

```bash
uv sync --group dev
uv run pytest tests -q
```

项目命令入口：`aiq`（`quorum.cli`）、`debate`（本机 Web 服务）、`debate-cli`（终端双人辩论）。运行 `uv run aiq --help` 或 `uv run debate --help` 查看参数。

## 已知边界

- `oxford`、`socratic` 和 `delphi` 的流程轮次固定，不随通用 rounds 参数改变。
- 内置报告格式为 Markdown、纯文本和 JSON；没有内置 PDF 导出。
- 本地模型需有可访问的本地服务端点；云端模型需配置有效凭据并由对应 provider 提供服务。

## 许可证

本项目采用 [MIT License](LICENSE)。

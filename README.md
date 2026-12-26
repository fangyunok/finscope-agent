# FinScope · 记住已确认资料的金融需求分析 Agent

[![FinScope checks](https://github.com/fangyunok/finscope-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/fangyunok/finscope-agent/actions/workflows/ci.yml)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue)](pyproject.toml)

**把目标期限从 6 个月改成 3 个月，下一次分析该用哪个值？** FinScope 把新资料先存成待确认提议。用户确认前，跨会话分析沿用旧版本。确认后，服务按新期限重新计算，并拒绝仍在使用旧版本的写入。

[演示用户 Alice](data/demo_users.json) 每月收入 8,000 元，必要支出 6,500 元，已有 5,000 元，目标是存到 12,000 元。假设收支不变、忽略利息，差额 7,000 元需要 **5 个完整月份** 才能补足。期限从 6 个月改为 3 个月并确认后，分析结果从「可按期达到」变成「无法按期达到」。

[运行示例](#运行示例) · [工作台截图](docs/assets/workbench.png) · [20 组场景和预期结果](data/evaluation_cases.json) · [逐步评测报告](docs/evaluation_report.json) · [Go 实现](go/docs/go-sidecar.md)

> 全部用户、产品和条款均为合成数据。项目用于验证记忆、计算和工具调用，不提供投资建议或资金操作。

![FinScope 本地工作台显示已确认画像、目标差额、达成时间和模拟产品](docs/assets/workbench.png)

## 运行示例

使用 Python 3.11 或 3.12。首次安装需要联网，`fixture` 模式在本地运行，无需模型服务、API 密钥或 Go 环境。

```bash
git clone https://github.com/fangyunok/finscope-agent.git
cd finscope-agent
```

**Windows PowerShell**

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.lock.txt
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
.\.venv\Scripts\python.exe -m finscope doctor --mode fixture
.\.venv\Scripts\python.exe -m finscope demo --db runs/demo.sqlite --mode fixture
```

**Linux / macOS**

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.lock.txt
.venv/bin/python -m pip install -e '.[dev]'
.venv/bin/python -m finscope doctor --mode fixture
.venv/bin/python -m finscope demo --db runs/demo.sqlite --mode fixture
```

[`demo`](src/finscope/cli.py) 会模拟确认资料、重建服务、修改期限，最后删除演示用户 Alice 的记忆和记录。请保留单独的演示数据库，避免与工作台共用。可用以下字段核对输出。

| 操作 | 输出字段 | 含义 |
| --- | --- | --- |
| 确认后分析 | `monthly_surplus="1500.00"`，`goal_gap="7000.00"`，`months_to_goal=5` | 收支计算由 `Decimal` 完成，所需月数向上取整。 |
| 重建服务 | `profile_restored=true` | 从 SQLite 读回同一版本的已确认资料。 |
| 确认 3 个月期限 | `updated_horizon_feasible=false` | 期限变短，所需月份仍为 5 个月。 |
| 删除记忆 | `old_run_inaccessible=true`，`final_status="needs_profile"` | 旧分析不可访问，新任务要求补充并确认资料。 |

### 手动试一次未确认变更

在 Windows 使用下面的命令。Linux / macOS 将后续命令中的 `.\.venv\Scripts\python.exe` 换成 `.venv/bin/python`。

```powershell
.\.venv\Scripts\python.exe -m finscope serve --mode fixture
```

1. 打开 <http://127.0.0.1:7862>，切换到 `alice`。在全新工作台点击「填入模拟资料」和「核对画像变更」，勾选确认声明，点击「确认此版本变更」。
2. 点击「使用当前画像分析」。在目标计算结果中核对 5 个月，并查看唯一符合约束的模拟候选 `FS-CASH`。
3. 将表单期限改为 3 个月，点击「核对画像变更」，暂时保留待确认状态。使用默认分析消息再次分析，结果仍应显示 6 个月的已确认期限。
4. 确认该版本变更，再次分析。此时期限为 3 个月，可展开「查看计算输入、排序依据与 MCP 调用轨迹」核对依据。

离线模式下，普通文本消息会触发基于已确认画像的分析。要直接通过消息提出变更，可输入 `{"horizon_months": 3}`。[解析规则](src/finscope/model.py) · [HTTP 与 MCP 示例](docs/API.md)

工作台默认只监听回环地址，使用演示账号选择器和签名会话 Cookie。数据库默认位于 `runs/finscope.sqlite`，可通过 `--db` 或 `FINSCOPE_DB_PATH` 修改。种子导入只创建用户目录，示例资料仍需手动确认。面向多用户部署的身份接入计划见[演进路线](docs/ROADMAP.md)。

## 记忆、计算与引用

```mermaid
flowchart TD
    A[网页或 CLI] --> B{输入包含资料变更?}
    B -->|是| C[生成差异提议]
    C --> D[人工确认版本和内容摘要]
    D --> E[(SQLite 已确认画像)]
    B -->|否| F[通过 MCP 读取当前画像]
    E --> F
    F --> G[Decimal 计算目标与期限]
    F --> H[硬约束过滤和规则排序]
    G --> I[带画像版本和工具轨迹的分析结果]
    H --> I
    A --> J[只读条款问答]
    J --> K[按生效日期检索并核对引用]
```

### 如何防止旧资料写回来

| 情况 | 服务端处理 |
| --- | --- |
| 同时确认或修改同一份提议 | [确认事务](src/finscope/service.py)核对 `proposal_id`、画像基础版本和内容摘要。写入后递增版本并保留字段来源，已过期的提议失效。 |
| 删除时仍有分析进行 | 清除该用户在应用数据库中的画像、字段来源、历史、提议、反馈、运行与事件记录，递增 `memory_epoch`，拦截旧请求写回。[并发与隔离测试](tests/test_service.py) |
| 重试相同请求 | 对同一用户的 `request_id` 比对输入、模式、画像版本、记忆代次和反馈版本。完全相同的已完成结果可以复用，仍在执行或状态冲突时返回 409。 |
| 用户收藏或排除某个候选 | 收藏保留兴趣信号，明确排除会影响候选列表。风险偏好只随确认后的画像变更更新。 |

[工具网关](src/finscope/tools.py)将身份绑定到服务端上下文。五个 MCP 工具分别读取本人画像、计算目标、匹配产品、检索条款和提出画像变更。确认动作由用户通过业务接口完成。工具参数需通过白名单，默认超时 15 秒，超时和协议错误分别映射为 504、502。

### 为什么能匹配却赶不上期限

[现金流计算](src/finscope/calculations.py)和[产品筛选](src/finscope/matching.py)回答两个问题。前者判断何时能达到目标，后者判断可用余额与哪些模拟产品的条款相符。即使有符合条件的候选，目标仍可能无法按期达到。

- **金额**使用非负人民币字符串，最多两位小数。计算使用 50 位精度的 `Decimal` 上下文，所需完整月数按 `ROUND_CEILING` 取整。已达成目标、结余为零和负结余都有[独立测试](tests/test_calculations.py)。
- **筛选**先核对金额区间、锁定期限、流动性和风险上限。应急目标额外要求立即取用。被排除的产品返回理由和相关条款。
- **排序**采用 `rule-baseline-v1`。目标、流动性、期限、风险的最高分依次为 40、30、20、10，费用最多扣 10 分。同分按 `product_id` 升序。分数仅描述规则匹配程度。

[模拟目录](data/catalog.json)有 8 个产品的有效版本和 1 份历史版本，共 54 条条款。示例分析按固定日期 `2026-10-03` 检索。[目录实现](src/finscope/catalog.py)先筛生效区间，再按关键词检索。生效版本冲突或条款 ID 歧义会阻止相关记录进入检索结果。

[条款问答](src/finscope/agent.py)在离线模式直接展示原文。接入模型后，程序核对引用 ID、回答片段及条款片段是否分别存在于对应文本。通过字面校验的结果标记为 `pending_review` 和 `semantic_support_verified=false`，原文是否支持结论仍需人工核查。

## 验证结果与复现

[已保存的评测报告](docs/evaluation_report.json)记录了 **20 / 20 组模拟序列通过，83 次本地 MCP 调用，0 次模型调用**。每组使用独立临时数据库，预先标注计算结果与行为约束。报告覆盖跨会话恢复、待确认修改、删除、用户隔离、金额边界和条款版本，不衡量真实模型准确率或投资收益。

```powershell
.\.venv\Scripts\python.exe -m finscope evaluate --output runs/evaluation.json
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe -m build --wheel
```

[本地验证记录](docs/EVALUATION.md)列出 100 项 Python 测试，涵盖 39 项领域规则、27 项记忆与业务逻辑、19 项 Agent 和模型协议、13 项网页接口、2 项序列与打包检查。[CI 工作流](.github/workflows/ci.yml)在 Ubuntu / Windows 与 Python 3.11 / 3.12 上运行，另检查数据副本、wheel 独立安装和实际 HTTP 请求。

## 可选扩展

### 接入 Qwen 或兼容 API

模型负责从用户明确提供的文本中提取变更字段，以及依据检索条款生成带引用的回答。应用仅读取进程环境变量，配置参考 [`.env.example`](.env.example)。下面的服务地址和模型 ID 需与本机部署一致。

```powershell
$env:FINSCOPE_QWEN_BASE = "http://127.0.0.1:11435/v1"
$env:FINSCOPE_QWEN_MODEL = "qwen3:4b-instruct"
.\.venv\Scripts\python.exe -m finscope doctor --mode qwen
.\.venv\Scripts\python.exe -m finscope serve --mode qwen
```

`doctor` 仅检查模型目录。需要密钥时配置 `FINSCOPE_QWEN_KEY`，其他 OpenAI 兼容服务使用 `FINSCOPE_API_BASE`、`FINSCOPE_API_MODEL`、`FINSCOPE_API_KEY` 并选择 `--mode api`。密钥与个人数据库请勿提交。

### Go 计算服务与 MCP Server

[Go 模块](go/)用 `math/big.Rat` 实现现金流计算，另提供约束匹配、规则评分和条款检索。[金额和匹配测试](go/core/matching_test.go)与[检索测试](go/core/search_test.go)使用 Python 参考结果核对样例。SQLite 记忆、版本确认和模型抽取仍由 Python 服务处理。

在独立终端进入仓库根目录，使用 [`go.mod`](go/go.mod) 指定的 Go 版本运行测试。

```bash
cd go
go test ./...
```

在 `go/` 内可运行 `go run ./cmd/finscope-sidecar` 启动计算与匹配 HTTP 服务，或运行 `go run ./cmd/finscope-mcp` 启动包含三个无状态工具的 stdio MCP Server。详见[接入说明](go/docs/go-sidecar.md)。

[架构与数据边界](docs/ARCHITECTURE.md) · [验证范围](docs/STATE.md) · [演进路线](docs/ROADMAP.md) · [MIT 许可](LICENSE)

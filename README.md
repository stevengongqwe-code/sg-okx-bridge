# SG-OKX-Bridge — 本地只读预览

这是从原有 OKX MCP 交易桥导出的独立安全预览，保留原工程的风险预检、订单参数处理和测试。**不是生产交易系统：真实及模拟盘的下单、撤单、调杠杆、设置或修改止盈止损一律禁用。** 现有私有部署不会被修改或接管。

## 架构与纵深防御模型

```mermaid
flowchart LR
  Client[本地 MCP 客户端] -->|127.0.0.1 + Bearer Token + 无 Origin| HTTP[HTTP 守卫 server.mjs]
  HTTP -->|校验 Host / Body <= 64KiB| MCP[MCP Tool Router]
  MCP -->|demo_preflight| Demo[纯内存虚构风控预检 risk.mjs]
  MCP -->|market / account 只读工具| NetGate{SG_OKX_NETWORK=enabled?}
  NetGate -->|否 默认离线| BlockOff[Fail Closed: Offline mode]
  NetGate -->|是| CliAllow[approval.mjs 只读白名单 + 本地 TTY 校验]
  MCP -->|submit_order / close_position / cancel_order / set_tpsl / amend_tpsl| BlockWrite[disabledPreview 立即拒绝]
```

### 工具能力边界

| 类别 | 工具名 | 行为与约束 |
|---|---|---|
| **离线演示** | `demo_preflight`、`status` | 完全本地运行，使用虚构参数演示 `preflightEntry` 风控输出，不读取凭证、不联网 |
| **本地紧急开关** | `stop_new_entries`、`kill_switch` | 仅更新本机 `policy.json` / `state.json`，不会触碰交易所既有订单或仓位 |
| **只读行情/账务** | `instrument_catalog`、`market_snapshot`、`research_snapshot`、`account_overview`、`api_permissions`、`account_status`、`order_status` | 默认离线拒绝；需显式导出 `SG_OKX_NETWORK=enabled`，账户只读另要求本地交互式 TTY 与独立配置的预览版 macOS Keychain 条目 |
| **交易写入（已禁用）** | `submit_order`、`close_position`、`cancel_order`、`set_tpsl`、`amend_tpsl` | 在 MCP 处理层（`disabledPreview`）和 CLI 层（`approval.mjs`）双重强制拒绝 |

### 核心模块说明

| 文件 | 职责 |
|---|---|
| `server.mjs` | 仅绑定 `127.0.0.1` 的 Streamable HTTP MCP 服务端、Bearer 鉴权、请求体上限及工具注册 |
| `risk.mjs` | 纯函数风控预检（`validateLivePolicy`、`preflightEntry`、`checkIncrements`、`notionalUsdt` 等），无 I/O |
| `order-mode.mjs` | 合约持仓模式（`long_short_mode` / `net_mode`）、仓位选择与杠杆变更安全约束 |
| `decimal.mjs` | 基于 Zod v4 的高精度十进制入参校验与无科学计数法展开（`toPlainDecimal`） |
| `approval.mjs` | 只读 CLI 命令白名单与 `assertPublicOperationAllowed` Fail-Closed 门禁 |
| `demo.mjs` | 本地离线 `demo_preflight` 冒烟客户端 |

## 已实现与限制

- MCP HTTP 服务仅绑定本机 `127.0.0.1`，使用自动生成的本地 bearer token；拒绝带浏览器 Origin 或非本机 Host 的请求。公网上的 OAuth 和远程接入已移除，请勿通过隧道发布。
- 默认离线；`demo_preflight` 使用固定虚构数据，不读取账户或凭证、不访问交易所、不下单。
- 显式设置 `SG_OKX_NETWORK=enabled` 后，市场只读接口可访问网络；账户只读操作还要求服务进程有本地交互式终端、为预览版单独配置的 OKX 凭证以及有效 token；预览版不会复用原私有服务的 Keychain 条目。**未验证真实账户端到端功能。**
- 五个交易写入工具会立即拒绝，并且 CLI 层另有只读白名单。即使修改本地策略，也不能通过这些接口下单。旧风控函数只是预检，不能证明交易安全。
- 请求体上限 64 KiB，不支持分块请求；不接受浏览器直连。服务日志不记录 token；请不要把生成的 `auth-token`、账户数据、策略或日志提交或粘贴到聊天。
- 经过实际验证的环境：macOS 26、Apple Silicon ARM64、Node.js 22（以及 GitHub Actions Ubuntu Runner 上的 Node 22 单元测试）。其他平台尚未验证真实交互环境；账户凭证读取使用 macOS Keychain。

## 安装与离线演示

依赖 Node.js 22 和 npm。第一次安装要联网下载开源依赖；演示本身不访问外网，也不需要账户或 API Key。

```sh
npm ci --ignore-scripts
if [ ! -e policy.json ]; then cp policy.example.json policy.json; else echo "保留现有策略"; fi
npm start
```

保持服务在第一个终端运行，在项目目录的第二个终端执行：

```sh
npm run demo
```

应看到包含 `simulation` 的结果；所有数据为虚构。服务在首次启动时生成仅供本机使用的 `auth-token` 文件。按 `Ctrl+C` 停止预览服务；不会影响已有的其他服务。若端口冲突，在两个终端使用同一个自选端口导出 `SG_OKX_PORT` 后再运行。不要复制既有私有部署的策略、Key 或令牌。

```sh
npm test
```

测试使用虚构输入和临时本地服务，不访问真实交易所（CI 通过 `.github/workflows/ci.yml` 在每次 Push/PR 自动运行语法检查与 `npm test`）。首次安装会产生 `node_modules`；依赖审计数据随时间变化，应定期运行 `npm audit`。

## 边界与许可证

这是从私有项目清洗的**无历史快照**，未包含原部署、Keychain 内容、凭据、配置、状态、日志、备份或原内嵌第三方仓库。根项目采用 [MIT License](LICENSE)，第三方 npm 依赖各有自己的许可证；分发依赖时须保留相应许可声明。详见 [SECURITY.md](SECURITY.md) 与 [CONTRIBUTING.md](CONTRIBUTING.md)。

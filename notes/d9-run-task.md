# D9｜跑通你的项目（必做任务提交件）

> 项目：**Reactive ColdSwitch**（赛道 2 / 场景 2 钱包守护）
> 参赛仓库：<https://github.com/emptytouch/reactive-coldswitch>
> 日期：2026-11-29（补交）

## 一张时序图（三段链路）

```mermaid
sequenceDiagram
    participant H as 热钱包 (Sepolia)
    participant T as TestToken (Sepolia)
    participant R as ColdSwitchReactive (Lasna)
    participant S as 系统合约 0x8888…
    participant P as Callback Proxy (Sepolia)
    participant G as Guardian (Sepolia)
    participant C as 冷钱包 (Sepolia)

    H->>T: transfer(cold, 60 TEST)
    T-->>S: emit Transfer(from=HOT, to, value)
    Note over T: topic0=Transfer/topic1=HOT<br/>这是源链事件
    S->>R: react(LogRecord) onlySystem
    Note over R: react() 判断：<br/>topic0 匹配 ∧ topic1=HOT<br/>∧ value≥50 ∧ 幂等 ∧ 上限内
    R->>S: requestCallbackV_1_0(Guardian, payload)
    S->>P: 投递回调（注入 reactive 地址）
    P->>G: onSweep(reactive, txHash, value)
    Note over G: onlyServiceProvider<br/>onlyCallbackSender
    G->>T: transferFrom(HOT, COLD, min(余额,授权))
    T-->>C: 剩余资产到账
    G-->>G: emit GuardianSwept
```

文字版（若 Mermaid 不渲染）：

```
源链 Sepolia               Reactive Lasna              目标链 Sepolia
热钱包 transfer ──emit Transfer──▶ react() 判断 ──requestCallback──▶ Guardian.onSweep
(from=HOT,60)   (topic1=HOT)   (阈值/幂等/上限)   (Proxy 注入地址)   → 搬资产到冷钱包
```

## 用自己项目的合约（不是示例改名）

三个合约都是 ColdSwitch 项目自研逻辑，不是模板示例改个名字：
- **ColdSwitchReactive**：订阅的是真实 ERC-20 `Transfer` 且 `topic1` 锁热钱包，判断逻辑含阈值 + `(txHash,logIndex)` 幂等 + 单次/累计上限 + 次数上限自动退订——模板示例只订阅 Ping 事件、只判一个阈值。
- **Guardian**：目标链动作是「把热钱包剩余资产搬到写死的冷钱包」，`onlyServiceProvider` + `onlyCallbackSender` 两道校验，搬 `min(余额, 授权额度)`——模板示例的回调只是 emit 一条记录。
- **TestToken**：带 `approve/transferFrom` 的事件源，供守护动作真正搬动资产。

本任务刻意**只跑一条最简链路**：1 条源链（Sepolia）→ 1 条目标链（Sepolia）→ 1 个触发条件（单笔 ≥ 50 TEST）。没做多链、没做前端、没接 AI，先让链路真实跑通。

## 一句话订阅过滤条件

订阅 Sepolia 上测试代币的 ERC-20 `Transfer` 事件，用 `topic1 = 热钱包地址` 精确锁定「只听热钱包转出」，金额低于 50 TEST 直接 `return` 不触发；单笔转出 ≥ 50 TEST 即请求目标链 Guardian 把授权额度内的剩余资产搬到写死的冷钱包。

## 三笔真实交易（已验证）

| 环节 | 链 | 交易链接 | 说明 |
|---|---|---|---|
| ① 源链事件 | Sepolia | [0x7368eb7e…22df2](https://sepolia.etherscan.io/tx/0x7368eb7e99febd1fb7b565d359b755eed0dc5ad3b8b6b7fe3dc2950a56522df2) | 热钱包转出 60 TEST，emit Transfer，topic1=热钱包 |
| ② Reactive `react()` | Lasna | [0x8cbb2dc5…e35687](https://lasna.reactscan.net/tx/0x8cbb2dc5452f86421658af7b3b3793bc5076c33aae0ca8e05afab5a75ae35687) | `Watched` 事件，data 带 ① 的 txHash，证明因果 |
| ③ 目标链回调 | Sepolia | [0x2266055a…ca77d7](https://sepolia.etherscan.io/tx/0x2266055a91d72c2a4ea3b3e97fa328f5ca6f2944b80c9f76296bf40032ca77d7) | `GuardianSwept`，资产搬到冷钱包 |

## 合约地址

| 合约 | 链 | 地址 |
|---|---|---|
| TestToken | Sepolia | `0x917e87Be1e5FB3428381b18eec82CD8B08a48627` |
| ColdSwitchReactive | Lasna | `0x4cb06EB11CA96A34e8dC0B642C8b383eD2B8817e` |
| Guardian | Sepolia | `0x9857185DF47156fde884c18AfD568278B764DDEA` |

## 链上状态核验

- Reactive `remaining`：5 → 4（处理 1 次）
- Reactive `sweptTotal`：60 TEST
- Reactive `lastReactBlock`：9508427
- Reactive `debt`：0（未欠费，正常执行）
- Guardian `sweepCount`：1
- 冷钱包余额：500 → 560 TEST（确实收到搬来的资产）

## 关键实现（对齐 Omni 新写法）

- `react()` 带 `onlySystem`；回调用 `requestCallbackV_1_0`
- 订阅六参数锁定 chainId + 代币地址 + topic0 + topic1=热钱包，`REACTIVE_IGNORE` 处理 topic2/3
- 过滤全用 `return`（revert 照样收费）：事件类型、来源、阈值、幂等（txHash+logIndex）、单次上限、累计上限
- 次数上限 5，达到后自动 `unsubscribe`
- Guardian 继承 `AbstractCallback`，`onlyServiceProvider` + `onlyCallbackSender` 两道校验；目标地址写死冷钱包，搬 `min(余额, 授权额度)` 尊重有限授权

## 测试

`forge test` 11/11 通过：构造订阅、onlySystem、正常触发、阈值/来源/重放/单次上限拦截、次数退订、完整链路、冒充回调拒绝、伪造 sender 拒绝。

## 卡点与解决（真实踩坑）

1. `forge script --broadcast` 部署 OOG：publicnode 的 `eth_estimateGas` 低估，`gasUsed == gasLimit`。改用 `cast send --create` + `cast estimate --create` 实测后显式 gasLimit（TestToken 4M / Reactive 2M / Guardian 5M）。
2. Guardian 最初搬 `balanceOf(HOT)` 超过 approve 额度被拒，改为 `min(余额, 授权额度)`。
3. Sepolia Callback Proxy 用 2026-11 新地址 `0xAa14d9Cd…`，旧地址不投递。

详见参赛仓库 [README](https://github.com/emptytouch/reactive-coldswitch/blob/main/README.md) 和 [docs/architecture.md](https://github.com/emptytouch/reactive-coldswitch/blob/main/docs/architecture.md)。

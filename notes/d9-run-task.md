# D9｜跑通你的项目（必做任务提交件）

> 项目：**Reactive ColdSwitch**（赛道 2 / 场景 2 钱包守护）
> 参赛仓库：<https://github.com/emptytouch/reactive-coldswitch>
> 日期：2026-11-29（补交）

## 一句话订阅过滤条件

订阅 Sepolia 上测试代币的 ERC-20 `Transfer` 事件，用 `topic1 = 热钱包地址` 精确锁定「只听热钱包转出」，金额低于 50 TEST 直接 `return` 不触发；单笔转出 ≥ 50 TEST 即请求目标链 Guardian 把授权额度内的剩余资产搬到写死的冷钱包。

## 三笔真实交易（已验证）

| 环节 | 链 | 交易哈希 | 说明 |
|---|---|---|---|
| ① 源链事件 | Sepolia | `0x7368eb7e99febd1fb7b565d359b755eed0dc5ad3b8b6b7fe3dc2950a56522df2` | 热钱包转出 60 TEST，emit Transfer，topic1=热钱包 |
| ② Reactive `react()` | Lasna | `0x8cbb2dc5452f86421658af7b3b3793bc5076c33aae0ca8e05afab5a75ae35687` | `Watched` 事件，data 带 ① 的 txHash，证明因果 |
| ③ 目标链回调 | Sepolia | `0x2266055a91d72c2a4ea3b3e97fa328f5ca6f2944b80c9f76296bf40032ca77d7` | `GuardianSwept`，资产搬到冷钱包 |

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

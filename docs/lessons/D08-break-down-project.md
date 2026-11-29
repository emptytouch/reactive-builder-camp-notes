# D8｜拆解项目（中文精讲）

> 本周目标：把方向卡变成**能跑、能讲、能提交**的作品。原则：**宁窄不宽**，先让一条链路真实跑通，再加功能。
> 课程原文：第 2 周 D8（11/23）｜本周没有新 API，是设计日。
> 你的项目：**Reactive ColdSwitch**（赛道 2，场景 2 钱包守护，单人）。

一句话：**先把「监听什么 → 判断什么 → 做什么 → 失败了怎样」画成一张图，图能画清楚，代码就是填空。**

---

## 一、为什么设计日不能跳过

第 2 周 7 天里，D8 是唯一不产出链上交易的一天，也是最省钱的一天。很多人跳过它直接写代码，结果是：订阅了全量 Transfer、没设阈值、Guardian 权限没写死，D10 加保护时推倒重来。

Reactive 项目的成本结构决定了**设计错误比代码错误贵**——订阅一旦部署，每个事件都扣费，写错了就是持续烧钱。所以 D8 的价值是：在花第一笔测试币之前，把三件事定死。

---

## 二、三段时序图（ColdSwitch 版）

原文要求画「三段时序图」，本质是回答 four questions。这是你要画进 README 的图：

```
① 源链事件（Ethereum Sepolia）
   热钱包 0xAAA… 执行 ERC-20 transfer(cold, 50e18)
   → emit Transfer(from=0xAAA…, to=0xBBB…, value=50e18)
   → topic0 = 0xddf252ad…23b3ef（Transfer 事件签名，固定）
   → topic1 = 0xAAA…（from = 热钱包，left-pad 到 32 字节）
   → topic2 = 0xBBB…（to，本例用 REACTIVE_IGNORE 忽略）
   → data   = abi.encode(50e18)

② Reactive 合约（Lasna）
   react(LogRecord calldata log_) onlySystem
   → 判断 log_.topic0 == TRANSFER_TOPIC0
   → 判断 log_.topic1 == uint256(uint160(HOT_WALLET))   ← 只听热钱包转出
   → 解码 value = abi.decode(log_.data, (uint256))
   → if (value < THRESHOLD) return;                     ← 低于阈值直接返回
   → if (swept[log_.txHash][log_.logIndex]) return;     ← 幂等：同一事件只处理一次
   → requestCallbackV_1_0(...)                          ← 请求目标链回调

③ 目标链回调（Sepolia，与源链可同链）
   Guardian.onSweep(address reactive_, uint256 value_) 
       external onlyServiceProvider onlyCallbackSender(reactive_)
   → 把剩余代币从热钱包转到硬编码冷钱包 COLD_WALLET
   → emit GuardianSwept(value_, block.timestamp)
```

**四个必须回答的问题**：

| 问题 | ColdSwitch 的答案 |
|---|---|
| 源链事件长什么样 | `Transfer(from,to,value)`，topic0 稳定，**topic1 = 热钱包地址**（这就是那个「至少一个 indexed 参数」） |
| `react()` 判断什么 | `value >= 阈值` **且** `from == 热钱包` **且** 未处理过；否则 `return` |
| 目标链做什么 | Guardian 把剩余额度内的代币转到写死的冷钱包，emit 告警事件 |
| 失败了怎么办 | 合约余额耗尽自动停（D2 的 debt 机制）；冒充调用被两道权限挡；目标链交易失败要留人工恢复路径 |

---

## 三、订阅参数怎么定（先算 topic0）

D8 就要把订阅六参数定死，别等到 D9 再猜——你第一周踩过「topic0 填成 Transfer 却发了 Ping」的静默坑。

```bash
# topic0：Transfer 事件签名
cast keccak "Transfer(address,address,uint256)"
# 0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef

# topic1：热钱包地址，左填充到 32 字节
cast pad --left 0xAAA…（你的热钱包地址）
```

六个参数：

```solidity
SYSTEM.subscribe(
    ORIGIN_CHAIN_ID,      // 11155111 (Sepolia)
    TOKEN_ADDR,           // 你部署的测试代币
    TRANSFER_TOPIC0,      // 0xddf252ad…
    uint256(uint160(HOT_WALLET)), // topic1 = from = 热钱包
    REACTIVE_IGNORE,      // topic2 = to，不关心
    REACTIVE_IGNORE       // topic3
);
```

> ⚠️ 六参数里只要有一个和订阅时不一致，`unsubscribe()` 就会静默失败。D8 就把这六个值写成常量，D9/D10 直接引用，别到处硬编码。

---

## 四、建仓库骨架（今天要真做）

另开公开仓库 `reactive-coldswitch`，**不要**用旧的练习仓 `reactive-builder-camp` 直接提交——旧成果只能当依赖，拿旧项目参赛会被判无效。

```
reactive-coldswitch/
├─ foundry.toml
├─ src/
│   ├── ColdSwitchReactive.sol   # Lasna：订阅 + react() 判断
│   ├── Guardian.sol             # 目标链：转冷钱包 + 告警
│   └── interfaces/
│       └── ITestToken.sol
├─ script/
│   └── Deploy.s.sol             # D12 会补成一键部署
├─ test/
│   └── ColdSwitch.t.sol         # D11 写正反用例
├─ docs/
│   └── architecture.md          # 今天画的时序图放这里
└─ README.md                     # D12 补齐
```

今天至少做到：`src/` 里两个合约的**接口签名**、`docs/architecture.md` 的时序图、README 的一句话简介。合约内部可以先留 TODO，D9 再填。

---

## 五、今天怎么交

D8 没有平台任务，但要留下「做了」的证据，方便打卡：

1. `docs/architecture.md` 里贴出上面的三段时序图（Mermaid 也行）；
2. 公开仓库 `reactive-coldswitch` 建好，README 有一句话说明；
3. 打卡笔记 `notes/2026-11-23.md` 填上今天的产出和卡点。

---

## 六、自测

1. 为什么 `topic1` 能帮你只监听热钱包的转出，而不用在 `react()` 里再判断 from？
2. 如果 Guardian 合约没有 `onlyCallbackSender`，会发生什么攻击？
3. 你的项目为什么不订阅全量 Transfer，而要固定代币地址 + 热钱包地址？

<details>
<summary>答案</summary>

1. ERC-20 的 `from` 是 `indexed` 参数，会被写进 `topic1`。订阅是**精确相等**匹配，订阅时把 topic1 填成热钱包地址，网络就只把这类日志推给你的合约，事件根本不会到达，自然不用在 `react()` 里再判断。注意 `react()` 里仍建议再校验一次 topic0，防止多条订阅走同一个入口。
2. 任何人都能直接调 `onSweep` 冒充 Reactive 发来的回调，诱导 Guardian 转账。`onlyServiceProvider` 确保调用方是 Callback Proxy，`onlyCallbackSender(reactive_)` 确保请求确实来自你的 Reactive 合约，两道缺一不可（你 D4 的失败实验已经验证过第一道）。
3. 全量 Transfer 事件极其频繁，**每次 `react()` 都收费**，而且绝大部分与你无关。固定代币地址 + 热钱包地址（topic1）能把触发次数压到最小，是控制费用的核心手段，也是 D10「只在该触发时触发」的第一层保护。

</details>

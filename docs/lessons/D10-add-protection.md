# D10｜加保护（中文精讲）

> 课程原文：第 2 周 D10（11/25）｜20:00 Online Session 3 项目讨论（带你的项目方向去聊）。
> 无独立平台任务，但 D11 的任务「给项目加保护」就是今天这套东西的落地与测试。

一句话：**保护分三层——只在该触发时触发、同一件事只做一次、金额有上限。少一层，你的守护合约就可能变成攻击者提款机。**

---

## 一、三层保护分别解决什么

| 层 | 解决的问题 | ColdSwitch 的实现 |
|---|---|---|
| ① 只在该触发时触发 | 不该动的时候动手 | topic1 锁定热钱包 + `value >= 阈值` + 只认指定代币合约 |
| ② 幂等（一次事件只执行一次） | 同一事件重放导致重复转账 | `swept[txHash][logIndex]` 去重 |
| ③ 金额上限 | 一次搬空 / 反复搬空 | 单次 ≤ MAX_SINGLE，累计 ≤ MAX_TOTAL |

原文还提到一个容易被忽略的点：「价格低于某个数」「只认指定地址」这类**只在该触发时触发**的判断，要在 `react()` 里做，用 `return` 早退，不用 revert。

---

## 二、第①层：过滤链（用 return，不用 revert）

```solidity
function react(LogRecord calldata log_) external onlySystem {
    // 1. 事件类型：只认 Transfer
    if (log_.topic0 != TRANSFER_TOPIC0) return;
    // 2. 来源：只认热钱包的转出（topic1 = from）
    if (log_.topic1 != uint256(uint160(HOT_WALLET))) return;
    // 3. 金额：低于阈值渗透过
    uint256 value = abi.decode(log_.data, (uint256));
    if (value < THRESHOLD) return;
    // 4. 上限：单次不能超过
    if (value > MAX_SINGLE) return;

    _requestSweep(log_, value);
}
```

> 复习 D2：**revert 仍全额收费**。上面每一条过滤都用 `return`，因为「不感兴趣」不是错误。用 revert 只是白烧钱。

---

## 三、第②层：幂等（防重放）

Reactive 网络在正常运行时不会重复投递同一事件，但**你的回调合约必须假定它可能被重复调用**——这是防御性设计，也是 D11 测试要覆盖的。

链上做去重的常见 key：`(txHash, logIndex)`，`LogRecord` 里两个字段都有。

```solidity
mapping(bytes32 => bool) public processed;

function _requestSweep(LogRecord calldata log_, uint256 value_) internal {
    bytes32 key = keccak256(abi.encodePacked(log_.txHash, log_.logIndex));
    if (processed[key]) return;
    processed[key] = true;
    // ... requestCallbackV_1_0
}
```

回调侧 Guardian 也要有一道：`lastSweepBlock` 或 nonce，防止同一回调被重放。

> 注意 `processed` 是存**在 Reactive 合约**里的状态，会随每次 react() 增长。演示项目够用；真实项目要考虑清理策略或改用位图。

---

## 四、第③层：金额上限（单次 + 累计）

```solidity
uint256 public constant MAX_SINGLE = 100 ether;
uint256 public constant MAX_TOTAL  = 500 ether;
uint256 public sweptTotal;

function _requestSweep(LogRecord calldata log_, uint256 value_) internal {
    if (value_ > MAX_SINGLE) return;
    if (sweptTotal + value_ > MAX_TOTAL) return;  // 注意溢出检查（0.8 自带）
    sweptTotal += value_;
    // ...
}
```

累加用 Solidity 0.8 的溢出检查即可；如果要兼容老版本再加 `SafeMath`。

---

## 五、Guardian 的权限：把「能转」锁死成「只能转去冷钱包」

这是 D10 对 ColdSwitch 最关键的一条。Guardian 拿着热钱包的授权，一旦权限写松，就是永久后门。

```solidity
contract Guardian is AbstractCallback {
    address public immutable COLD_WALLET;
    IERC20 public immutable TOKEN;

    function onSweep(address reactive_, uint256 value_)
        external
        onlyServiceProvider
        onlyCallbackSender(reactive_)
    {
        // 目标写死，不接受回调参数传入地址
        TOKEN.transferFrom(HOT_WALLET, COLD_WALLET, value_);
        emit GuardianSwept(value_, block.timestamp);
    }
}
```

规则：
- **目标地址写死**为 `COLD_WALLET` immutable，绝不能从回调参数里取；
- 热钱包只 approve 给 Guardian **有限额度**，不是无限额度；
- Guardian 里**没有** `transferTo(address arbitrary)` 这种函数。

> 官方安全边界原文：钱包守护不能撤销已经发生的转账，不能保证抢在攻击者前搬走资产；只操作事先明确授权、额度受限的测试资产。**这句要原样写进 README**，评审看你是否诚实说明局限。

---

## 六、Session 3 怎么用（20:00 项目讨论）

带上三样东西去，别空手：
1. D8 画的三段时序图（30 秒讲清楚）；
2. D9 的三笔交易哈希（证明跑通了）；
3. 一个具体问题，比如「Guardian 的累计上限用 reactive 侧状态还是目标链状态？」

> 累积上限放哪：演示项目放 Reactive 侧简单；生产环境应在目标链 Guardian 侧也做一份，因为 Reactive 状态与目标链状态可能不同步——这是个值得在 Session 里问的问题。

---

## 七、自测

1. 为什么过滤条件要用 `return` 而不是 `revert`？
2. `swept[txHash][logIndex]` 去重放在 Reactive 侧够不够？Guardian 侧还要做什么？
3. 如果回调参数里带了 `to` 地址，Guardian 直接 `transferFrom(HOT, to, value)`，风险是什么？

<details>
<summary>答案</summary>

1. revert 仍全额收费（D2），而「不感兴趣的事件」是正常过滤不是错误，用 return 才省 gas。
2. 不够。Reactive 侧去重只防重复发起回调；Guardian 作为最终执行方，仍要假定回调可能被重放或直接被冒充调用，所以 `onlyServiceProvider` + `onlyCallbackSender` 两道权限 + 目标链 nonce/时间戳去重都要有。
3. 攻击者一旦能冒充或重放回调，就能把钱转到任意地址，Guardian 从「守护合约」变成「任意提款合约」。目标地址必须写死为 immutable COLD_WALLET。

</details>

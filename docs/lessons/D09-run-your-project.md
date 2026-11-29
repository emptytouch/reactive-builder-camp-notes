# D9｜跑通你的项目（中文精讲）

> 平台任务：**跑通你的项目（必做）**——结业硬条件之一，不能跳。
> 课程原文：第 2 周 D9（11/24）｜目标：只做一条源链 → 一条目标链，用最简单条件，先在测试网拿到三笔真实交易。

一句话：**别加功能，先把 ColdSwitch 的第一笔完整链路跑出来，拿到三笔能在浏览器上查到的交易。**

---

## 一、为什么必须「最小」

原文强调「宁窄不宽」，对 ColdSwitch 的具体含义是：

| 先做 | 先别做 |
|---|---|
| 一个测试代币（你自己部署） | 多个代币 / 真实主流币 |
| 一条源链 Sepolia → 一条目标链 Sepolia | 多链并行 |
| 一个固定阈值，比如 `50e18` | 动态阈值、短时累计滑窗 |
| 一笔手动 transfer 触发 | 自动监控真实巨鲸 |

你第一周 D4 已经跑通过完整三段链路，D9 本质是**把那套模板换成 ColdSwitch 自己的两个合约**。别重新发明部署流程，直接复用你踩过坑的 `cast send --create` 显式 gasLimit 写法。

---

## 二、三笔交易长什么样（要交的证据）

```
① 源链事件：热钱包 transfer(cold, 50e18) → Sepolia 浏览器
   证据：Transfer 事件的 tx hash，topic1 是热钱包地址

② Reactive 执行：react() 被调用 → Lasna 浏览器（Reactscan）
   证据：react() 那笔交易 hash，能查到 txHash/logIndex 匹配

③ 目标链回调：Guardian 转冷钱包 → Sepolia 浏览器
   证据：GuardianSwept 事件的 tx hash
```

三笔缺一不可。评审看的就是**链上能不能查到 Reactive 交易及其触发的回调**（Execution 维度）。

---

## 三、部署顺序（别乱，回调地址要互相绑定）

```
1. 部署 TestToken        → SEPOLIA，拿到 TOKEN_ADDR
2. 部署 Guardian         → SEPOLIA，构造参数填 COLD_WALLET、TOKEN_ADDR
3. 部署 ColdSwitchReactive → LASNA，构造参数填 TOKEN_ADDR、HOT_WALLET、THRESHOLD
4. Guardian.setReactive(REACTIVE_ADDR)   ← 让 onlyCallbackSender 认得你的 Reactive
5. 给 Reactive 充值       → depositTo，避免 debt>0 静默停摆
6. 给 Guardian 充值       → 目标链也要有余额才能被回调
7. 热钱包 transfer(cold, 50e18) 触发
8. 查三笔交易
```

> ⚠️ 第 4 步忘做，`onlyCallbackSender` 会把回调全挡掉，现象是「react() 跑了但目标链没动静」——这正是 D4 失败实验的原理，别在 D9 重演。

---

## 四、复用显式 gasLimit（你踩过的坑）

publicnode 的 `eth_estimateGas` 低估，Foundry 脚本部署会 OOG。D9 直接沿用你验证过的写法：

```bash
cast send --rpc-url $SEPOLIA_RPC --private-key $PRIVATE_KEY \
  --create $(forge inspect ColdSwitchReactive bytecode) \
  --gas-limit 1500000
```

把 gasLimit 写进 `foundry.toml` 或部署脚本，别每次手填。

---

## 五、触发与验证命令

```bash
# 热钱包转出一笔超过阈值的代币
cast send $TOKEN_ADDR "transfer(address,uint256)" $COLD_WALLET 50000000000000000000 \
  --rpc-url $SEPOLIA_RPC --private-key $HOT_WALLET_KEY

# 查 Guardian 是否记录了这次 sweep
cast call $GUARDIAN_ADDR "swept()(uint256)" --rpc-url $SEPOLIA_RPC

# 查 Reactive 是否欠费（返回 0 才健康）
cast call $SYSTEM_CONTRACT "debtOf(address)(uint256)" $REACTIVE_ADDR --rpc-url $LASNA_RPC | cast to-dec
```

如果你的 `debtOf` 签名和上面不同，以速查表为准——重点是**每笔交易后确认 debt = 0**。

---

## 六、今天怎么交

平台任务「跑通你的项目（必做）」通常要三笔交易哈希 + 一句话说明链路。在 `notes/d9-run-task.md` 里写：

1. 三笔交易链接（源链 / Lasna / 目标链），标明各自角色；
2. Token / Guardian / Reactive 三个合约地址；
3. 触发条件一句话：`from == 热钱包 且 value >= 50e18`；
4. debt 始终为 0 的验证结果。

> 赛道 2 不用做延迟实测，那是赛道 1 的要求（见 D13）。也别接 AI（赛道 3）。**把一条链路跑扎实就够了。**

---

## 七、自测

1. react() 明明被调用了，目标链却没有 GuardianSwept，最可能是哪一步漏了？
2. 为什么 D9 不直接订阅所有 ERC-20 的 Transfer？
3. 三笔交易里，哪一笔证明「Reactive 承担了实际功能」而不是普通跨链脚本？

<details>
<summary>答案</summary>

1. 两个高频原因：① Guardian 没调 `setReactive(reactiveAddr)`，`onlyCallbackSender` 把回调挡了；② Guardian 或 Reactive 欠费（debt>0），系统静默停摆。按「先查权限、再查余额」的顺序排查。
2. 全量 Transfer 太频繁，每次 react() 都收费，绝大多数事件与守护热钱包无关；固定代币地址 + topic1=热钱包能把触发压到最小，是费用和精度的双重考虑。
3. 第二笔（Lasna 上的 react()）。它证明条件是链上自动判断、回调由 Reactive 网络发起，而不是你用脚本定时去转钱——这是 Integration 维度看的核心。

</details>

# D13｜提交包（中文精讲）

> 平台任务：**提交包**。
> 课程原文：第 2 周 D13（11/28）｜公开仓库、合约地址、三笔交易哈希（源链 / Reactive / 目标链）、少于 3 分钟演示视频；赛道 1 附全链路延迟实测，赛道 3 说明 AI 在运行时做什么决定。

一句话：**把评审要看的每一样东西都摆到一个页面上，让他在 3 分钟视频 + 一份 README 里就能给四项打分，不用翻聊天记录找链接。**

---

## 一、提交包清单（ColdSwitch = 赛道 2）

| 项 | 你要有 | 放哪里 |
|---|---|---|
| 公开开源仓库 | `github.com/emptytouch/reactive-coldswitch`（public） | README 顶部链接 |
| 合约地址 | Token / Guardian / Reactive 三个 | README「部署地址」表 |
| 三笔交易哈希 | 源链事件 / Lasna react() / 目标链回调 | README「链路证据」表 + 浏览器链接 |
| 演示视频 | < 3 分钟 | README 嵌入 / DoraHacks 表单 |
| 源码 | src/ test/ script/ 齐全 | 仓库 |
| 安全边界 | 钱包守护的局限说明 | README（官方明文加分项） |

> 赛道 2 的提交包**不需要**延迟实测（赛道 1）和 AI 运行时决策说明（赛道 3）。别画蛇添足，也别漏掉安全边界。

---

## 二、README 的「链路证据」表（核心）

评审 Execution / Integration 就看这张表：

```markdown
## 链路证据（测试网）

| 环节 | 链 | 交易哈希 | 说明 |
|---|---|---|---|
| ① 源链事件 | Sepolia | `0x8e02…` | 热钱包转出 60 TEST，topic1 = 热钱包 |
| ② Reactive 执行 | Lasna | `0xf00a…` | react() 判断阈值通过，请求回调 |
| ③ 目标链回调 | Sepolia | `0x1b0d…` | Guardian 转 40 TEST 到冷钱包，emit GuardianSwept |

验证方式：`bash script/verify.sh` 一键复现（见 D12）。
```

每笔都附区块浏览器链接，标明角色。别只贴 hash 不说是哪一步。

---

## 三、3 分钟演示视频怎么拍

按 Demo Day 的四项标准倒推，3 分钟分配：

| 时间 | 内容 | 对应评分维度 |
|---|---|---|
| 0:00–0:30 | 一句话问题 + 三段链路图 | Usefulness |
| 0:30–1:30 | 现场触发一笔 transfer，浏览器展示三笔交易 | Execution |
| 1:30–2:15 | 展示守护逻辑：小额不触发、冒充被拒（forge test 输出） | Integration / Craft |
| 2:15–3:00 | 安全边界 + README 复现步骤 | Craft |

要点：
- **真实链上操作**，别放 PPT 截图；三笔交易要在浏览器里能查到。
- 视频< 3 分钟，提交前复核官方表单限制。
- 屏幕录制 + 旁白讲中文即可，重点是证据清晰。

---

## 四、提交前的四道自检（照着过一遍）

1. **公开性**：仓库是 public，不是 private；README 链接没写错。
2. **无敏感信息**：`.env` 不在仓库里；没有私钥、助记词、真实 API key（这是官方反复强调的红线）。
3. **可复现**：clone 到新目录，`forge test` 能过，`verify.sh` 能跑出三笔交易。
4. **Omni 合规**：`src/` 里没有 `vm` 修饰符、没有 `emit Callback`、`react()` 有 `onlySystem`、回调用 `requestCallbackV_1_0`——这是 D10/D11 反复强调的，提交前 grep 一遍。

```bash
grep -rn "emit Callback\|vm\." src/ && echo "发现旧写法，检查！" || echo "Omni 合规检查通过"
```

---

## 五、Demo Day 展示 ≠ 正式提交（别搞混）

原文反复强调三件事不同，这里再钉一次：

- **WCB 完成任务** ≠ 已在 DoraHacks 报名；
- **Demo Day 展示**（D14）≠ 已正式提交黑客松；
- **正式提交**要自己在 [DoraHacks](https://dorahacks.io/hackathon/reactive-omni-buildathon/detail) 完成，营内建议 12/05 23:59 前，官方截止 12/06 04:00。

D13 做的提交包，是给 D14 Demo Day 用、也给 DoraHacks 正式提交用——**一份材料两处用**，别做两份。

---

## 六、今天怎么交

平台任务「提交包」通常要：仓库链接 + 三笔交易哈希 + 视频链接。在 `notes/d13-submission-task.md` 里写清，并把 DoraHacks 报名截图/BUIDL 链接补进 D6 方向卡（你一直欠的那件）。

---

## 七、自测

1. 赛道 2 的提交包里，哪些是赛道 1/3 要而你不用做的？
2. 为什么「三笔交易哈希」必须标明各自是哪一环节？
3. 演示 Video 里为什么要展示 `forge test` 的拦截用例，而不只是 happy path？

<details>
<summary>答案</summary>

1. 赛道 1 要「全链路延迟实测」（三段时间戳），赛道 3 要「AI 在运行时做什么决定」。赛道 2 都不需要，重点是自动化本身跑通 + 安全边界。
2. 评审按 Execution / Integration 打分，必须确认 Reactive 真的在中间承担了功能。只给三个 hash 不标角色，评审无法判断哪笔是 react()、哪笔是回调。
3. 因为 Integration / Craft 看的是「保护是否有效、代码质量如何」。happy path 只证明能跑，拦截用例证明你做了 D10 的三层保护且可被验证，这是赛道 2「钱包守护」的核心价值。

</details>

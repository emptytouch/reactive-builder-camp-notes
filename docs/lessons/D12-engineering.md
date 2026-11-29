# D12｜工程化（中文精讲）

> 课程原文：第 2 周 D12（11/27）｜部署脚本一键可复现；README 写清安装、部署、运行、如何验证；用了 AI 就写明哪些由 AI 生成、你如何验证。
> 无独立平台任务，但这是 Demo Day 和黑客松提交的**质量分（Craft）**来源。

一句话：**让一个陌生人 clone 你的仓库，照着 README 一条命令就能复现你的三笔交易——做不到就是没工程化。**

---

## 一、为什么要一键可复现

Craft 维度原文：「代码是否清晰可读、Demo 是否能运行、**文档是否足以让他人复现**」。三笔交易跑通只是 Execution，让别人也能跑通才是 Craft。

你第一周 deploy 时踩过 publicnode gas 低估的坑，如果只把命令写在笔记里，别人复现会重新踩一遍。工程化就是把这些坑固化进脚本。

---

## 二、部署脚本一键化（Deploy.s.sol）

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "forge-std/Script.sol";
import "../src/ColdSwitchReactive.sol";
import "../src/Guardian.sol";
import "../src/interfaces/ITestToken.sol";

contract Deploy is Script {
    function run() external {
        uint256 pk = vm.envUint("PRIVATE_KEY");
        address hot  = vm.envAddress("HOT_WALLET");
        address cold = vm.envAddress("COLD_WALLET");
        uint256 threshold = vm.envUint("THRESHOLD");

        vm.startBroadcast(pk);
        TestToken token = new TestToken();
        Guardian guardian = new Guardian(address(token), cold, hot);
        ColdSwitchReactive reactive =
            new ColdSwitchReactive(address(token), hot, threshold);
        guardian.setReactive(address(reactive));
        vm.stopBroadcast();

        // 打印地址，方便抄进 README / 验证脚本
        console2.log("TOKEN:", address(token));
        console2.log("GUARDIAN:", address(guardian));
        console2.log("REACTIVE:", address(reactive));
    }
}
```

配套 `.env.example`（**只放示例，不放真实私钥**）：

```bash
SEPOLIA_RPC=https://rpc.sepolia.org
LASNA_RPC=https://lasna-rpc.rnk.dev/
PRIVATE_KEY=0xYOUR_TEST_WALLET_KEY       # 测试专用钱包
HOT_WALLET=0x...
COLD_WALLET=0x...
THRESHOLD=50000000000000000000
```

> 复习 D7 的坑：Foundry 脚本 deployment 会因 publicnode 估算偏低而 OOG。`foundry.toml` 里设 `eth_rpc_url` 用可信节点，或脚本外配合 `cast send --create --gas-limit`，把 gasLimit 固定下来。README 里要写明这一步。

---

## 三、一键验证脚本（verify.sh）

把 D9 的验证命令固化，别人跑一次就得到三笔交易：

```bash
#!/usr/bin/env bash
set -euo pipefail
set -a; source .env; set +a

echo "== 1. 触发源链转账 =="
cast send $TOKEN_ADDR "transfer(address,uint256)" $COLD_WALLET $THRESHOLD \
  --rpc-url $SEPOLIA_RPC --private-key $PRIVATE_KEY

echo "== 2. 查 Guardian 累计 =="
cast call $GUARDIAN_ADDR "sweptTotal()(uint256)" --rpc-url $SEPOLIA_RPC

echo "== 3. 查 Reactive 债务（应为 0） =="
cast call $SYSTEM_CONTRACT "debtOf(address)(uint256)" $REACTIVE_ADDR \
  --rpc-url $LASNA_RPC | cast to-dec
```

---

## 四、README 必备六节

```markdown
# Reactive ColdSwitch
一句话：热钱包异常转出时，链上自动把剩余资产切到冷钱包并告警。

## 1. 解决什么问题 / 局限
（写官方安全边界：不能撤销已发生转账，不能保证抢在攻击者前）

## 2. 三段链路图
（贴 D8 的时序图）

## 3. 安装
git clone ... && cd reactive-coldswitch && forge install && cp .env.example .env

## 4. 部署
forge script script/Deploy.s.sol --broadcast --rpc-url ...
（gasLimit 注意事项）

## 5. 运行与验证
bash script/verify.sh

## 6. AI 使用声明
哪些部分由 AI 生成、我如何验证（见下）
```

---

## 五、AI 使用声明怎么写（明文要求）

原文：「如果用了 AI 编程工具，在 README 里写明哪些部分由 AI 生成、你如何验证。」别含糊，写成清单：

```markdown
## AI 使用声明
- 使用工具：Claude Code / Codex（选你实际用的）
- AI 生成部分：
  1. Guardian.sol 的权限校验骨架（onlyServiceProvider + onlyCallbackSender）
  2. test/ColdSwitch.t.sol 的六个测试用例
  3. README 初稿
- 人工编写 / 修改：
  1. react() 的 topic1 过滤与阈值判断（AI 初稿用了 revert，已按 D2 改成 return）
  2. 部署脚本的 gasLimit 处理（来自 D7 实测踩坑）
- 验证方式：
  1. forge test -vvv，6 个用例全过
  2. Sepolia / Lasna 测试网三笔真实交易验证链路
  3. 逐行 review AI 生成的合约代码，确认无 vm 修饰符、无 emit Callback（Omni 合规）
```

> 这段写得越具体越加分。评审想看的是「你理解并校验了 AI 的输出」，不是「我用了 AI」。

---

## 六、今天怎么交

D12 没有平台任务，但要留下产出：
1. `script/Deploy.s.sol` + `script/verify.sh` 提交；
2. README 六节齐全，含 AI 声明；
3. 找一位同学（或自己开个干净目录）按 README 复现一次，确认不卡。

---

## 七、自测

1. Craft 维度看什么？为什么「三笔交易跑通」不等于 Craft 满分？
2. `.env.example` 里为什么只能放占位符？
3. AI 声明只写「代码由 AI 生成」够不够？

<details>
<summary>答案</summary>

1. Craft 看代码可读性、Demo 可运行、文档可复现。三笔交易跑通只证明你自己跑通了（Execution）；别人照 README 也能跑通，才证明文档合格。
2. 打卡笔记和仓库都是公开的，真实私钥一旦提交就等于泄露。`.env` 要进 `.gitignore`，只提交 `.env.example` 占位符。
3. 不够。官方要「哪些由 AI 生成 + 你如何验证」，必须写清具体部分和验证手段（测试、链上交易、逐行 review），空泛一句无法证明你理解了代码。

</details>

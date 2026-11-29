# D11｜写测试（中文精讲）

> 平台任务：**给项目加保护**。
> 课程原文：第 2 周 D11（11/26）｜用 Foundry 测一个正常情况、一个应该被拦下的情况。

一句话：**测试不是把 happy path 再跑一遍，而是回答「出问题时会怎样」——余额耗尽、目标链失败、有人冒充，三种都要在测试里被证明会停或会被拒。**

---

## 一、官方要求的三种失败场景

原文列得很具体，一个都别省：

| 场景 | 期望行为 | 怎么测 |
|---|---|---|
| 合约余额用完 | 自动停，不产生债务雪球 | 充值不足 → 触发 → 确认 debt 增长 / 回调不投递 |
| 目标链交易失败 | 有处理方案，不重复搬 | Guardian 的 transferFrom 因授权不足 revert → 确认不重复 sweep |
| 有人冒充调用回调 | 被两道权限挡下 | 用普通 EOA 直接调 `onSweep`，确认 revert |

再加原文明确要的：**一个正常情况**（happy path）+ **一个应该被拦下的情况**（unhappy path）。

---

## 二、测试环境选择：Foundry 本地模拟 vs 测试网

Reactive 的 `react()` 只能由系统合约 `0x8888…8888` 调，本地 Foundry 测试里没有真实 Reactive 网络。两条路：

- **路径 A（推荐，够交任务）**：用 `vm.prank(SYSTEM_ADDR)` 模拟系统调用 `react()`，验证过滤逻辑、阈值判断、去重、上限。回调权限直接用 `vm.prank` 不同地址验证。
- **路径 B**：测试网真实跑（你 D9 已经做过），作为集成证据，不是单元测试。

> 注意：`vm` 修饰符是旧的 Reactive 写法，**禁止用在合约源码里**；但在 Foundry **测试文件**里用 `vm.prank` 是标准做法，两者不冲突。别把测试里的 vm 习惯带进 `src/`。

---

## 三、测试骨架（ColdSwitch.t.sol）

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "forge-std/Test.sol";
import "../src/ColdSwitchReactive.sol";
import "../src/Guardian.sol";
import "../src/interfaces/ITestToken.sol";

contract ColdSwitchTest is Test {
    address constant SYSTEM = 0x8888888888888888888888888888888888888888;
    address HOT   = address(0xA11CE);
    address COLD  = address(0xB0B);
    address EVE   = address(0xEVE); // 冒充者

    TestToken token;
    Guardian guardian;
    ColdSwitchReactive reactive;
    uint256 constant THRESHOLD = 50 ether;
    uint256 constant TOPIC0 = 0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef;

    function setUp() public {
        vm.startPrank(HOT);
        token = new TestToken();
        guardian = new Guardian(address(token), COLD, HOT);
        reactive = new ColdSwitchReactive(address(token), HOT, THRESHOLD);
        guardian.setReactive(address(reactive));
        token.approve(address(guardian), 500 ether);
        vm.stopPrank();
    }

    function _log(uint256 topic1_, uint256 value_, uint256 txHash_, uint256 logIndex_)
        internal pure returns (LogRecord memory r)
    {
        r.topic0 = TOPIC0;
        r.topic1 = topic1_;
        r.data = abi.encode(value_);
        r.txHash = txHash_;
        r.logIndex = logIndex_;
        r.chainId = 11155111;
    }

    // ① 正常：热钱包转出 60 ether，超过阈值 → 会请求回调
    function testHotWalletLargeTransferTriggers() public {
        LogRecord memory l = _log(uint256(uint160(HOT)), 60 ether, 1, 0);
        vm.prank(SYSTEM);
        reactive.react(l);
        assertEq(reactive.sweptTotal(), 60 ether);
    }

    // ② 拦下：小额转账 → 不触发（return，不 revert）
    function testBelowThresholdIgnored() public {
        LogRecord memory l = _log(uint256(uint160(HOT)), 10 ether, 2, 0);
        vm.prank(SYSTEM);
        reactive.react(l); // 不应 revert，也不应计数
        assertEq(reactive.sweptTotal(), 0);
    }

    // ③ 拦下：不是热钱包的转出 → 不触发
    function testOtherSenderIgnored() public {
        LogRecord memory l = _log(uint256(uint160(EVE)), 60 ether, 3, 0);
        vm.prank(SYSTEM);
        reactive.react(l);
        assertEq(reactive.sweptTotal(), 0);
    }

    // ④ 幂等：同一 (txHash, logIndex) 重复 → 只算一次
    function testReplayIgnored() public {
        LogRecord memory l = _log(uint256(uint160(HOT)), 60 ether, 4, 0);
        vm.startPrank(SYSTEM);
        reactive.react(l);
        reactive.react(l);
        vm.stopPrank();
        assertEq(reactive.sweptTotal(), 60 ether);
    }

    // ⑤ 冒充回调：普通 EOA 直接调 Guardian → 被拒
    function testImpersonatedCallbackReverted() public {
        vm.prank(EVE);
        vm.expectRevert();
        guardian.onSweep(address(reactive), 60 ether);
    }

    // ⑥ 冒充 Reactive 地址：proxy 对但 sender 不对 → 被拒
    function testWrongCallbackSenderReverted() public {
        vm.prank(0x0000000000000000000000000000000000ABCDEF); // 伪造 provider
        vm.expectRevert();
        guardian.onSweep(address(reactive), 60 ether);
    }
}
```

> 上面是骨架，具体函数签名按你合约的实际接口调整。重点是**六个用例覆盖三个失败场景**，别只写 happy path。

---

## 四、跑测试

```bash
forge test -vvv
```

期望：`6 passed`。如果有 failed，按下面的表定位：

| 失败 | 大概率原因 |
|---|---|
| `testImpersonatedCallbackReverted` 没 revert | 忘了 `onlyServiceProvider` 或 `onlyCallbackSender(reactive_)` |
| `testReplayIgnored` 计数翻倍 | `processed[key]` 没写或写晚了 |
| `testOtherSenderIgnored` 计数增加 | topic1 比较漏了，或比较方式错（address vs uint256） |
| setUp 部署失败 | 构造函数参数顺序、approve 金额不足 |

---

## 五、今天怎么交

平台任务名「给项目加保护」，提交物建议：

1. `test/ColdSwitch.t.sol` 文件链接；
2. `forge test` 输出截图（显示 6 passed）；
3. 一句话说明：测了正常触发 + 五类拦截（阈值/来源/重放/冒充/错 sender）。

---

## 六、自测

1. 为什么测试里可以用 `vm.prank`，合约源码里却不能用 `vm` 修饰符？
2. 只测 happy path 为什么不达标？
3. `onlyServiceProvider` 和 `onlyCallbackSender` 分别挡住什么攻击？

<details>
<summary>答案</summary>

1. `vm.prank` 是 Foundry 测试框架的能力，用于本地模拟调用者；`vm` 修饰符是旧版 Reactive 合约写法（ReactVM 时代），在 Omni 新写法里已经被 `onlySystem` 取代。测试文件用 vm 不影响合约源码的 Omni 合规。
2. 官方明确要求「正常情况和出问题的情况都测一遍」。只测 happy path 证明不了保护和边界，评审无法判断你的合约在异常下是否安全。
3. `onlyServiceProvider` 挡住「任何人冒充 Callback Proxy 调回调」；`onlyCallbackSender(reactive_)` 挡住「别人伪造一个 provider 调你的回调，谎称是某个 Reactive 合约发的」。两道合起来才把回调来源锁死。

</details>

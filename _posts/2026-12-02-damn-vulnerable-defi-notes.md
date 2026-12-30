---
layout: post
title: Damn Vulnerable DeFi 通关笔记（前 8 关）
date: 2026-12-02 01:00:00
description: 智能合约安全靶场 Damn Vulnerable DeFi v4.1.0 前 8 关的漏洞原理、攻击步骤、关键代码与防御方法
tags: web3-security smart-contract solidity defi
categories: security
---

> 环境：Foundry forge 1.10.1 / Solc 0.8.25，仓库 damn-vulnerable-defi v4.1.0，全部在本地测试网完成。
> 每关的攻击代码都写在对应测试文件的 `CODE YOUR SOLUTION HERE` 区域（或其后附的攻击合约）中，未改动任何校验逻辑。

---

## 一、Unstoppable

### 漏洞原理

金库（ERC4626）的闪电贷函数在放贷前会校验一个内部恒等式：`convertToShares(totalSupply) == totalAssets()`，即份额折算值必须等于金库实际持有的代币余额。但 `totalAssets()` 直接取合约的代币余额，任何人都可以绕过 `deposit` 直接向金库地址转账，人为抬高余额却不铸造任何份额，恒等式随即被打破，之后所有闪电贷都会 revert，服务被永久拒绝（DoS）。

### 攻击步骤

1. 以 player 身份把手里的 10 DVT 直接 `transfer` 到金库地址（不走 deposit）。
2. 金库余额变为 1,000,010 DVT，但总份额仍是 1,000,000，恒等式不成立。
3. 监控合约再次检查闪电贷时失败，按设计自动暂停金库并交还所有权——通关条件达成。

### 关键代码要点

```solidity
// 一行就够：直接转账，而不是通过 deposit 存入
token.transfer(address(vault), INITIAL_PLAYER_TOKEN_BALANCE);
```

### 防御方法

- 不要用「实际余额 == 账面资产」这类可被外部转账打破的恒等式做关键校验。
- ERC4626 应使用内部记账变量维护 totalAssets，或对直接转入的代币做隔离处理。
- 闪电贷的可用性检查不应依赖单一可操纵的不变式，监控到异常也不应自动停摆整个金库。

---

## 二、Naive Receiver

### 漏洞原理

本关有两层漏洞叠加：其一，闪电贷池不校验借款人是谁，任何人都能以接收合约的名义发起闪电贷，而每笔贷款固定收取 1 WETH 手续费，由接收合约买单，反复调用即可把它掏空。其二，池子的 `_msgSender()` 盲目信任转发器（Forwarder）：只要请求经转发器送达，就把 calldata 末尾 20 字节当作调用者，于是可以伪造身份提走他人的存款。

### 攻击步骤

1. 构造一个 multicall 数组：前 10 项是对接收合约发起的 0 金额闪电贷，每笔让它白付 1 WETH 手续费，10 笔正好掏空它的 10 WETH，手续费记到 deployer 名下的存款里（池中存款合计变为 1010 WETH）。
2. multicall 最后一项是 `withdraw(1010 WETH, recovery)`，并在 calldata 末尾手动拼上 deployer 的地址。
3. 把整个 multicall 打包成转发器的元交易请求，用 player 私钥做 EIP-712 签名，调用 `forwarder.execute` 一次完成（player 总共只发 1 笔交易，在 2 笔上限内）。
4. 转发器把请求者的地址附加在 calldata 末尾转发给池子；执行 withdraw 时池子的 `_msgSender()` 读到末尾的 deployer 地址，误以为是 deployer 本人在提款，1010 WETH 全部转入 recovery。

### 关键代码要点

```solidity
// 掏空接收合约：重复 10 次 0 金额闪电贷
calls[i] = abi.encodeCall(pool.flashLoan, (receiver, address(weth), 0, bytes("")));
// 提款时在 calldata 后拼上要冒充的地址
calls[10] = abi.encodePacked(
    abi.encodeCall(pool.withdraw, (WETH_IN_POOL + WETH_IN_RECEIVER, payable(recovery))),
    deployer
);
```

### 防御方法

- 闪电贷的手续费不应由被动的接收方承担，或应要求借款发起者就是接收合约的所有者。
- 基于转发器的身份识别必须结合签名验证，不能仅凭 calldata 尾部字节认定调用者。
- multicall + 元交易组合时要特别警惕身份语义在多层调用间的传递错误。

---

## 三、Truster

### 漏洞原理

借贷池的闪电贷允许借款人指定任意 `target` 和任意 `data`，并由**池子自己**去调用。等于把池子的身份借给了攻击者：可以让池子调用代币合约的 `approve`，给攻击者授权池子的全部余额，之后用 `transferFrom` 直接搬空。

### 攻击步骤

1. 部署攻击合约，在其构造函数里完成全部动作（player 只需发这一笔部署交易）。
2. 在构造函数中发起一笔 0 金额闪电贷，target 设为代币合约，data 设为 `approve(攻击合约, type(uint256).max)`。
3. 池子执行该调用后，攻击合约获得了池子代币的无限授权。
4. 立即 `transferFrom(池子, recovery, 池子全部余额)`，把 1,000,000 DVT 转入 recovery。

### 关键代码要点

```solidity
bytes memory data = abi.encodeWithSignature(
    "approve(address,uint256)", address(this), type(uint256).max);
pool.flashLoan(0, address(this), address(token), data); // 池子亲手签下授权
token.transferFrom(address(pool), recovery, token.balanceOf(address(pool)));
```

### 防御方法

- 闪电贷绝不能让池子以自身身份执行借款人给定的任意调用。
- 如需回调，应只回调借款人合约本身（如 ERC3156 的 onFlashLoan），而不是任意 target。
- 对代币授权类敏感操作要与借贷逻辑严格隔离。

---

## 四、Side Entrance

### 漏洞原理

这个 ETH 借贷池的闪电贷只检查「借贷前后池子的 ETH 总余额不能减少」，却没有区分钱的归属。攻击者在回调里把借来的 ETH 以 `deposit` 形式存回池子，总余额检查顺利通过，但这笔钱同时变成了攻击者名下可提取的存款，等于同一笔钱既还了贷款又归了自己。

### 攻击步骤

1. 部署攻击合约，调用池子的 `flashLoan` 借出全部 1000 ETH。
2. 在回调 `execute()` 里把这 1000 ETH 立刻 `deposit` 回池子——池子余额恢复，闪电贷检查通过；同时攻击合约名下多了 1000 ETH 存款额度。
3. 闪电贷结束后调用 `withdraw()`，把 1000 ETH 全部提出。
4. 把攻击合约收到的 ETH 转入 recovery，池子被掏空。

### 关键代码要点

```solidity
function attack() external {
    pool.flashLoan(address(pool).balance);
    pool.withdraw();
    payable(recovery).transfer(address(this).balance);
}
function execute() external payable {           // 闪电贷回调
    pool.deposit{value: msg.value}();            // 借来的钱存回去，冒充还款
}
```

### 防御方法

- 闪电贷的还款校验应基于借款人的实际还款转账，而不是合约总余额。
- 闪电贷期间应禁止借款人调用 deposit/withdraw 等会改变内部账本的函数（重入锁 + 状态隔离）。
- 内部账本（balances）与实际余额要分开核算，不能让存款动作抵充还款。

---

## 五、The Rewarder

### 漏洞原理

分发合约用 Merkle 证明 + 位图（bitmap）防止重复领取，但位图的写入时机有缺陷：同一次 `claimRewards` 调用里，同一代币的领取标记只在代币切换时或循环结束时才统一写入，且每个批次只占一个比特位。于是把同一笔合法 claim 在一次调用里重复提交 N 次，每一笔都会通过校验并真实转账，标记却只记了一次，防重复机制形同虚设。

### 攻击步骤

1. 重新加载 DVT 和 WETH 两份分发名单（JSON），用 `keccak256(player, amount)` 逐项重算叶子，定位到 player 自己在两棵 Merkle 树中的条目（索引 188）和可领金额，并取得对应的 Merkle 证明。
2. 计算重复次数：分发合约当前余额 ÷ player 单笔可领金额（向下取整，保证最后只剩少量灰尘）。
3. 构造一个装满 N 份**完全相同** claim 的数组，一次调用 `claimRewards`，把 DVT 分发池领空。
4. 对 WETH 重复同样的操作。
5. 把领到的两种代币全部转入 recovery。

### 关键代码要点

```solidity
// 同一次调用里重复提交同一笔 claim —— 位图只在最后写一次
Claim[] memory claims = new Claim[](count);
for (uint256 i = 0; i < count; i++) {
    claims[i] = Claim({batchNumber: 0, amount: claimAmount, tokenIndex: 0, proof: proof});
}
distributor.claimRewards({inputClaims: claims, inputTokens: tokens});
```

### 防御方法

- 每笔 claim 在转账前就应单独检查并写入领取标记（checks-effects-interactions），而不是攒到最后批量写。
- 领取标记应绑定到具体的叶子（受益人 + 金额），而不是只用批次号占一个比特。
- 对批量领取接口要做同批次同代币的重复项检测。

---

## 六、Selfie

### 漏洞原理

治理合约用代币投票权决定谁能发起提案，而投票权按当前持仓快照计算。池子又提供无手续费的大额闪电贷：借入池中 150 万枚代币（占总供应 200 万的 75%）后，瞬间就拥有超过半数的投票权，可以任意发起治理提案；提案里藏一个调用池子 `emergencyExit` 的动作，等 2 天延迟期一过就执行，把池子全部代币转走，而此时贷款早已归还。

### 攻击步骤

1. 部署攻击合约，调用池子的闪电贷借出全部 1,500,000 DVT。
2. 在回调 `onFlashLoan` 里：先把借来的代币投票权委托给攻击合约自己（`delegate`），使自己的投票权超过总供应的一半。
3. 接着调用治理合约 `queueAction`，排入一个目标为池子、数据为 `emergencyExit(recovery)` 的提案，记下 actionId。
4. 给池子授权并归还闪电贷（回调返回魔术值），攻击合约表面上两手空空。
5. 用 `vm.warp` 快进 2 天（治理延迟），调用 `executeAction(actionId)`：治理合约以自己的身份调用池子的 emergencyExit，1,500,000 DVT 全部转入 recovery。

### 关键代码要点

```solidity
token.delegate(address(this));  // 借来的代币 = 借来的投票权
actionId = governance.queueAction(
    address(pool), 0, abi.encodeWithSignature("emergencyExit(address)", recovery));
token.approve(address(pool), amount);  // 归还闪电贷
```

### 防御方法

- 治理投票权应基于闪电贷无法影响的历史快照（如提案前若干区块的持仓），并要求投票权在提案前已持有一定时间。
- 对 emergencyExit 这类高危函数应使用多签或更长的延时 + 独立守护，而不是普通代币治理直达。
- 闪电贷合约应避免让借入资产在同一笔交易内产生治理效力。

---

## 七、Compromised

### 漏洞原理

NFT 交易所的价格来自一个「可信预言机」：3 个可信数据源报价取中位数。题目给出的服务器响应泄露了两串编码文本，解码后正是其中 2 个数据源的私钥。掌握 3 个源中的 2 个，就能任意操纵中位数价格——先把价格砸到 0 免费买入，再拉到交易所的全部余额卖出，一进一出掏空交易所。这是典型的密钥泄露 + 预言机操纵组合漏洞。

### 攻击步骤

1. 把泄露文本先做 hex 解码、再做 base64 解码，得到两个私钥（`0x7d15…3744`、`0x68bd…4159`），推导地址确认正是数据源 `sources[0]` 和 `sources[1]`。
2. 用这两个源调用 `oracle.postPrice("DVNFT", 0)`，中位数价格被砸到 0。
3. player 用 0.1 ETH 调用 `exchange.buyOne()`：价格为 0，付款被全额退回，等于免费拿到一枚 NFT。
4. 再用两个源把价格改回 999 ETH（恰好等于交易所全部余额，也是初始价格）。
5. player 授权并调用 `sellOne` 把 NFT 卖回交易所，收走 999 ETH，随后把 999 ETH 转入 recovery；最终预言机价格恢复为 999 ETH，满足全部校验。

### 关键代码要点

```solidity
// 两把泄露私钥 = 两个可信源 = 中位数控制权
vm.prank(source1); oracle.postPrice("DVNFT", 0);
vm.prank(source2); oracle.postPrice("DVNFT", 0);
uint256 id = exchange.buyOne{value: PLAYER_INITIAL_ETH_BALANCE}(); // 免费买入
// 拉价后卖回
vm.prank(source1); oracle.postPrice("DVNFT", EXCHANGE_INITIAL_ETH_BALANCE);
vm.prank(source2); oracle.postPrice("DVNFT", EXCHANGE_INITIAL_ETH_BALANCE);
exchange.sellOne(id);
```

### 防御方法

- 私钥绝不能出现在任何日志、响应或前端代码中；泄露后要第一时间轮换并吊销其角色权限。
- 预言机应使用更多独立数据源并对价格变动设熔断（如单次变动幅度上限、时间加权均价）。
- 交易所应对「价格为 0 或异常跳变」做硬性校验，异常时暂停交易而不是照常成交。

---

## 八、Puppet

### 漏洞原理

借贷池用 Uniswap V1 池子的**现货价格**（池中 ETH 余额 ÷ 代币余额）作为价格预言机来计算抵押要求，而那个池子只有 10 ETH / 10 DVT 的深度。攻击者把手里的 1000 DVT 一次性砸进池子，价格瞬间跌到原来的万分之一左右，借 100,000 DVT 所需的 ETH 抵押从 200,000 ETH 跌到约 20 ETH，用手头资金就能把整个借贷池搬空。这是经典的现货价格预言机操纵。

### 攻击步骤

1. 本关要求 player 只能发一笔交易，所以全部动作必须塞进攻击合约的构造函数里；为解决「给攻击合约授权代币」本身也要一笔交易的问题，先在链下用 player 私钥对攻击合约的**预定地址**（用 nonce 推算）签一份 EIP-2612 permit（签名不上链、不算交易）。
2. 部署攻击合约（附带 player 的 25 ETH），构造函数中先调用代币的 `permit` 落实授权，再 `transferFrom` 把 player 的 1000 DVT 拉进攻击合约。
3. 把 1000 DVT 全部卖进 Uniswap V1 池子：池子变为约 1010 DVT / 0.099 ETH，DVT 现货价暴跌约 99.99%，同时换回约 9.9 ETH。
4. 立即以攻击合约的全部 ETH（约 34.9 ETH）调用借贷池 `borrow(100000 DVT, recovery)`：按被操纵的价格计算，抵押只需约 19.6 ETH，100,000 DVT 直接打入 recovery。

### 关键代码要点

```solidity
// 构造函数内一气呵成：permit 拉币 -> 砸盘 -> 低价借空
token.permit(msg.sender, address(this), 1000e18, deadline, v, r, s);
token.transferFrom(msg.sender, address(this), 1000e18);
uniswapExchange.tokenToEthSwapInput(1000e18, 1, block.timestamp + 1 hours);
lendingPool.borrow{value: address(this).balance}(100_000e18, recovery);
```

### 防御方法

- 绝不能用小深度 DEX 的现货价格作借贷预言机；应使用 TWAP 时间加权均价或 Chainlink 等外部预言机。
- 抵押率计算要对价格异常波动设保护（如价格偏离历史均值过大时拒绝借贷）。
- 提高池子深度门槛、设置单笔借贷上限，也能抬高操纵成本、降低损失面。

# 霍俊飞 · hbaiwan

> 区块链工程在读（2024–2028）｜智能合约安全 · 鸿蒙应用开发

- 🎯 求职意向：智能合约开发 / Web3 后端开发
- 📍 期望城市：杭州 / 苏州 / 南京（可远程）
- 📫 Hbai_wan@qq.com
- 🧪 竞赛：金盾信安杯 网络安全竞赛 省级三等奖（2024）

## 项目

### [TokenVesting](https://github.com/hbaiwan/token-vesting-contract) — ERC20 线性归属合约
Solidity · Hardhat 3 · OpenZeppelin · SafeERC20

- 老板为员工创建归属计划：cliff（悬崖期）后按时间线性解锁，可多次领取，累计不超过已解锁数量
- CEI 防重入、自定义错误、immutable 代币地址、完整参数校验
- **15 项 Hardhat 测试全部通过**：悬崖期边界、线性比例、领取上限、越权、重复创建

### [FundMe-Contract](https://github.com/hbaiwan/FundMe-Contract) — 去中心化众筹合约
Solidity · Hardhat 3 · Chainlink · Sepolia

- Chainlink ETH/USD 预言机校验 5 USD 最低捐赠额；30 天时间锁：锁定期内可退款，到期后仅 Owner 可提取
- withdraw 严格 CEI、owner 与 immutable 锁定、自定义 error 降低 Gas
- 用 `evm_increaseTime` 做时间旅行测试，模拟黑客账户验证越权拦截；已部署 Sepolia

### [The_Yellow_Rever](https://github.com/hbaiwan/The_Yellow_Rever) — 黄河文化数字档案（河南段）
HarmonyOS · ArkTS · distributedKVStore

- 多 Tab 鸿蒙应用：7 处遗址 + 12 件文物，三维筛选与关键词检索，内容全量离线
- 分布式 KV 同步收藏与笔记，用 `updatedAt` 做「最新时间戳优先」冲突处理，同步状态可视化
- 解决中文输入法组词被打断、Tabs 布局塌陷等实际工程问题

## 技能栈

`Solidity` `Hardhat 3` `Ethers.js v6` `OpenZeppelin` `Chainlink` `CEI / 重入防护`
`ArkTS` `HarmonyOS` `分布式 KV 同步` `HAR / HAP`
`Java` `MySQL` `Linux` `Git` `WSL`

## 现在在做什么

- 补合约安全基础：重入、越权、整数与时间边界；下一步接 Foundry fuzz / invariant 测试
- 把两个合约项目的测试接上 GitHub Actions，保证每次 push 都能跑绿

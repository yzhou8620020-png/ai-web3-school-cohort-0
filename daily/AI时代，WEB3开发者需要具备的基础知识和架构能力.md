5.18讲座

​**​适合对象​**​：Web3开发者、AI工具使用者、技术PM / DevRel / Builder  
​​
AI工具链如何改变开发流程，Web3开发者需要补齐哪些架构能力，以及如何把这些能力转化为后续PoW和Hackathon项目准备  
​---

# 常见误区
Q1：有了AI，要不要学习基础知识？
A：肯定要，人基础知识和能力不足会无法判断AI给的是否有价值。
AI没有降低系统复杂度，它只是加速了代码堆砌，理解底层逻辑变得前所未有得重要

- 人设计方案，评估方案合理性，验收代码执行结果
- AI协助人设计方案，细化方案，按照方案执行，自测验证【AI如何能够高质量执行，本质上是AI能够进行自我验证】
- AI多Agent编码框架：自动化构建并测试整体代码
---
Q2：web3和web2是完全不同的世界吗？
A：web3是更严格的工程系统，和web2不完全独立

- 对分布式系统、一致性与安全性提出更严格要求
- 大部分web3项目中web2能力占比不低
- 基础架构逻辑依然相通
---
Q3：“安全”可以后续考虑吗
A：由于web3直接和资金交互的特性，安全属于设计的核心要求
如果安全没做好，上线即结束
安全要贯穿整个项目的生命周期



# 简单支付系统设计

## 最简单的web2支付服务模型
尽量屏蔽支付行业的专有名词和流程，简化模型
Bank Transfer Payment Model
![[5.18-01.png]]

- 用户 -> 1 购物 -> xxx电商平台
- xxx电商平台 -> 2 创建支付单 -> 支付服务 (tc)
- 支付服务 (tc) -> 3 获取支付单信息 -> Bank Institution
- Bank Institution -> 5 callback (收到支付信息) -> 支付服务 (tc)
- 支付服务 (tc) -> 6 支付成功callback -> xxx电商平台
- xxx电商平台 -> 7 订单状态流转
- 用户 -> 4 支付法币 -> 银行转账信息 -> 展示

请求流：支付是怎么完成的？  
- 总共3个对象：电商平台、支付服务、bank institution。

资金流：钱是怎么流转的？  
- 最早在用户的银行账户中，然后到“支付服务tc”控制的银行账户中，然后定期清结算资金给到xxx电商平台。

安全检查点：系统中有哪些重点场景需要安全考量？  
- 服务之间：相互notify的认证、apiKey。
- 用户支付：支付密码、mfa等信息的使用和验证。
- 潜在的：服务之间的信任、人和服务的信任（资源篡改、fake authentication等）。

钱包概念引入 
- 用户的钱表面上是自己控制，实质上是“bank institution”控制。
- 用户的钱只是bank institution里的一项记账数据，alice有20 USD，bob有10 USD。
## 引入web3资金的收付

“支付服务tc 版本升级，想扩展稳定币支付的业务”  
需要有哪些改动？Web3能力是怎么引入的？

请求流：支付是怎么完成的？
- bank institution替换成了web3 block chain。

资金流：钱是怎么流转的？
- 最早在用户自己的web3 account中，然后到“支付服务tc”控制的deposit account中，然后定期清结算资金，最终给到电商平台的web3 account。

Web3 Block Chain的定位
1. 另一个形式的bank institution
2. 各种链、各种Layer1、Layer2，可以简单理解为各个不同的bank institution。

- web3用户 -> 2 支付USDC
- 支付服务 (tc) -> 1 对每个order计算deposit account开始到用户
- Web3 order 支付信息 (deposit account) -> 交易记录在链上 -> Web3 Block Chain
- Web3 Block Chain -> 3 pull 方式同步数据 -> 链上数据监听服务 (tc)
- 链上数据监听服务 (tc) -> 4 收到资金 (检测到存在向deposit account的转账) -> 支付服务 (tc)

- Web3 Block Chain -> 1 分布式账本 2 无法主动访问外部服务

## web3 block chain的信任

- 数据不可篡改
- 逻辑即代码，公开透明（合约->类比 python interpreter）
- 不同的共识协议——信任模型
	- POW,POS,DPOS,POH等等
- 本质
	- 执行smart contract代码把旧状态转换为新状态的计算引擎
	- 透过用户的私钥签名进行校验

## 钱包本质

钱包在web3中扮演**身份与资产管理**的双重角色，是用户主权的具象化体现
- 私钥管理：对资产的绝对控制权
- 签名能力：与区块链交互的唯一合法身份
- 核心价值：往web3世界的唯一凭证

左侧流程（Web3用户支付）
- web3用户
- 使用 -> Wallet App
- Wallet App -> 产出 -> signatures
- signatures -> 交易签名（意图证明）
- signatures -> 消息签名（意图/身份证明）
- Wallet App -> 管理 -> private key（ecdsa/eddsa/...）
- web3用户 -> 2 支付USDC -> Web3 order 支付信息（deposit account）

右侧流程（支付服务处理）
- 支付服务（tc） -> 1 对每个order计算deposit account并给到用户 -> Web3 order 支付信息（deposit account）
- Web3 order 支付信息（deposit account） -> 交易记录在链上 -> Web3 Block Chain
- Web3 Block Chain -> 3 pull方式同步数据 -> 链上数据监听服务（tc）
- 链上数据监听服务（tc） -> 4 收到资金（检测到存在向deposit account的转账） -> 支付服务（tc）


## 钱包类型

钱包：解决用户如何控制自己的资产。 private key保密，一串随机数，和消息结合，通过算法在不泄露private key的基础上产出签名进行交易。【b站：lindell】

| 实现原理分类             | 多签钱包实现                   | 托管方式分类（eoa/ca都可以） |
| ------------------ | ------------------------ | ----------------- |
| eoa钱包（私钥钱包）->      | ->MPC多签（gg18/20/…）【推荐研究】 | 自托管钱包             |
| 合约钱包（safe等）->      | ->合约多签（safe等）【比如公司管资产】   | 全托管钱包             |
| AA钱包（账户抽象）（不成熟用的少） |                          | 混合托管钱包            |
合约钱包：链上一个程序，能够达到合约的效果
其他类型钱包：硬件钱包，隐私钱包（railgun），分层钱包（btc/toB）

## 钱包安全

嵌入式安全思维与风险防控
一定要了解钱包原理、使用场景等等所有知识
- 私钥泄露key leakage
	- 资产丢失不可逆，私钥是一切
- 签名欺骗phishing
	- 伪造交易意图，诱导用户签署恶意交易
- 权限滥用approve

## web3交易

流程：构造-签名-广播

关键参数：
	gas：gas count；gas price让交易更快上链（多少钱给矿工）
	nonce：保证交易顺序，确保交易不会重复提交
	 calldata：evm（python）的解析器，让交易多样

![[5.18-02.png]]
交易监听逻辑【没听】
	

交易模拟simulate
- 原因：在提交交易前验证执行结果，避免不必要的资产损耗
- 风险防控

web3 server侧钱包安全
- 权限拆分：用多签方案，资金量进一步拆分等等
- 完善的web2安全流程+风控+web3规则
- 完善的交易可视化和模拟
# AI时代变与不变

变化：
- 学习效率变高
- coding更快
- agent自动化能力较强

不变：
- 系统复杂度。架构的严谨性依然是核心
- 错误成本。web3安全风险还是自己负责
- 安全边界

人的价值：
- <span style="color:rgb(253, 8, 8)">AI放大开发者的架构思维和工程素养</span>，但并<span style="color:rgb(253, 8, 8)">不是取代人类判断</span>
- 写代码变得廉价，<span style="color:rgb(253, 8, 8)">对系统全貌的洞察力与全局掌控力</span>会变得前所未有的重要
- 未来核心竞争力在于深度掌握系统底层逻辑，驾驭AI


# 架构师能力模型

- 基础能力
- 架构能力
- debug能力

如果你看不懂AI的执行结果：
✔️让AI教你，学习原理，判断AI的结果是否可靠
❌用自己看不懂的方案交付项目，迟早翻车


学习路径：通过想做的岗位要求，交给AI，让它安排学习


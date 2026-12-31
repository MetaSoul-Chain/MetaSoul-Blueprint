# 太初链 MetaSoul · 技术蓝图

**Technical Blueprint**

太初链如何组织节点，又怎样记录一条声明？本仓库从家核的职责讲到全网轮值和分片。总索引保留 00–14 的原始编号，直接链接到每份文稿。

This index connects all fifteen design chapters across the Blueprint and Protocol repositories. It follows a heartbeat through the network and identifies what a receipt can establish.

## 总索引

### [区块链技术蓝图 · v0.15](./design-index.md)

*Design index and open questions*

按编号浏览全部 15 章、撤回的方案和未决问题。

## 网络结构与轮值

### [00 · 家核的角色](./00-home-core.md)

*The home core*

重新界定家庭接入与算力竞争的关系。

### [01 · 链模型](./01-chain-model.md)

*Chain model*

核心、边缘与图书馆节点各承担哪些工作？

### [02 · 心跳双包与全链路记录](./02-dual-heartbeats.md)

*Paired heartbeats*

用两次到达的时间差估计带宽，并列出测量边界。

### [03 · 全网随机轮值](./03-node-rotation.md)

*Node rotation*

怎样让末端节点也有参与验证的机会？

### [04 · 父权重与轮值优先](./04-parent-weight.md)

*Rotation priority*

权重在哪些条件下增加或清零？

### [05 · 可达性与女巫约束](./05-reachability.md)

*Reachability and Sybil resistance*

区分网络连通、实际测速和身份独立性。

### [06 · 种子与局部配对](./06-local-pairing.md)

*Local pairing*

讨论如何在节点本地确定配对关系。

## 回执、结算与分片

### [07 · 心跳包结构](https://github.com/MetaSoul-Chain/MetaSoul-Protocol/blob/main/07-heartbeat-packets.md)

*Heartbeat packets*

逐跳签收的字段与数据格式。

### [08 · 源头继承与正式块结算](https://github.com/MetaSoul-Chain/MetaSoul-Protocol/blob/main/08-block-settlement.md)

*Succession and settlement*

源头中断后如何继续记录和结算？

### [09 · 图书馆节点竞争](./09-resource-scoring.md)

*Resource scoring*

比较带宽、存储、内存与计算资源的评分方法。

### [10 · 图书馆分片](./10-library-shards.md)

*Sharding*

容量限制、延迟选择和接入条件。

## 交易与身份

### [11 · 声明与原生转账](https://github.com/MetaSoul-Chain/MetaSoul-Protocol/blob/main/11-statements-and-transfers.md)

*Statements and native transfers*

声明和转账分别能证明什么？

### [12 · 正式引用与交易边界](https://github.com/MetaSoul-Chain/MetaSoul-Protocol/blob/main/12-citation-and-delivery.md)

*Citation and delivery*

区分引用凭据、支付和履约。

### [13 · 载荷扩散与缓存](https://github.com/MetaSoul-Chain/MetaSoul-Protocol/blob/main/13-payload-distribution.md)

*Payload distribution*

节点何时承接或淘汰数据？

### [14 · 主权认证与身份隐私](https://github.com/MetaSoul-Chain/MetaSoul-Protocol/blob/main/14-sovereignty-and-privacy.md)

*Sovereignty and privacy*

区分资格签发、密钥控制以及链上的可见信息。

## 阅读说明

文中的容量、时序和验收样例服从各章的设计假设。请结合总索引的未决表阅读，实际运行结果有待验证。

---

[太初链 · MetaSoul Chain](https://github.com/MetaSoul-Chain)　[愿景与设计哲学](https://github.com/MetaSoul-Chain/MetaSoul-Foundation) · [论文](https://github.com/MetaSoul-Chain/MetaSoul-Papers) · [协议规范与数据结构](https://github.com/MetaSoul-Chain/MetaSoul-Protocol) · [研究与开放问题](https://github.com/MetaSoul-Chain/MetaSoul-Research)

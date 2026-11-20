•以前缀 151.242.136.0/24 的 BGP 路由为例，找到：

  - 所有起源设备

  - 在全球公网的所有 origin AS

  - 在起源站点内的所有 BGP community

  - 向任意一个 EBGP peer 的宣告状态（给出带有 hostname 的命令和输出即可）

  - 起源站点没有向 AS4229 宣告这个前缀的原因




•从 Kentik 的 Protect > Mitigations 页面（链接见本页幻灯片脚注）中挑一条 method 为某 bhrr 的 mitigation, 找出攻击开始的时间，找出触发 mitigation 的 policy 的 condition

•从企业微信群 “GCSC&Monitor Operation&GNOC” 的聊天记录中挑一个自己能抓出来的“跑高”，找出对“跑高”产生突出贡献的突发流量/增量的特征（哪个 dimension 的哪个值），思考如果要实施流量工程调整的思路（只思考即可，可以不写出思路）


•解答企业微信群 “Zenlayer-CID126716 Sakura Link Limited 售后支持群” 中 2026-08-23 00:56 的客户需求——找到全路径策略的相关逻辑


•从企业微信群 “GCSC&Monitor Operation&GNOC” 的聊天记录中挑一个自己能抓出来且要实施流量工程调整的“跑高”，写出配置命令。
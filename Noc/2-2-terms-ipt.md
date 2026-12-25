


# cm

https://zenlayer.atlassian.net/wiki/x/IwBtQwM

## 缩写

| 命令                 | 操作                             | 使用场景      |
| ------------------ | ------------------------------ | --------- |
| `community delete` | 删除匹配的 Community，保留其他 Community | 清理内部标记    |
| `community set`    | 替换原有 Community 集合              | 设置对端识别的标记 |
| `community add`    | 保留原有 Community，追加新标记           | 增加调度信息    |
| 不配置操作              | 保留原有属性，受其他出口规则影响               | 无须修改      |


|缩写|英文全称|中文含义|配置示例|
|---|---|---|---|
|`cm`|Community|BGP 团体属性|`cm_932`|
|`rp`|Routing Policy / Route Policy|路由策略|`rp_TO-ALI-UNICOM`|
|`rf`|Route Filter|路由前缀过滤器|`rf_TO-ALI-UNICOM-APC-PRE3`|
|`pl`|Prefix List|前缀列表|`pl_CUSTOMER`|
|`as`|AS Path|AS 路径匹配规则（视命名而定）|`as_CUSTOMER`|

这些前缀属于企业内部的配置命名规范，Juniper 并未强制要求。

以你的截图为例：

```
set policy-options policy-statement rp_TO-ALI-UNICOM term ADV-BGP from community cm_932
```

- `rp_TO-ALI-UNICOM`：向 ALI-UNICOM 宣告的路由策略。
- `ADV-BGP`：负责宣告 BGP 路由的策略条目（Advertise BGP）。
- `cm_932`：用于匹配路由携带的 Community 的命名对象。

**三者的关系：RP 是策略，CM 和 RF 是策略可以调用的匹配对象。**


|状态|含义|
|---|---|
|Policy Accept|本地出口策略允许宣告|
|Advertised|本地已经向 BGP 邻居通告该路由|
|Received / Accepted|对端收到并通过其进口策略|
|Best / Active|对端将该路由选为最优路径|
## 策略
### 1. ADV-BLACKHOLE — 黑洞路由放行

```
term ADV-BLACKHOLE from community cm_BLACKHOLE
term ADV-BLACKHOLE from route-filter 0.0.0.0/0 prefix-length-range /32-/32
term ADV-BLACKHOLE then community set cm_ALI-BLACKHOLE
term ADV-BLACKHOLE then accept
```

|条件／动作|含义|
|---|---|
|`community cm_BLACKHOLE`|携带内部黑洞标记|
|`/32-/32`|仅允许单个 IPv4 主机地址|
|`community set`|将 Community 替换为对端使用的黑洞标记|
|`accept`|允许向对端宣告|

**应用场景：DDoS RTBH 远程触发黑洞。**

例如受到攻击的 `1.2.3.4/32`，通过向上游宣告携带黑洞 Community 的路由，请求上游丢弃攻击流量。

这里也解释了为什么普通公网路由通常限制到 `/24`，黑洞路由却可以宣告 `/32`。

---

### 2. TEMP — 临时特殊放行（截图红框）

```
term TEMP from protocol bgp
term TEMP from community cm_932
term TEMP from route-filter 0.0.0.0/32 exact
term TEMP from route-filter 165.84.245.0/24 exact
term TEMP then origin igp
term TEMP then community delete cm_WILD-STDCM
term TEMP then accept
```

匹配逻辑为：

```
protocol = BGP
AND
community 匹配 cm_932
AND
(
    prefix = 0.0.0.0/32
    OR
    prefix = 165.84.245.0/24
)
```

|动作|含义|
|---|---|
|`origin igp`|将 BGP ORIGIN 属性设置为 IGP（i）|
|`community delete cm_WILD-STDCM`|删除匹配该定义的 Community|
|`accept`|允许宣告，结束匹配|

注意，`0.0.0.0/32` 与默认路由 `0.0.0.0/0` 完全不同。

#### 为什么需要 TEMP？

以 `165.84.245.0/24` 为例，它本身已经符合后面的 `ADV-BGP` 常规放行条件。

单独放在前面，可以使其跳过以下策略：

- `REJ-UNICOM-CM`
- `REJ-2981`
- `APC-PRE3-CT-RF`
- `APC-PRE3-CT-CM`

因此可能用于临时解除拒绝宣告、取消 Prepend 或特殊流量调度。

但它仍然受到前面 `REJ-INV-RT` 的限制。具体配置目的需要结合变更记录确认。

---

### 3. APC-PRE3-CT-RF — 基于前缀的降优先级宣告

```
term APC-PRE3-CT-RF from community cm_932
term APC-PRE3-CT-RF from route-filter-list rf_TO-ALI-UNICOM-APC-PRE3
term APC-PRE3-CT-RF then origin igp
term APC-PRE3-CT-RF then community delete cm_WILD-STDCM
term APC-PRE3-CT-RF then as-path-prepend "62610 62610 62610"
term APC-PRE3-CT-RF then accept
```

|字段|推测含义|
|---|---|
|`APC`|AS Path Control|
|`PRE3`|Prepend 3 次|
|`RF`|Route Filter|
|`62610`|手动追加的 ASN|

匹配指定前缀列表后，额外增加三次 ASN。

假设正常 EBGP 宣告的 AS_PATH 如下。

|宣告方式|AS_PATH|
|---|---|
|正常宣告|`62610 209612`|
|Prepend 3 次|`62610 62610 62610 62610 209612`|

**业务目的：降低该方向路由被外部网络优选的概率，调度入方向流量。**

路由依然允许宣告，其他属性和对端策略也会影响最终选路。

---

### 4. APC-PRE3-CT-CM — 基于 Community 的降优先级宣告

```
term APC-PRE3-CT-CM from community cm_TO-ALI-UNICOM-APC-PRE3
term APC-PRE3-CT-CM then origin igp
term APC-PRE3-CT-CM then community delete cm_WILD-STDCM
term APC-PRE3-CT-CM then as-path-prepend "62610 62610 62610"
term APC-PRE3-CT-CM then accept
```

与上一条的区别在于匹配方式。

|对比|APC-PRE3-CT-RF|APC-PRE3-CT-CM|
|---|---|---|
|匹配依据|前缀列表 + `cm_932`|特定 Community|
|控制对象|指定 IP 段|携带指定标记的路由|
|Prepend|3 次|3 次|
|最终动作|Accept|Accept|
|调度方式|基于前缀控制|基于路由属性控制|

如果两个条件同时满足，优先命中 RF，**不会叠加成 Prepend 6 次**。

---

### 5. ADV-STATIC — 常规静态路由宣告

```
term ADV-STATIC from protocol static
term ADV-STATIC from tag 991
term ADV-STATIC from tag 993
term ADV-STATIC from tag 995
term ADV-STATIC from tag 932
term ADV-STATIC from route-filter 0.0.0.0/0 prefix-length-range /0-/24
term ADV-STATIC then origin igp
term ADV-STATIC then community delete cm_WILD-STDCM
term ADV-STATIC then accept
```

必须满足以下三个条件。

|条件|要求|
|---|---|
|路由来源|Static|
|Route Tag|991、993、995、932 中任意一个|
|前缀长度|`/0` 至 `/24`|

例如，假设均未命中前面的 Term。

|Prefix|Protocol|Tag|是否匹配该 Term|
|---|---|---|---|
|`1.1.1.0/24`|Static|932|🟢|
|`1.1.0.0/16`|Static|991|🟢|
|`1.1.1.0/25`|Static|932|🔴|
|`1.1.1.0/24`|Static|902|🔴|
|`1.1.1.0/24`|BGP|932|🔴|

这与你之前查到的静态路由 `tag 902` 属于同一种控制机制。不同 Tag 可以决定静态路由能够向哪些方向宣告。

---

### 6. ADV-BGP — 常规 BGP 路由宣告

```
term ADV-BGP from protocol bgp
term ADV-BGP from community cm_932
term ADV-BGP from route-filter 0.0.0.0/0 prefix-length-range /0-/24
term ADV-BGP then origin igp
term ADV-BGP then community delete cm_WILD-STDCM
term ADV-BGP then accept
```

|条件|要求|
|---|---|
|路由来源|BGP|
|Community|匹配 `cm_932`|
|前缀长度|`/0` 至 `/24`|
|AS-Path Prepend|无额外 Prepend|

这是该策略中常规 BGP 路由的放行入口。

### 3 种显式 Reject 状态

|Term|匹配方式|作用|
|---|---|---|
|`REJ-INV-RT`|`from policy rp_INV-RT`|调用子策略识别无效路由|
|`REJ-UNICOM-CM`|`from community cm_BLACK-LIST-UNICOM`|根据 Community 禁止向联通宣告|
|`REJ-2981`|`from route-filter-list 2981_REJ`|根据指定前缀列表拒绝宣告|

其中第一条比较特殊。

```
term REJ-INV-RT from policy rp_INV-RT
term REJ-INV-RT then reject
```

Junos 调用子策略作为匹配条件时：

|子策略执行结果|返回值|主策略执行结果|
|---|---|---|
|`accept`|True|命中 `REJ-INV-RT`，执行 Reject|
|`reject`|False|未命中，继续下一条 Term|

因此子策略内部的 Accept 也可能导致主策略最终 Reject。[Juniper Networks](https://www.juniper.net/documentation/us/en/software/junos/routing-policy/topics/concept/policy-configuring-subroutines-in-routing-policy-match-conditions.html?utm_source=chatgpt.com)

具体哪些路由属于无效路由，需要进一步查看 `rp_INV-RT` 的定义，不能仅凭名称判断是否包含 RPKI、IRR 等检查。


# rpki


https://rpki-validator.ripe.net/ui/?prefix=155.254.100.0%2F24&asns=979&include=

https://zenlayer.atlassian.net/wiki/x/D4AkRQM

## Multi-Origin AS

原理：RPKI 验证是基于 ROA（Route Origin Authorization）进行的，而不是限制一个前缀只能对应一个 Origin ASN。一个前缀可以签发多个 ROA，并且这些 ROA 可以关联不同的 Origin ASN，以支持 Multi-Origin（多源广播）场景。

RPKI 的验证结果分为三种：

Valid：前缀存在至少一个 ROA，且实际路由的 Origin ASN 与其中任意一个 ROA 匹配。  
Unknown（NotFound）：该前缀不存在任何 ROA。  
Invalid：前缀存在 ROA，但实际路由的 Origin ASN 与所有 ROA 均不匹配。

因此，在 Multi-Origin 场景下，只要为同一前缀分别签发多个不同 Origin ASN 的 ROA，并且实际路由的 Origin ASN 能匹配其中任意一个 ROA，则该路由的 RPKI 验证结果仍为 Valid，不会因为存在多个 Origin ASN 而导致验证失败。


| ASN                                     | 公司全称                 | 注册地       | 网络名称或关联品牌                                                                                                                                                      |
| --------------------------------------- | -------------------- | --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [AS401984](https://bgp.he.net/AS401984) | Tomorin Network, LLC | 🇺🇸 美国   | Tomorin Network ([bgp.he.net](https://bgp.he.net/AS401984?utm_source=chatgpt.com "AS401984 Tomorin Network, LLC"))                                             |
| [AS979](https://bgp.he.net/AS979)       | NetLab Global        | 🇺🇸 美国   | NETLAB-SDN，SDN Premium Network ([2ip.io](https://2ip.io/as/979/?utm_source=chatgpt.com "Information about ASN979"))                                            |
| [AS153517](https://bgp.he.net/AS153517) | Ju Link Tech Limited | 🇭🇰 中国香港 | JLTL-AS-AP，RFCHost ([Ju Link Tech Limited, HK](https://theipapi.com/asn/153517?utm_source=chatgpt.com "TheIpAPI.com: IP Address API - AS153517 - JLTL-AS-AP")) |

# 公有，私有cm

standard community 的格式是 ASN:xxx, 按我们公司现有配置标准，对于公有 ASN 则允许 A 传 B 传 C, 私有 ASN A 传 B 后 B 不传 C, 唯一的例外是 65535 这个私有 ASN (well-known community)

私有的就是大家可以自行分配、重用，不需要在权威机构注册

这个是私有/保留 ASN, 在这种网站上查没有意义，因为它不专属于任何一个确定的组织，在世界上有无数个 65535

## 公有 ASN 和私有 ASN

ASN（Autonomous System Number，自治系统编号）和 IP 地址一样，也有公有、私有之分。

|对比维度|公有 ASN（Public ASN）|私有 ASN（Private ASN）|
|---|---|---|
|唯一性|全球唯一|不同网络可以重复使用|
|获取方式|通过 APNIC、RIPE NCC、ARIN 等机构申请分配|自行配置，无须申请|
|使用范围|公网 Internet|企业内部、数据中心、实验环境|
|公网 AS_PATH|可以传播|对外进入全球互联网前应移除|
|示例|AS21859、AS4134、AS2914|AS64512、AS65000、AS65534|
|类比|公网 IP|私网 IP，如 `192.168.0.0/16`|

## ASN 数值范围

|类型|16-bit ASN|32-bit ASN 新增范围|
|---|---|---|
|公有 ASN 可分配区间（另有特殊保留值）|1–64495|65552–4199999999|
|文档及教学专用|64496–64511|65536–65551|
|**私有 ASN**|**64512–65534**|**4200000000–4294967294**|
|保留 ASN|0、65535|4294967295|

依据 RFC 6996、RFC 7300 及 IANA 的分配规范。

日常工作中优先记住 **64512–65534**。


![[IMG-20261224162139602.png]]

# ript定位

https://zenlayer.atlassian.net/wiki/x/UQDOQQM




#  线路供应商

| **键** | **英文全写**             | **值**               | **示例**  |
| ----- | -------------------- | ------------------- | ------- |
| xc    | Cross Connect Vendor | Cross connect 供应商简称 | xc(EQ)  |
| ll    | Localloop Vendor     | Localloop 供应商简称     | ll(EQ)  |
| pl    | Private Line Vendor  | 长距专线供应商简称           | pl(NTT) |
# IRR, RPKI, RIPE

|维度|RPKI|IRR|RIPE NCC|
|---|---|---|---|
|英文全称|Resource Public Key Infrastructure|Internet Routing Registry|Réseaux IP Européens Network Coordination Centre|
|中文|资源公钥基础设施|互联网路由注册库|欧洲 IP 网络协调中心|
|本质|路由资源认证体系|路由信息注册数据库体系|区域互联网注册管理机构（RIR）|
|核心作用|验证某个 AS 是否有权起源某个 IP 前缀|登记前缀、起源 AS 及路由策略|管理 IP、ASN，提供 IRR 和 RPKI 等服务|
|核心对象|ROA、VRP|Route Object、AS-SET|IP 地址、ASN 等互联网号码资源|
|验证方式|数字证书与密码学签名|数据库登记信息及维护权限|资源分配与注册管理|
|BGP 应用|路由起源验证|生成路由过滤策略|提供注册、认证及查询服务|

![[IMG-20261221112422812.png]]
## IRR

![[IMG-20261221111733252.png]]


常见问题：

- Route Object 缺失。
- Origin AS 登记错误。
- 运营商未使用该 IRR 数据源。
- AS-SET 未包含对应客户 ASN。
- IRR 已更新，但运营商尚未刷新 Prefix Filter。


## rpki

| 缩写   | 英文全称                               | 中文            |
| ---- | ---------------------------------- | ------------- |
| RPKI | Resource Public Key Infrastructure | 资源公钥基础设施      |
| ROA  | Route Origin Authorization         | 路由起源授权        |
| ROV  | Route Origin Validation            | 路由起源验证        |
| VRP  | Validated ROA Payload              | 经验证的 ROA 有效载荷 |
| RTR  | RPKI to Router Protocol            | RPKI 到路由器协议   |

| 状态       | 含义            | 运营商常见处理      |
| -------- | ------------- | ------------ |
| Valid    | 至少存在一条匹配的有效授权 | 继续接受其他策略检查   |
| Invalid  | 存在覆盖授权，但均不匹配  | 拒绝路由         |
| NotFound | 不存在覆盖授权       | 通常继续接受其他策略检查 |
###  ROA 的三个核心字段

假设 IP 资源持有者创建以下 ROA。

|字段|值|含义|
|---|---|---|
|Prefix|`151.242.136.0/23`|授权覆盖的地址范围|
|Origin ASN|`AS21859`|允许起源该前缀的 AS|
|Max Length|`/24`|允许宣告的最长前缀长度|

意味着 AS21859 可以宣告该 `/23` 以及其包含的 `/24`，但该 ROA 不授权 `/25`。



## ripe

| RIR      | 英文全称                                                   | 管辖区域         |
| -------- | ------------------------------------------------------ | ------------ |
| RIPE NCC | Réseaux IP Européens Network Coordination Centre       | 欧洲、中东、部分中亚   |
| APNIC    | Asia Pacific Network Information Centre                | 亚太           |
| ARIN     | American Registry for Internet Numbers                 | 北美等          |
| LACNIC   | Latin America and Caribbean Network Information Centre | 拉丁美洲、部分加勒比地区 |
| AFRINIC  | African Network Information Centre                     | 非洲           |


![[IMG-20261221112217676.png]]



### RIPE 相关平台

| 平台                                                        | 功能                          |
| --------------------------------------------------------- | --------------------------- |
| [RIPE Database](https://apps.db.ripe.net/db-web-ui/query) | 查询 IP、ASN、Route Object 注册信息 |
| [RIPEstat](https://stat.ripe.net/)                        | 查询公网路由、AS_PATH、RPKI、历史变化    |
| [RIPE RIS](https://ris.ripe.net/)                         | 收集全球多个观测点的 BGP 路由           |
| [RIPE Atlas](https://atlas.ripe.net/)                     | 分布式 Ping、Traceroute 等网络测量   |
| [RADb](https://www.radb.net/)                             | 查询 IRR 注册信息                 |
| [HE BGP Toolkit](https://bgp.he.net/)                     | 查询实际 BGP 宣告及 AS 关系          |


#  common
## flap//jitter

- Flap 线路频繁中断抖动（注意：Flap只的是线路中断的抖动，不是Jitter这个单词，Jitter更多指代延时抖动，如果是延时有变化一律选择Latency Increase）

## RFO->RCA

在网络运维、云计算及 IT 服务管理（ITIL）中，**RCA** 和 **RFO** 的全称及含义如下：

 1. RCA

- **英文全称**：**Root Cause Analysis**
- **中文含义**：**根本原因分析**
- **说明**：偏向于“为什么会发生”以及“如何避免再次发生”（Why & How to prevent）。通常是一份深入、正式且系统化的技术复盘报告，包含故障详细时间线、深层技术归因、解决措施以及长期的预防改善方案（Corrective / Preventive Actions）。
 2. RFO

- **英文全称**：**Reason For Outage**
- **中文含义**：**故障原因 / 宕机原因说明**
- **说明**：偏向于“发生了什么”（What happened）。通常用于在故障恢复后向客户或相关方快速通报故障发生的时间、影响范围及直接原因，内容相对简洁明确，重点在于说明造成中断的具体原因。



# 供应商 //运营商

##  src

- [Internet service provider - Wikipedia](https://en.wikipedia.org/wiki/Internet_service_provider)
- [Tier 1 network - Wikipedia](https://en.wikipedia.org/wiki/Tier_1_network)
- https://www.techtarget.com/news/carrier-network/871695/
- https://www.reddit.com/r/networking/comments/a3ql3h/carrier_vs_network_service_provider_terminology/

##  是否付费，区别

主要是我们为了好听，管廉价线路叫标准线路，管普通线路叫优质线路

嗯嗯，我们说是不是供应商主要强调的是是否有商务关系，运营商只是描述业务不代表商务关系。付费的才是供应商，免费 PNI 不叫“供应商”

| role               | Responsibilities                |
| ------------------ | ------------------------------- |
| carrier            | physical links, fiber           |
| provider           | config, resell                  |
| supplier/vendor供应商 | hardware, equipment, e.g. SW, R |

## carrier->provider

isp, provider
carrier

carriers own the underlying infrastructure like fiber in the street or copper to an end user. Network service providers or even internet service providers sell service on top of this infrastructure. To what extent is usually where you want to ask questions. For example someone could easily lease dark fiber from a carrier and run their own optical network and everything on top of it or they could own as little as possible and just have an IP router selling a blend of transit. Depends what you need and what matters but there’s value to buying services from the company that owns the solution end to end

Carriers are the party who own the carriage service, e.g. they own the fibre cabling which carries the data. Service providers use carriage services and place their logical configuration on top of it.

In OSI terms, carrier handles layer 1 and Service Provider handles layers 2-3, of course many service providers also own their infrastructure.

### vendor, supplier

|场景|**Vendor** 的常见中文|含义与例子|
|---|---|---|
|网络硬件|设备厂商、原厂|提供交换机、路由器、光传输设备等，例如 Cisco、Juniper、Arista、Huawei、Nokia。|
|软件与系统|软件厂商、软件供应商|提供操作系统、虚拟化平台或 SDN 控制器等软件，例如 Microsoft、Red Hat、VMware、Oracle。**ISV**（Independent Software Vendor）指独立软件供应商。|
|网络运维与技术支持|厂商、原厂|**Open a vendor case**（向厂商开技术支持工单）、**wait for the vendor to release a patch**（等厂商发布补丁）。|
|商业与采购|供应商、销售商|指向企业提供商品、方案或服务的外部机构。**Vendor Management**（供应商管理）、**Approved Vendor List，AVL**（合格供应商名单）。|


|词汇|常见中文|常见侧重点|示例|
|---|---|---|---|
|**Vendor**|供应商、厂商、销售商|强调向客户销售产品、软件、方案或服务的一方，既可以是原厂，也可以是经销商。|Cisco is our network equipment vendor.（思科是我们的网络设备供应商。）|
|**Supplier**|供应商、供货商|强调供应关系，常见于原材料、零部件或制造服务等供应链场景，也可以指成品或服务供应商。|TSMC is one of Apple’s chip suppliers.（台积电是苹果的芯片供应商之一。）|

在采购语境里，**Vendor** 和 **Supplier** 经常都译为「供应商」。在 NOC 语境里，**vendor case** 通常译为「厂商技术支持工单」。
## 历史

垄断->去中心化(BGP)

xxxNET

The original [Internet backbone](https://en.wikipedia.org/wiki/Internet_backbone "Internet backbone") was the [ARPANET](https://en.wikipedia.org/wiki/ARPANET "ARPANET"), which provided the routing between most participating networks. The development of the British [JANET](https://en.wikipedia.org/wiki/JANET "JANET") (1984) and U.S. [NSFNET](https://en.wikipedia.org/wiki/National_Science_Foundation_Network "National Science Foundation Network") (1985) infrastructure programs to serve their nations' higher education communities, regardless of discipline,[[7]](https://en.wikipedia.org/wiki/Tier_1_network#cite_note-internetsociety.org-7) resulted in the [NSFNet](https://en.wikipedia.org/wiki/National_Science_Foundation_Network "National Science Foundation Network") backbone by 1989. The Internet could be defined as the collection of all networks connected and able to interchange [Internet Protocol](https://en.wikipedia.org/wiki/Internet_Protocol "Internet Protocol") datagrams with this backbone. Such was the weight of the NSFNET program and its funding ($200 million from 1986 to 1995)—and the quality of the protocols themselves—that by 1990, when the ARPANET itself was finally decommissioned, TCP/IP had supplanted or marginalized most other wide-area computer network protocols worldwide.

When the Internet was opened to the commercial markets, multiple for-profit Internet backbone and access providers emerged. The network routing architecture then became **decentralized** and this meant a need for **exterior routing protocols**: in particular, the [Border Gateway Protocol](https://en.wikipedia.org/wiki/Border_Gateway_Protocol "Border Gateway Protocol") emerged. New Tier 1 ISPs and their peering agreements supplanted the government-sponsored NSFNet, that program being officially terminated on April 30, 1995.[[7]](https://en.wikipedia.org/wiki/Tier_1_network#cite_note-internetsociety.org-7) The NSFnet-supplied regional networks then sought to buy national-scale Internet connectivity from these now-numerous private long-haul networks.
## T1/2/3


A Tier 1 network is an Internet Protocol (IP) network that can reach every other network on the Internet solely via settlement-free interconnection (also known as **settlement-free peering**).[1][2] In other words, tier 1 networks can exchange traffic with other Tier 1 networks without paying any fees for the exchange of traffic in either direction.[3]

Common definitions of Tier 2 and Tier 3 networks:

- [Tier 2 network](https://en.wikipedia.org/wiki/Tier_2_network "Tier 2 network"): A network that peers for no charge with some networks, but still purchases IP transit or pays for peering to reach at least some portion of the Internet.
- Tier 3 network: A network that solely purchases transit/peering from other networks to participate in the Internet.
## Tier1

- lumen, orange, zayo, verizon
- GTT, NTT, AT&T, Tata
- pccw


![[IMG-20261216142834747.png]]

## near Tier1

This is a list of networks that are often considered and close to the status of Tier 1, because they can reach the majority (50+%) of the internet via settlement-free peering with their global rings. However, routes to one or more Tier 1 are missing or paid. Therefore, they are technically [Tier 2](https://en.wikipedia.org/wiki/Tier_2_network "Tier 2 network"), though practically something in between.

- CT,  CU, cogent
- vodefone
![[IMG-20261216142925219.png]]


## 英国为例

###  移动接入 &IP backbone 关系图
![[IMG-20261216152206843.png]]


### 涉及的as列表

英国总图涉及 **12 个 ASN**，含 EE 原来的 **AS12576**。

|所在分支|ASN|网络名称 / 常见备注|图中角色|
|---|---|---|---|
|EE / BT|**AS12576**|EE / Everything Everywhere|EE 原移动及固网接入 AS，大部分用户流量已迁至 AS2856|
|EE / BT|**AS2856**|BT UK / BT-UK-AS|BT 英国接入网，承载迁入的 EE 流量|
|EE / BT|**AS5400**|BT / European Backbone|BT 欧洲骨干|
|EE / BT|**AS1299**|Arelion / TWELVE99 / 原 Telia Carrier|AS5400 的外部上游|
|EE / BT|**AS3356**|Level 3 / LEVEL3|AS5400 的外部上游|
|O2|**AS29180**|O2 Online / O2-ONLINE-AS|Telefónica UK 的 ASN，上游是 AS35228|
|O2|**AS35228**|O2 Broadband / O2BROADBAND|O2 UK 对外互联的主要 ASN|
|O2 上游|**AS5089**|Virgin Media / NTL|AS35228 的直接上游|
|O2 上游|**AS12956**|Telxius / Telefónica Global Solutions|AS35228 的直接上游|
|O2 上游|**AS3257**|GTT / GTT-BACKBONE / 原 Tinet|AS35228 的直接上游|
|O2 间接上游|**AS6830**|Liberty Global / AS-AORTA（AS-SET）|Virgin Media AS5089 的上层骨干|
|Vodafone|**AS1273**|Vodafone Global Network / CW / 原 Cable & Wireless Worldwide|Vodafone 集团的全球 IP 骨干|
### 英国Tier1 BB少的原因

BT = British Telecom（英国电信）。你在 BGP 资料里看到的 AS2856 和 AS5400，登记的公司名称是 British Telecommunications Limited（英国电信有限公司），隶属于 BT Group plc（英国电信集团）。

美国是商业互联网接入的先行者，澳大利亚和英国也很早就有本土 ISP。 英国相对瑞典慢的是**家庭全光纤的普及**。在 ISP 商业化和网络互联上，英国早在 1990 年代初就已经起步。 [NSF - U.S. National Science Foundation](https://www.nsf.gov/impacts/internet?trk=article-ssr-frontend-pulse_little-text-block\&utm_source=chatgpt.com)

| 国家 | 早期 ISP 时间线 |
|---|---|
| 美国 | ARPANET 和 NSFNET 为早期互联网奠定基础。1989 年，波士顿地区的 The World 已开始向公众销售拨号互联网接入。 [NSF - U.S. National Science Foundation](https://www.nsf.gov/impacts/internet?trk=article-ssr-frontend-pulse_little-text-block\&utm_source=chatgpt.com) |
| 澳大利亚 | 1989 年，学术网 AARNet 经夏威夷接入互联网，同年也出现了 Pegasus 等早期接入服务。澳大利亚统计局采用商业 ISP 的口径，将 1992 年开业的 connect.com.au 列为首家。 [AARNet](https://www.aarnet.edu.au/history?utm_source=chatgpt.com) |
| 英国 | 学术网 JANET 在 1984 年建立，Demon Internet 在 1992 年开始提供商业互联网接入。1994 年，英国几家网络运营方创立了伦敦互联网交换中心 LINX。 [pmc.ncbi.nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC1114843/?utm_source=chatgpt.com) |

英国的强项和短板发生在不同层。 **LINX 最初解决的是英国 ISP 之间的流量有时要绕道美国交换的问题。接上本地交换点后，双方可以在伦敦直接做 peering，同时降低跨大西洋带宽成本和时延**。 家庭宽带则有另一条升级路径。英国曾大量利用 FTTC，把光纤铺到街边机柜，最后一段继续用铜线。按同一欧洲调查口径，2025 年年中英国 FTTP 覆盖率为 78.2%，瑞典为 85.6%。Ofcom 的 2026 年报告显示，英国全光纤已覆盖 84% 的住宅。 [LINX](https://www.linx.net/about/history-of-linx/?utm_source=chatgpt.com)


英国运营商一直在发展国际骨干。BT 在 2005 年收购了 Infonet，Vodafone 在 2012 年收购了 Cable & Wireless Worldwide，后者的骨干就是今天的 AS1273。 这些投资能扩大国际覆盖和企业业务。要成为严格意义上的 Tier 1，还得靠免结算对等互联（settlement-free peering）获得全球可达性。 [sec.gov](https://www.sec.gov/Archives/edgar/data/1096512/000119312505037304/d8k.htm?utm_source=chatgpt.com)

| 为什么未必追求 Tier 1 | 具体到英国 |
|---|---|
| 免结算 peering 要对方同意 | 即使建了跨洲骨干，也要让对方觉得交换流量有足够价值。拿瑞典的 Arelion AS1299 举例，它会看互联地点、容量和双向流量比例，达到公开条件也只代表符合申请标准。 [arelion.com](https://www.arelion.com/dam/jcr%3A58bcf8cb-7cd2-4108-a5d9-e65bc2a01bb5/Arelion%20%20Peering%20Policy%20Clean%20%2812.22.pdf?utm_source=chatgpt.com#page=1) |
| 保留上游可能更划算 | BT 可以在伦敦和其他城市直接交换大量流量，把其余目的地交给上游。它的 AS5400 公开列出 Arelion AS1299 和 Level 3 AS3356 为上游。对运营商来说，如果扩大自营骨干和增加互联点的成本，高于能省下的 transit 费用和新增业务收入，继续买 transit 就有商业理由。BT 的具体合同价格并未在这些资料中披露。 [www.bt.net](https://www.bt.net/peering-information.html?utm_source=chatgpt.com) |
| 政府优先解决覆盖和韧性 | 英国的 Project Gigabit 补贴商业部署难以覆盖的地区。国际连接方面，政府更关注海缆安全和故障时的替代路径。英国议会答复列出了 45 条国际海缆，以及穿过英吉利海峡隧道的高容量光纤链路。 [GOV.UK](https://www.gov.uk/guidance/project-gigabit-uk-gigabit-programme?utm_source=chatgpt.com) |

用 BT 和 Arelion 对照最直观。BT 可以在 LINX 跟英国本地网络直接互联，同时向 Arelion 买全球可达性。对 BT，问题是再自建多少、能省多少、能多卖多少。对英国，问题是国际线路断一条时，还有多少可用路径。 这两个目标都可以在保留上游的情况下实现。 [www.bt.net](https://www.bt.net/peering-information.html?utm_source=chatgpt.com)


## Sweden

是的。瑞典的**国内宽带覆盖**和**国际网络互联**都比较强。欧盟 2026 年《数字十年》报告显示，按 2025 年数据，瑞典的光纤到户（FTTP）覆盖率为 **85.6%**，高于欧盟平均的 **74.1%**，5G 覆盖率也高于欧盟平均。农村地区仍有覆盖差距。 [EUR-Lex](https://eur-lex.europa.eu/legal-content/ES/TXT/?qid=1790221359055&uri=CELEX%3A52026DC0288&utm_source=chatgpt.com)

|网络层面|瑞典的例子|承担的角色|
|---|---|---|
|物理光纤（Dark Fibre）|**Stokab**|斯德哥尔摩市政府旗下公司，铺设、维护并以同等条件出租暗光纤。运营商可以租用同一张城域光纤网里的不同纤芯，各自装设备、交付服务。 [stokab.se](https://stokab.se/en/stokab/about-us/stokab-in-brief?utm_source=chatgpt.com)|
|网络互联（IXP）|**Netnod**|在斯德哥尔摩运营互联网交换点，让接入的网络建立 BGP peering、直接交换流量。其斯德哥尔摩 IX 在两个独立站点部署了冗余交换网络。 [Netnod Tech Centre](https://tech.netnod.se/internet-exchange?utm_source=chatgpt.com)|
|国际骨干（IP Transit）|**Arelion AS1299**，原 **Telia Carrier**|全球 Tier 1 骨干，也是前面查到的 **BT AS5400 的上游**之一。你在旧 BGP 资料里看到的 **Telia Carrier / AS1299**，就是现在的 Arelion。 [Arelion](https://www.arelion.com/our-network?utm_source=chatgpt.com)|
|通信设备（Vendor）|**Ericsson 爱立信**|总部在斯德哥尔摩，为运营商提供通信设备、软件和服务。 [Ericsson](https://www.ericsson.com/en/about-us/company-facts?utm_source=chatgpt.com)|

斯德哥尔摩的例子刚好能串起前面的术语。**运营商可以向 Stokab 租光纤、在 Netnod 跟其他网络做 peering，再向 Arelion 采购 IP Transit 来获得全球路由。** 这三笔业务分别解决本地线路、直接互联和全球可达性。 [stokab.se](https://stokab.se/en/stokab/about-us/what-we-do/mission?utm_source=chatgpt.com)




## 权限开通总结

| 大类  | 平台             | 账号         | 权限(入职文档)    | 实习群内         |
| --- | -------------- | ---------- | ----------- | ------------ |
| 日常  | oss            |            |             |              |
|     | 句子             |            |             |              |
|     | sf             |            |             |              |
|     | bops           |            | bss工作号      |              |
| 专线  | zen router     |            | Ming Chen   |              |
|     | sdn jumpserver | 邮箱+密码      |             |              |
|     | zenlink（弃用）    |            | Justin Chen |              |
| 监控  | grafana, g2    |            |             |              |
|     | grafana, bmc   |            |             | Hailong Zhao |
|     | aiop           |            | leo xue     |              |
|     | smartMonitor夜莺 |            | remus rui   |              |
| 辅助  | kentik         |            |             |              |
|     | console        |            |             |              |
|     | smokeping      |            |             |              |
|     | lax jumpserver | 账号+密码。不带邮箱 |             |              |


## ska, tka, tam
在 Zenlayer 内部业务与客户服务体系中，这三个缩写的含义如下：


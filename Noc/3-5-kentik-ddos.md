
# 攻击类型分布



![[IMG-20261225160242857.png]]
#  ddos

## ref

| 文档标题          | 链接                                                                                                                                                      |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Kentik DDOS保护 | https://zenlayer.atlassian.net/wiki/spaces/GSC/pages/12598837445/Kentik+DDOS?atlOrigin=eyJpIjoiOWE5MGM5NTU0YjJhNGU2MThjMjc0NmZjYzUzOGJiZTIiLCJwIjoiYyJ9 |
| Ddos交付规范和流程   | https://zenlayer.atlassian.net/wiki/spaces/CPA/pages/11329536270/Ddos?atlOrigin=eyJpIjoiZjA2ODM3NWMxYjFjNDYxODkzMWI3YjRkOGIzNzRhMWUiLCJwIjoiYyJ9        |

## 场景


9732: 我们于12/3日13:58左右被攻击。帮忙看一下具体被攻击的IP及异常流量
Hong Kong Netforce Limited

## 黑洞ip/BHRR服务器IP

AS 21859：

as21859-ap1.bhrr.c3edge.io  162.128.72.34

as21859-na1.bhrr.c3edge.io  107.151.222.194

AS 4229：

lax3-1.as4229.bhrr.c3edge.io  129.227.160.10


## 上下文：句子

![[IMG-20261208153308208.png]]


## policy threshold

### 不同的阈值策略：低

之前有值班加过一次2G的，后面客户有需求改部分为500M，所以这俩阈值分别对应了两个策略
有攻击的时候会触发到这俩策略，封堵按照阈值较低的为准
客户需求吧，因为频繁受到攻击，可能就想着直接把阈值干到低一点，他们的业务可能就200M正常流量，500M就属于不正常了
所以干脆就在500M的时候就把流量干掉，避免到触发2G这种阈值后，对业务产生影响

![[IMG-20261208154119334.png]]

### 超出阈值定义125%

Conditions：判断条件，单IP流量阈值流量大于30G，并且这个流量要在它常规阈值Baseline的25%以上。
例：目前单IP常规流量是30G，不会直接封堵，要达到30+30*0.25=42G，才会被Kentik封堵。

Frequency：触发频率以及解封动作，10分钟内触发一次，60分钟解封。

Actions：执行动作，达到条件后通知

##  客户可能问的问题

### ddos defense/alerting：查看最近被攻击告警的ip

Alert Policy 是策略，Alert Policy 会先生成具体的 Alert 告警，然后 Alert 告警会触发对应的 Mitigation 动作。我都能查到而且一致因为这是个自动化流程，会先后经历这两个子流程


192.152.144.26/32

- ddos defense: last 24h
- view more -> alerting
- 修改时间
- 其他用法
	- 最右侧：view alert details

![[IMG-20261208155511599.png]]

![[IMG-20261208162953015.png]]

![[IMG-20261208155421363.png]]


### mitigation 找到某一时刻被攻击的ip段


是否勾选src/control的policy/manual

是的，source 是指这个 mitigation 因何被触发，control 是指这个 mitigation 被触发后的 mitigation 动作是如何被维持的


![[IMG-20261208161056277.png]]



### 补充：explorer 整段数据，查询所有被扫段攻击的ip

![[IMG-20261208155829956.png]]


- data src: hkg
- dimension: dest ip/cidr
- filter: dest ip/cidr 156.59.5.52<font color="#ff0000">/24</font>

![[IMG-20261208160408225.png]]

- **图表时间** `2026-12-03 21:30`
- **7 天前同一时点的历史总流量** **16.60 Gbits/s**
- **图中列出的目的 IP 及流量**（按流量从高到低）
    - `156.59.5.146/32` — **2.06 Gbits/s**
    - `156.59.5.133/32` — 1.87 Gbits/s
    - `156.59.5.135/32` — 1.81 Gbits/s
    - `156.59.5.169/32` — 1.69 Gbits/s
    - `156.59.5.132/32` — 1.64 Gbits/s
    - `156.59.5.151/32` — 1.60 Gbits/s
    - `156.59.5.154/32` — 1.53 Gbits/s
    - `156.59.5.130/32` — 1.52 Gbits/s


    
###  alerting//mitigation链接，区别

Alert Policy 是策略，Alert Policy 会先生成具体的 Alert 告警，然后 Alert 告警会触发对应的 Mitigation 动作。我都能查到而且一致因为这是个自动化流程，会先后经历这两个子流程

这个页面是 Alert Policy  
https://portal.kentik.com/v4/alerting/policies?type=ddos  
  
这个页面是 Mitigation  
https://portal.kentik.com/v4/protect/mitigations

![[IMG-20261208171347108.png]]


![[IMG-20261208171329178.png]]


| 功能                | 回答的问题                | 在 Kentik 里看什么                                                                                                                                                                      |
| ----------------- | -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Alerting 告警**   | 哪个 IP 的流量异常？命中了哪个阈值？ | 在 **Alert Policies** 看检测条件、Warning／Major 等阈值，以及各级别绑定的通知或缓解动作。 ([kb.kentik.com](https://kb.kentik.com/docs/alerting?utm_source=chatgpt.com "Alerting"))                             |
| **Mitigation 缓解** | 对哪些流量做了什么？动作还在生效吗？   | 在 **Mitigations** 看实际启动的动作、执行平台和状态，例如 RTBH 黑洞、FlowSpec 过滤或第三方清洗。 ([kb.kentik.com](https://kb.kentik.com/v1/docs/mitigation-overview?utm_source=chatgpt.com "Mitigation Overview")) |

![[IMG-20261208172627709.png]]

![[IMG-20261208172438363.png]]

mitigation：major，warning都有，可以自定义
### NMS

**NMS = Network Monitoring System，网络监控系统。** 在 Kentik 的 **Alert Policies** 页面里，NMS 是一种告警策略类型，主要监控**设备和接口的状态与指标**，例如路由器 CPU、接口 Up/Down、链路利用率。 [kb.kentik.com](https://kb.kentik.com/v1/docs/nms-interfaces?utm_source=chatgpt.com)

| 类型                                       | 主要看什么                                         | 告警举例                                                                                                                 |
| ---------------------------------------- | --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **NMS**                                  | 设备、接口是否正常                                     | CR 的上联口 Down，或接口利用率超过 90%。 [kb.kentik.com](https://kb.kentik.com/v1/docs/nms-interfaces?utm_source=chatgpt.com)      |
| **Traffic**                              | 流量大小和分布是否异常                                   | 某客户前缀的入站流量超过设定阈值。 [kb.kentik.com](https://kb.kentik.com/docs/alerting?utm_source=chatgpt.com)                        |
| <font color="#ff0000">**Protect**</font> | 流量是否符合<font color="#ff0000"> DDoS</font> 检测条件 | 某目标 IP 的 UDP 流量命中攻击检测规则，可按配置触发缓解。 [kb.kentik.com](https://kb.kentik.com/v1/docs/ddos-defense?utm_source=chatgpt.com) |

截图里勾选的是 **Protect**，所以当前列表筛选的是 **DDoS 防护告警策略**。要查接口 Down 或链路利用率的策略，取消 **Protect**，勾选 **NMS**。

###  Mitigation Type

> 我们没有专门的牵引清洗，要么是路由黑洞，要么是通过 flowspec 在流量转发路由器上实现直接清洗（不牵引去专门的清洗设备）


这几个是 Kentik 的 **Mitigation Type（缓解类型）**。**FlowSpec 和 RTBH 由支持相应功能的路由器执行，A10、Cloudflare 和 Radware 则是 Kentik 可通过 API 联动的第三方防护平台。** [kb.kentik.com](https://kb.kentik.com/v1/docs/configuring-third-party-mitigations?utm_source=chatgpt.com)

|截图选项|怎么处理流量|典型场景|
|---|---|---|
|**FlowSpec**|通过 BGP 下发匹配规则。路由器按目的 IP、协议、端口等条件，对命中的流量丢弃或限速。|攻击特征明确，例如只过滤打向某个 IP 的特定 UDP 端口。 [kb.kentik.com](https://kb.kentik.com/docs/configuring-flowspec?utm_source=chatgpt.com)|
|**RTBH**|**Remotely Triggered Black Hole**，远程触发黑洞。执行黑洞的路由器丢弃发往目标 IP 或前缀的全部流量。|紧急保护共享链路和其他客户，可以接受目标 IP 暂时失去入站可达性。 [kb.kentik.com](https://kb.kentik.com/docs/configuring-rtbh?utm_source=chatgpt.com)|
|**A10 TPS**|**Thunder Threat Protection System**。Kentik 联动 A10 防护设备，由设备执行 DDoS 过滤，流量如何经过设备取决于部署。|网络中已部署 A10，想过滤攻击流量并保留正常业务。 [a10networks.com](https://www.a10networks.com/wp-content/uploads/A10-DG-16136-EN.pdf?utm_source=chatgpt.com#page=5)|
|**Cloudflare Magic Transit**|云端清洗。以 **On Demand** 为例，Kentik 可触发 Cloudflare 宣告受保护前缀，将入站流量牵引到 Cloudflare，清洗后再回注。|已接入 Magic Transit，需要在流量到达本地网络前做清洗。 [Cloudflare Magic Transit docs](https://developers.cloudflare.com/magic-transit/partners/kentik/?utm_source=chatgpt.com)|
|**Radware**|这里对应 **Radware DefensePro**。Kentik 触发后，由 DefensePro 按对应受保护对象的策略执行 DDoS 防护。|网络中已部署 Radware，需要联动现有设备处理攻击。 [kb.kentik.com](https://kb.kentik.com/docs/third-party-method-settings?utm_source=chatgpt.com)|

结合前面的**牵引**，可以记住一条路径：**Kentik 触发 → Cloudflare 接管入站路径 → 清洗 → 干净流量回注**。FlowSpec 则可以由路由器直接在原路径上过滤。 [Cloudflare Magic Transit docs](https://developers.cloudflare.com/magic-transit/partners/kentik/?utm_source=chatgpt.com)



## DDoS类型

### DDoS 是什么

**DDoS（Distributed Denial of Service）**，即**分布式拒绝服务攻击**。来自多个来源的攻击流量或请求，会耗尽目标的链路带宽、设备处理能力或应用资源，导致正常访问变慢、超时或中断。流量可能来自被控制的设备，也可能来自被滥用的第三方服务器。

### 三类 DDoS 攻击

![[IMG-20261225160427922.png]]


| 类型                                       | 常见层级  | 主要耗尽的资源              | 优先观察指标                                        | 典型攻击                                          |
| ---------------------------------------- | ----- | -------------------- | --------------------------------------------- | --------------------------------------------- |
| **流量型（Volumetric）**                      | L3／L4 | 入口链路带宽               | **<font color="#ff0000">bps</font>**、接口利用率、丢包 | UDP Flood、ICMP Flood、DNS／NTP 反射放大             |
| **协议层／状态耗尽型（Protocol／State Exhaustion）** | L3／L4 | 包处理能力、半连接队列、会话表      | **pps、CPS**、半连接数、会话表利用率、设备 CPU                | SYN Flood、ACK／RST Flood、IP 分片重组资源耗尽           |
| **应用层（Application Layer）**               | L7    | 应用连接、工作线程、CPU、数据库连接池 | **RPS／QPS**、并发连接数、响应时间、错误率                    | HTTP GET／POST Flood、Slowloris、DNS Query Flood |

同一种攻击可能同时消耗多种资源。例如，UDP Flood 可以打满上联，也可能让下游设备先达到包处理上限。**值班时按最先出现的瓶颈判断。**

|攻击|核心机制|
|---|---|
|**UDP／ICMP Flood**|大量数据包占用链路带宽，或使设备来不及处理。|
|**DNS／NTP 反射放大**|第三方服务器把**响应**发往受害者。反射指响应被送往受害者，放大指响应的数据量比触发它的请求更大。|
|**SYN Flood**|大量 TCP 握手停留在未完成状态，使半连接队列或会话表承压。|
|**ACK／RST Flood**|大量 TCP 包增加设备逐包检查、查询会话状态的负担。|
|**IP 分片重组资源耗尽**|大量或异常的 IP 分片占用重组缓存和处理资源。|
|**HTTP GET／POST Flood**|大量 HTTP 请求压高应用或数据库负载，例如反复访问登录、搜索接口。|
|**Slowloris**|HTTP 请求长时间未发送完整，持续占用服务端连接和相关资源。|
|**DNS Query Flood**|大量 **查询**涌向 DNS 服务，消耗查询处理能力。大量缓存未命中的查询还可能增加后端解析负担。|

### bps、pps 和 CPS

|指标|全称|回答的问题|
|---|---|---|
|**bps**|Bits per second|每秒传输多少比特？上联带宽占用了多少？**Gbps** 是 bps 的十亿倍。|
|**pps**|Packets per second|每秒有多少个包要转发、检查或查表？|
|**CPS**|Connections per second|每秒新建多少条连接？设备的建表压力有多大？|
|**并发会话数**|Concurrent sessions|此刻有多少条会话占用会话表？|
|**RPS／QPS**|Requests／Queries per second|应用或 DNS 服务每秒处理多少请求或查询？|

在同一统计口径下：

$$\mathrm{bps} = \mathrm{pps} \times \text{平均包长（字节）} \times 8 $$

**同样的 bps，平均包越小，pps 越高。** 所以两股流量占用相同带宽，设备每秒要处理的包数仍可能相差很多。

### 有状态设备和无状态转发

**「状态」指每条连接或会话的上下文**，例如连接是否已建立、回包属于哪条连接、NAT 映射是什么，以及会话何时过期。

|处理方式|怎么处理包|常见例子|
|---|---|---|
|**无状态转发（Stateless）**|根据当前包和转发表或 ACL 处理，无需为每条客户连接维护会话表。|做普通 IP 转发的 IPT CR、二层交换机、无状态 ACL。|
|**有状态处理（Stateful）**|为连接建立并维护状态，处理后续报文时查表。|有状态防火墙、做连接跟踪的 NAT、终止 TCP 的负载均衡器，以及维护 TCP 连接的服务器。|

路由器可以维护路由表和 BGP 邻居状态，同时对经过它的客户流量做无状态转发。有状态设备则可能分别遇到**逐包处理上限（pps）**、**新建会话上限（CPS）**和**会话表容量上限（并发会话数）**。


### IPT 自保与客户保护

**IPT 自保**是指保护运营商自己的**共享上联、骨干网和转发设备**，避免打向某个客户的 DDoS 流量挤满链路，连带影响同一条链路上的其他客户。

|场景|保护对象|优先观察指标|
|---|---|---|
|**IPT 自保**|共享上联、CR、同链路的其他客户|**bps**、接口利用率、丢包。用 **pps** 辅助判断小包流量和设备处理压力。|
|**客户网络保护**|被攻击客户的 IP，以及下游防火墙、NAT、负载均衡器和服务器|**pps、CPS**、半连接数、会话表利用率，以及新建连接是否超时。|
|**客户应用保护**|Web、API、DNS 等服务|**RPS／QPS**、延迟、错误率、后端资源利用率。|

**例子。** 客户 A 被攻击，流量打满了 A、B 共用的上联。如果在**拥塞点之前**对 A 的目标 IP 做 **RTBH 黑洞**，可以释放共享链路带宽，让 B 恢复，但 A 被黑洞的 IP 会暂时失去入站可达性。这是 **IPT 自保**。如果 A 也需要保持在线，可以根据攻击特征选择**上游 FlowSpec 过滤**或**牵引清洗**。





# mitigation  hw

> 从 Kentik 的 Protect > Mitigations 页面（链接见本页幻灯片脚注）中挑一条 method 为某 bhrr 的 mitigation, 找出攻击开始的时间，找出触发 mitigation 的 policy 的 condition


## 操作步骤  

- protect-mitigation，选policy, 输入bhrr
- 选active，点击policy
- 进入alert policy，点击具体name，展开activate & clear


![[IMG-20261117170204879.png]]

![[IMG-20261117170342060.png]]


![[IMG-20261117170433898.png]]

![[IMG-20261117170847548.png]]




## 打流

internet performance

打流，就是主动发送测试流量，看看网络实际能跑多快、传输是否稳定。 常见做法是在两台机器上使用 `iperf3` 等工具，一端发数据，另一端接收，用来测试带宽。[打流上不去排查思路](https://zenlayer.atlassian.net/wiki/spaces/GSC/pages/11069456527)

**可以把网络想成水管：**

- **带宽：水管设计能通过多少水。**
- **打流：实际往里面放水，看看能流多少、有没有“漏水”（丢包）。**

**比如，买了一条 100 Mbps 的专线，就可以通过打流检查实际传输速率是否接近预期。常见方式有：**

- **TCP 打流：观察可靠传输时的实际吞吐量。**
- **UDP 打流：按设定速率发包，观察接收速率、丢包和抖动。**
    

**所以，客户说 “打流上不去”，通常就是指“测速时跑不到预期带宽”。但这不一定是线路带宽不足，也可能与测试方式、设备限速、中间链路拥塞或丢包有关。

![[IMG-20261124155306724.png]]

## 流量调整

出向跑高就是通过调整 BGP 的 LOCAL_PREF 属性把出向流量引去别的出接口；入向跑高就是先通过 AS_PATH prepend 来劣化（延长）对端看到我们的 AS_PATH 长度以期望对端不选我们这条路径，但是因为 LOCAL_PREF 的选路优先级比 AS_PATH 高，所以如果对端拉高了 LOCAL_PREF, 则我们做 AS_PATH prepend 是无效的，此时对于 PNI/IX 就是拒发，IPT 拒发风险高（可能会损失冗余乃至“掉宣告”）所以需要二线单独评估


https://zenlayer.atlassian.net/wiki/x/rQBn1QI

**IPT:**
1. 一般特性：全路由，可能会有**较高延迟**
2. 当IPT流量需要调整时，一般调往其他IPT

**IXP:**
1. 一般特性：本地路由，延迟较低，但**高峰期可能会出现延迟抖动 丢包**等。
2. 当IX流量需要调整时，可以检查路由我们是否有PNI或者其他IX路由可以选择，如果都没有可以选择调整到IPT出口。

  
**PNI:**
1. 一般特性：对应AS路由以及AS底下的路由，**延迟较低，稳定性较好**
2. 当PNI流量需要调整时，可以检查路由我们是否有其他PNI路由或者是否有IX路由可以选择，如果没有则可以选择调整到其他IPT出口。

https://zenlayer.atlassian.net/wiki/spaces/GSC/pages/12144050391/IX+IPT+AS+juniper?atlOrigin=eyJpIjoiZjg4OTY0MjI4Mjg2NDhiMWEyYTEyN2ZiMTgxYzNhNTkiLCJwIjoiYyJ9

## **黑洞处理：655、666**

RTBH（Remotely Triggered Black Hole）意为远程触发黑洞，通过 BGP 路由及策略，将目标流量引导至丢弃位置。

### **4.1 两种黑洞对比**

||`21859:655`|`21859:666`|
|---|---|---|
|名称|ABUSE|BLACKHOLE|
|黑洞位置|Zenlayer 内部|上游运营商|
|机制|将 Next Hop 指向黑洞地址|向上游 EBGP Peer 应用 RTBH Community|
|流量是否进入 Zenlayer|可能已经进入|在上游成功执行时可提前丢弃|
|优点|自主控制|节省 Zenlayer 上联带宽|
|依赖|内部路由策略|上游支持 RTBH|
|局限|无法避免入口链路拥塞|依赖上游接受并执行黑洞策略|

### **4.2 两种黑洞的流量路径**

```
                 DDoS Attack
                      |
                 Upstream ISP
                      |
          +-----------+-----------+
          |                       |
       ABUSE 655              BLACKHOLE 666
          |                       |
    流量进入 Zenlayer       上游匹配 RTBH
          |                       |
    内部 Next Hop 黑洞       上游直接 DROP
          |
         DROP
```

假设攻击流量为 100 Gbps，而 Zenlayer 上联只有 10 Gbps：

- 使用 `655`：即使内部设备能够丢弃攻击流量，上联仍可能拥塞。
    
- 使用 `666`：请求上游提前丢弃流量，降低 Zenlayer 入口链路的压力。
    

两种黑洞可以针对不同场景使用，并不意味着流量必须依次经过两级黑洞。
## 5. V1 Compatible Community：902、932

这两个标签用于兼容旧版 V1 路由策略。

|Community|名称|地址段类型|
|---|---|---|
|`21859:902`|LOCAL-902|Undeclared，未宣告地址段|
|`21859:932`|LOCAL-932|Declared，已宣告地址段|

第一步，首先确认这些 IP 都属于这个客户，不能客户说给哪些 IP 做我们就给哪些做

CID54835_SEL_400M  
https://portal.kentik.com/v4/alerting/policies?q=dd927de21023977be41942b4944625e8

![[IMG-20261209150733337.png]]

# 配置
第二步就是仿照这个，但是我教你怎么偷懒

你看这条客制化策略的名字体现了三要素  
CID54835_SEL_400M  
CID、站点、阈值

所以对于这个客户这种多个站点阈值一致的，你可以直接做一条  
CIDxxx_IDC_300M  
Data Sources 选择所有的 IDC 站点（不要带 IPB）  
Include results matching any of the following Destination IP/CIDR equals 改成这个客户的  
Conditions 改成 >= 300 Mbps

然后 Description 里备注下工单号

![[IMG-20261209150939846.png]]



![[IMG-20261209150952832.png]]


V1 兼容 Community:

•21859:902 – 路由为非宣告地址段 – LOCAL-902

•21859:932 – 路由为宣告地址段 – LOCAL-932




![[IMG-20261209151001379.png]]


![[IMG-20261209151012411.png]]


克隆我发你的这条，然后改掉我截图中的所有红框位置，别的不要动




https://zenlayer.atlassian.net/wiki/spaces/GSC/pages/11033870395?xpis=eyJicmlkZ2UiOiJxdWlja0ZpbmQiLCJpZCI6IjE3OTY3ODcyODA4NzIiLCJzb3VyY2UiOiJjb25mbHVlbmNlIn0%3D


![[IMG-20261209162209956.png]]


•4229:655 – 应用黑洞下一跳 – ABUSE

•4229:666 – 应用黑洞下一跳，在向 EBGP Peer 宣告时附加对方 AS RTBH Community – BLACKHOLE

•4229:999 – PLACEHOLD


•21859:190 – 网络域内传递 – TRANS-ND

•21859:290 – 宣告给网络域内所有类型的 BGP Peer – ADVC-ND-ALL

<mark style="background:#fff88f">•21859:655 – 应用黑洞下一跳 – ABUSE</mark>

<mark style="background:#fff88f">•21859:666 – 应用黑洞下一跳，在向 EBGP Peer 宣告时附加对方 AS RTBH Community – BLACKHOLE</mark>

V1 兼容 Community:

•21859:902 – 路由为非宣告地址段 – LOCAL-902

•21859:932 – 路由为宣告地址段 – LOCAL-932



•网络域内传递 – 190 – 21859:190, 21859:902

•宣告给网络域内所有类型的 BGP Peer – 290 – 21859:190, 21859:290, 21859:932

•RTBH 路由 – 666 – 21859:190, 21859:290, 21859:932, 21859:666

Legacy only:

•路由为非宣告地址段 – 902 – 21859:190, 21859:902

•路由为宣告地址段 – 932 – 21859:190, 21859:290, 21859:932


https://zenlayer.atlassian.net/wiki/x/OADPvgI

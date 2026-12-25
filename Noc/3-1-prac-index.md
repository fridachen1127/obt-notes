

![[IMG-20261216092640128.png]]

# meeting of digital reality


节点迁移migrate，新老节点迁移不全，不同节点权限不统一，不同项目pm之前权限不互通

这家主要做实体的租赁？有点房地产性质，比如colo
我们也有colo租赁的业务。但是我们没有real estate，不是重资产，而是和当地的合作。这样？有点类似isp transit，于是有了ipt。有点像二房东
供应商：Digital Realty，Equinix

CustomerCare@digitalrealty.com


# QoS

## 分类

> 计划在这个框架里面，结合具体case，利用kb，上手操作
> 明天主要处理中断
> ipb的还没整理完

|     | 指标                              | 英文                     | 衡量什么                                         | 异常时的表现                | ipt         | sdn     |
| --- | ------------------------------- | ---------------------- | -------------------------------------------- | --------------------- | ----------- | ------- |
| 1   | **带宽／吞吐量**                      | Bandwidth / Throughput | 带宽是链路的传输容量，吞吐量是实际测得的数据传输速率                   | 下载慢、视频降画质、大文件传输耗时     |             |         |
| 3   | **抖动**                          | Jitter/flapping        | 时延波动有多大。例如 RTT 一会儿 30 ms，一会儿 150 ms，可提示时延不稳定 | 语音断续、视频会议卡顿           |             |         |
| 2   | **时延**                          | Latency / Delay        | 数据从源到目的地需要多久。`ping` 和 `MTR` 通常显示往返时延（RTT）    | 游戏操作反馈慢、通话双方容易抢话      |             |         |
| 4   | **丢包率**                         | Packet Loss Rate       | 发送出去的包中，有多少比例没到达目的端                          | 语音缺字、视频花屏，TCP 重传后传输变慢 | 我方，友商，本地运营商 |         |
|     | <font color="#000000">中断</font> | outage                 |                                              |                       |             | 底层，收光发光 |
|     | 超时                              |                        |                                              |                       |             |         |

## 抖动，延迟


![[IMG-20261124135209604.png]]

jitter = max latency - min latency

## 超时：time out

**延迟（latency）**是实际等了多久。**超时（timeout）**是在规定的时间内还没等到响应。

假设客户端最多等 **1 秒**：

|情况|结果|
|---|---|
|50 ms 收到响应|延迟 50 ms，请求成功|
|800 ms 收到响应|延迟 800 ms，请求仍然成功|
|1.2 秒才收到响应|客户端等到 1 秒时就报超时|
|请求包或响应包丢了，始终没等到响应|客户端也会在 1 秒时报超时|

所以，**延迟太高可以导致超时**，丢包或服务端迟迟没处理完也可能导致超时。比如 `ping` 显示 `Request timed out`，只说明它在等待期限内没收到 ICMP 回复，单凭这一条还无法确定原因。
## 中断

https://vendor.slicemargl.com/sea-cables/public

down+没有冗余
重启，迁移，链路变更，升级，切线

zds
![[IMG-20261124132115480.png]]


# ipt & sdn & bmc

## 查询&操作大类对照


|            | ipt                                                 | sdn                                    | bmc                                                 | 共同       |
| ---------- | --------------------------------------------------- | -------------------------------------- | --------------------------------------------------- | -------- |
| 限速/限速调整    | cap=ceiling                                         | zenrouter->bandwidth                   | bops->constraint bandwidth, grafana bmc 跑满          | oss->wo  |
| 流量带宽       | kentik, grafana->dashboard->idc device traffic view | zen router:  maintenance->flow looking | bops, flashcat->dahsboard->Device Port Traffic View | oss      |
| ip可达性      | aiop，ping.pe, mobax登录设备                             | 专线状态                                   |                                                     |          |
| 宣告/宣告接收，取消 | 查看当时是BGP接收还是静态接收。oss wo                             | 线路编号：dcc，az。oss 客户线路                   |                                                     |          |
| 互联/路由调整    | 1                                                   | vll路径策略：主备// 单，有无保护。<br>优化：跳数 ↓，延迟↓    |                                                     |          |
| 封堵/解封      | 1                                                   |                                        |                                                     |          |
| ip地址，更新/反解 | 1                                                   | 接入信息/调整                                | bops, ipgo                                          |          |
| 维护         |                                                     |                                        |                                                     | zds 变更工单 |

bmc: 组网，硬件重装换机
sdn：路径，延迟优化；接入调整

互联信息 int description

![[IMG-20261208150200061.png]]

## 流量查询（待集合3个case）

## 查询限速 cu int

```
display current-configuration interface GE1/0/38
dis cu int Vlanif1066
```

current-configuration =  cu
interface = int

![[IMG-20261208144341877.png]]

![[IMG-20261208144347203.png]]

## 宣告，接收（待开发）protocol 收发路由

```
show route receive-protocol bgp xx
show route advertising-protocol bgp xx | match 
```
![[IMG-20261208145635715.png]]

•查看 BGP 收发路由

  - Arista

4.ar.ipb.hkg3#show bgp nei 162.128.1.117 ipv4 u ?

  - Juniper

2.er.ipb.hkg1> show route advertising-protocol bgp 213.248.66.242


`36.50.14.0/23 ge 23 le 24` 是一条 **BGP 路由前缀匹配规则**。它匹配 `36.50.14.0/23` 本身，以及这个网段内的两个 `/24`。

|字段|含义|
|---|---|
|`36.50.14.0/23`|基准网段，地址范围为 `36.50.14.0` 到 `36.50.15.255`|
|`ge 23`|**Greater than or equal to**，前缀长度 ≥ 23|
|`le 24`|**Less than or equal to**，前缀长度 ≤ 24|

**实际匹配 3 条路由前缀**

- `36.50.14.0/23`，整个网段
- `36.50.14.0/24`，前半段
- `36.50.15.0/24`，后半段

例如，`36.50.14.0/25` 虽然在基准网段内，但 `/25` 超过了 `le 24`。`36.50.16.0/24` 的长度符合要求，但地址在基准网段之外。两条都不匹配。

## 封堵 discard（开发完成）

kentik

![[IMG-20261208150438873.png]]


# port & interface


### LLDP 接口命名与厂商对照

|接口命名|厂商|接口类型|截图里的识别依据|
|---|---|---|---|
|`100GE1/0/1`|**华为 Huawei**|100G 以太网|本端 CE6881 和对端 CS 都使用 `100GE` 命名|
|`10GE1/0/23`|**华为 Huawei**|10G 以太网|对端型号是 CE6857|
|`XGigabitEthernet0/0/1`|**华为 Huawei 常见**|10G 以太网|上一张 LLDP 表中的命名，厂商可结合设备型号确认|
|`xe-0/0/44`|**瞻博 Juniper**|10G 以太网|对端型号是 QFX5110|
|`et-0/0/0`|**瞻博 Juniper**|高速以太网，具体速率看型号和端口模式|前一张表中是 MX204 的接口，连接本端 `100GE` 口|
|`Ethernet49/1`、`Ethernet50/1`|**Arista**|以太网接口，名称里没有标速率|这两条的对端型号是 7050SX3|
|`Ten-GigabitEthernet1/0/45`|**新华三 H3C**|10G 以太网|对端型号是 S6520|
|`Twenty-FiveGigE1/3/1`|**Cisco 常见**|25G 以太网接口命名|上一张 LLDP 表中的命名，实际链路速率看接口状态|

同样是 **10G 接口**，华为图里写 `10GE`，Juniper 写 `xe`，H3C 写 `Ten-GigabitEthernet`。查 LLDP 时，**先从 `Neighbor Interface` 看命名，再用 `Neighbor Device` 里的型号确认厂商**。尤其是 `Ethernet`，多个厂商都用这个名字。

## 接口//端口

在交换机和路由器上，**端口（port）通常指设备上的物理插口，接口（interface）指系统里可以查看状态、应用配置的网络对象**。一个物理端口通常对应一个物理接口，所以日常说「100G 端口」和「100G 接口」，往往指的是同一个口。

|例子|怎么理解|
|---|---|
|`100GE1/0/1`|**物理接口**。机箱上有对应的端口，可以插光模块或直连线。|
|`Eth-Trunk3`|**逻辑聚合接口**。把多个物理接口组成一条逻辑链路。|
|`Vlanif10`|**逻辑三层接口**。可以配置 IP，作为 VLAN 10 内主机的默认网关。|

比如你图里的 **华为 `10GE1/0/9` ↔ Juniper `xe-0/0/44`**，LLDP 列出的是链路两端的**物理接口名**，画拓扑时也常把它们标作**端口号**。如果几条物理链路加入了 `Eth-Trunk3`，机箱上仍有多个端口，配置里则多了一个聚合接口。

# 术语

## SAN

在 OSS（Operations Support System，运营支撑系统 / 业务交付与计费管理）中，**SAN** 的全称是：

- **英文全称**：**Service Activation Notice**
    
- **中文名称**：**服务激活通知** / **服务开通通知**（或**服务交付确认书**）




# 平台产品线区分

## 核心产品线



![[Untitled 4 2026-11-24 10.32.05.excalidraw]]

| 缩写   | 英文全称                                                                                                                                                                                                                                                                                  | 备注              | 核心功能                                            | 典型客户 / 场景                    | 查询平台                                  |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- | ----------------------------------------------- | ---------------------------- | ------------------------------------- |
| Colo | Colocation=co+location                                                                                                                                                                                                                                                                | 机柜              | 机柜托管，提供机房空间、供电、制冷、物理安全、网络接入和交叉连接（Cross Connect） | UCloud 等云服务商、需要海外机房资源的企业     |                                       |
| IPT  | IP Transit                                                                                                                                                                                                                                                                            | 带宽              | 互联网接入及带宽服务，通过 BGP 和多个 ISP 实现全球公网互联、路由优化及冗余      | CDN 厂商、云服务商、游戏公司、IDC 客户      | mobax<br>, grafana g                  |
| SDN  | Software-Defined Networking。<br>VLL = Virtual Leased Line（虚拟专线）<br><br>为什么需要专线？<br>客户可能在多个国家部署办公网、服务器或云业务。<br>通过公网互联虽然可以实现访问，但路由路径受运营商网络影响，质量可能不稳定。<br><br>要求比较高，提供：<br>SND：二层，**SND（SDN，Software Defined Network - 软件定义网络）**<br>OTN：一层，**OTN（Optical Transport Network - 光传送网）**<br> | 专线              | 软件定义网络，利用全球骨干网提供二层专线、三层互联、云连接等服务                | 跨国企业、在线教育、跨境业务、多云互联          | -                                     |
| BMC  | Bare Metal Cloud                                                                                                                                                                                                                                                                      | 服务器             | 裸金属云，向客户提供独占物理服务器，支持按需部署、操作系统安装、远程管理            | 游戏厂商、AI 计算、视频平台、莉莉丝等出海游戏企业场景 | - bops<br>- zds：工单系统<br>- grafana bmc |
| MHS  | Managed Hosting Services                                                                                                                                                                                                                                                              | 服务器             | 托管式服务器服务，通常包含服务器部署、硬件维护、机房及网络支持；具体服务范围依合同       | 需要海外服务器但不希望自行管理硬件的企业         |                                       |
| ZGA  | Zenlayer Global Accelerator                                                                                                                                                                                                                                                           | 动态加速，在海外新增一个服务器 | 全球应用加速，通过就近接入节点、智能路由和全球骨干网改善跨境访问延迟、丢包及抖动        | 跨境应用、海外用户访问国内业务、全球 SaaS      |                                       |
| CDN  | Content Delivery Network                                                                                                                                                                                                                                                              | NVIDIA驱动下载      | 内容分发网络，通过边缘节点缓存内容，降低源站负载、提高下载和访问速度              | 软件及驱动下载、视频、游戏更新、网站静态资源       |                                       |
| DDoS | Distributed Denial-of-Service                                                                                                                                                                                                                                                         | 防止被攻击           | 分布式拒绝服务攻击防护，通过流量检测、清洗和过滤保护业务可用性                 | 游戏、金融                        |                                       |

| 平台      | 产品，功能                                                              |
| ------- | ------------------------------------------------------------------ |
| oss     | 订单，客户，销售信息                                                         |
| bops    | bmc zga。BOPS才是我们操作的，针对线下购买的客户我们可以这个平台帮忙操作，但是现在我们也没有权限做操作了，流程后面会看到。 |
| console | 创建实例。Console是给客户的，类似淘宝的，给客户自助购买的平台。我们不操作客户的东西，需要客户自己操作             |
## ipt/pni/ixp汇总

- transit：向上游 ISP 购买互联网可达性
	- cons：流量收费，不易排查
- peering
	- pni: as1-as2
		- pros：更好排查
		- cons：当地运营商多，可分配端口不足
	- ix：一个 IX 端口可服务多个 Peer。通过共享二层交换平台连接多个 AS
		- pros：省端口费


PNI 和 IXP Peering 都可能用于交换对等网络流量。
区别主要在互联方式：
- PNI：两个 AS 使用专用连接直接互联。
- IXP Peering：两个 AS 通过共享的 IXP 交换网络互联。
在某些机房中，双方还可以通过 Cross Connect（交叉连接）建立 PNI，无须经过 IXP 的共享交换平台。

```
Zenlayer AS21859
       |
       | PNI
       |
   Content ASN
```


```
       AS A
         |
         |
AS B --- IXP --- AS C
         |
         |
       AS D
```

| 维度     | IPT            | PNI                          | IXP                              |
| ------ | -------------- | ---------------------------- | -------------------------------- |
| 全称     | IP Transit     | Private Network Interconnect | Internet Exchange Point          |
| 中文     | IP 转接服务        | 私有网络互联                       | 互联网交换中心                          |
| 类型     | 商业转接服务         | 专用互联方式                       | 共享互联基础设施                         |
| 连接对象   | 上游 Transit ISP | 指定的另一个 AS                    | 接入交换平台的多个 AS                     |
| 路由范围   | 通常提供全互联网可达性    | 通常交换双方及其客户路由                 | 取决于建立的 Peering 会话                |
| 是否收费   | 通常按带宽或流量计费     | 端口、线路等可能收费                   | 通常收端口及接入费用                       |
| BGP 关系 | 通常为 Transit    | 通常为 Bilateral Peering        | Bilateral 或 Route Server Peering |


**IPT:**
1. 一般特性：全路由，可能会有**较高延迟**
2. 当IPT流量需要调整时，一般调往其他IPT

**IXP:**
1. 一般特性：本地路由，延迟较低，但**高峰期可能会出现延迟抖动 丢包**等。
2. 当IX流量需要调整时，可以检查路由我们是否有PNI或者其他IX路由可以选择，如果都没有可以选择调整到IPT出口。
https://zenlayer.atlassian.net/wiki/x/WQDeQQM

  
**PNI:**
1. 一般特性：对应AS路由以及AS底下的路由，**延迟较低，稳定性较好**
2. 当PNI流量需要调整时，可以检查路由我们是否有其他PNI路由或者是否有IX路由可以选择，如果没有则可以选择调整到其他IPT出口。

### bare metal

简言之就是选用bare metal的客户对低延迟等要求比较高，所以选择独占服务器而非共享

| 对比维度 | Bare Metal（裸金属）      | Virtual Machine（虚拟机） |
| ---- | -------------------- | -------------------- |
| 硬件资源 | 独占物理服务器              | 通常共享物理服务器            |
| 虚拟化层 | 无需 Hypervisor        | 通过 Hypervisor 虚拟化    |
| 性能   | 性能稳定、延迟低、抖动小         | 可能存在虚拟化开销和资源争用       |
| 硬件控制 | 可直接控制 CPU、NIC、BIOS 等 | 通常只能操作虚拟硬件           |
| 部署速度 | 较慢，需要物理资源分配          | 较快，可快速创建和删除          |
| 成本   | 通常较高                 | 通常较低，按需分配            |
| 管理方式 | IPMI、BMC、SSH         | 云控制台、Hypervisor、SSH  |
| 典型客户 | 量化交易、AI/HPC、大型数据库    | Web 应用、开发测试、中小企业     |

## 终端类
![[IMG-20261124095249698.png]]![[IMG-20261124094215588.png]]


| tools            | product              | comments                                                                          |
| ---------------- | -------------------- | --------------------------------------------------------------------------------- |
| jump server, sdn | sdn                  | 然后 SDN 的 jumpserver 里的 IPT 不是 IPT 产品线，而是 SDN 的 RIPT (Remote IPT) 业务使用的 RIPT-BR 设备 |
| mobaxterm        | IPT                  |                                                                                   |
| jump server lax  | cloud, zec, k3s 监控设备 | 纯用于登录监控机的跳板机，不是用于登录生产设备的跳板机                                                       |


aiop
- 设备查询 hostname
- global  ping

ping/mtr
- aiop global ping
- https://ping.pe/


## 查询依据

| 依据/目的                 | 路径                                                     |
| --------------------- | ------------------------------------------------------ |
| ip                    |                                                        |
| cid                   |                                                        |
| vll id， a/z path，topo |                                                        |
| sid, hostname->ip     | aiop->设备运维->网络设备                                       |
| ip->hostname          | oss->ip go, ip network->device mgt->network device mgt |
| ip->wo->cid           | oss                                                    |

![[IMG-20261124112100299.png]]
## 工单类型

| 单子名称 | 定位                                    |
| ---- | ------------------------------------- |
| sf   | 交接游乐园里的@我们的工单 是我们要处理的客户的问题            |
| wo   | 有采购 替换 测试单等等                          |
| bg   | 变更维护类工单 一般是供应商或者产品组要对线路做什么调整了 发给客户的通知 |


| 缩写   | 英文全称                                                     | 中文名称 / 业务含义             | 涉及模块            |
| ---- | -------------------------------------------------------- | ----------------------- | --------------- |
| API  | Application Programming Interface                        | 应用程序编程接口 / API 自动化管控    | 两者              |
| CUS  | Customer                                                 | 客户业务线路                  | 两者              |
| BMC  | Bare Metal Cloud                                         | 裸金属云服务器                 | 两者              |
| CDI  | Custom Distributed Inference                             | 定制分布式推理                 | Private Connect |
| CDN  | Content Delivery Network                                 | 内容分发网络                  | Private Connect |
| CRB  | Cloud Router Backbone / Cross-Region Bandwidth           | 云路由器骨干网 / 跨区域带宽         | Private Connect |
| IDC  | Internet Data Center                                     | 互联网数据中心 / 机房托管          | Private Connect |
| IPB  | IP Backbone                                              | IP 骨干网                  | Private Connect |
| IPT  | IP Transit                                               | IP 转接 / 公网出口带宽          | Private Connect |
| MCE  | Multi-Cloud Edge                                         | 多云边缘接入 / 虚拟边缘           | Cloud Router    |
| MGT  | Management                                               | 管理网络 / 带外管理线路           | Private Connect |
| STT  | Short Term Test                                          | 短期测试线路                  | 两者              |
| TLN  | Transport Line Network / Telecom Leased Network          | 传输线路网络 / 运营商租用专线网络      | Private Connect |
| ZCR  | Zenlayer Cloud Router                                    | Zenlayer 云路由器           | Private Connect |
| ZDP  | Zenlayer DDoS Protection                                 | Zenlayer DDoS 防护        | Private Connect |
| ZEC  | Zenlayer Elastic Compute                                 | Zenlayer 弹性计算 / 云主机     | 两者              |
| ZGA  | Zenlayer Global Accelerator                              | Zenlayer 全球智能加速         | 两者              |
| ZRTM | ZenRouter Mesh / Zenlayer Routing Tool Mesh 或 Management | ZenRouter 网状互联 / 路由系统管理 | 两者              |

| 模块              | 组网类型    | 截图中的业务标签                                                             |
| --------------- | ------- | -------------------------------------------------------------------- |
| Cloud Router    | 三层多点组网  | ZRTM、ZGA、CUS、API、STT、ZEC、BMC、MCE                                     |
| Private Connect | 二层点对点专线 | ZRTM、ZGA、CUS、API、MGT、IPT、STT、IPB、CRB、IDC、ZEC、ZDP、CDN、BMC、ZCR、CDI、TLN |



# 常用查询

## asn

|     | asn   | sid      |
| --- | ----- | -------- |
| ipb | 4229  | 3 digits |
| idc | 21859 | 4 digits |


- <mark style="background:#fff88f">- AS4229 Zenlayer Inc – IPB (部分 IDC 站点的 transit)</mark>
- <mark style="background:#fff88f">- AS21859 Zenlayer Inc – IDC (ZEC 的 Premium BGP 的 transit)</mark>
- AS29752 Zenlayer Inc – ZEC 的 Standard BGP 的 transit
- AS62610 Zenlayer Inc – 通常情况下 ZEC 的 BGP 类型 EIP 的 origin AS / DPS (ZDP)
- AS153259 Edgerede Private Limited – Partner in India, not a Zenlayer Company (通常情况下 ZEC 在印度的 BGP 类型 EIP 的 origin AS)


- **AS4229**：Zenlayer 全球 IP Backbone（IPB），提供跨地区互联和 Transit 能力。
- **AS21859**：与 DC 产品线相关的 ASN，分布在不同地区。
- **两者关系**：AS4229 在多个站点充当 AS21859 的上游。所以先查21859

## vip

| client  | cid        | 联系群  |
| ------- | ---------- | ---- |
| 字节, tt  | 3704       | 飞书   |
| ali     | 3076       | 钉钉   |
| Tencent | 894, 22270 | 企业微信 |
| 网易popo  | 3701       |      |

## 三线

| 简称     |      | 英文全称          | 中文名称 | 说明                              |
| ------ | ---- | ------------- | ---- | ------------------------------- |
| **CT** | 2406 | China Telecom | 中国电信 | 国内骨干网络覆盖广，国际出口资源丰富，南方省份宽带占有率较高。 |
| **CU** |      | China Unicom  | 中国联通 | 北方省份宽带覆盖较强，国际互联线路常用于欧美方向。       |
| **CM** |      | China Mobile  | 中国移动 | 移动通信用户规模大，近年固网宽带用户规模增长较快。       |

## time zone

https://www.worldtimebuddy.com/


**UTC（Coordinated Universal Time）= 协调世界时**，是全球统一的时间基准，时区偏移为 **UTC+0**。
UTC 与英国冬令时 GMT 的时间相同，但 UTC 是时间标准，GMT 是时区名称。

|缩写|英文全称|中文名称|UTC 偏移|
|---|---|---|---|
|**UTC**|Coordinated Universal Time|协调世界时|+0|
|**GMT**|Greenwich Mean Time|格林尼治标准时间|+0|
|**BST**|British Summer Time|英国夏令时|+1|
|**CET**|Central European Time|欧洲中部时间|+1|
|**CEST**|Central European Summer Time|欧洲中部夏令时|+2|
|**CST**|China Standard Time|中国标准时间|+8|
|**SGT**|Singapore Time|新加坡时间|+8|
|**JST**|Japan Standard Time|日本标准时间|+9|
|**KST**|Korea Standard Time|韩国标准时间|+9|
|**EST**|Eastern Standard Time|美国东部标准时间|−5|
|**EDT**|Eastern Daylight Time|美国东部夏令时|−4|
|**PST**|Pacific Standard Time|美国太平洋标准时间|−8|
|**PDT**|Pacific Daylight Time|美国太平洋夏令时|−7|

 **缩写命名规律**

|字母|英文|含义|
|---|---|---|
|S|Standard|标准时间，通常指冬令时|
|D|Daylight|夏令时|
|T|Time|时间|
|E|Eastern|东部|
|P|Pacific|太平洋|
|C|Central|中部|
|W|Western|西部|

**注意：CST 存在歧义。**

- China Standard Time：UTC+8
- Central Standard Time（美国中部）：UTC−6
- Cuba Standard Time：UTC−5


## **BGP Community 与静态路由 Tag**

|标记|用途|
|---|---|
|`21859:1`|DC 网络域内传播|
|`655`|本地黑洞，防止滥用|
|`666`|RTBH，远程触发黑洞，缓解 DDoS|
|`Tag 20`|静态路由重分发并向公网通告|
|`Tag 666`|静态黑洞路由|

- Community：BGP 路由属性，一条路由可以携带多个。
    
- Tag：标记静态路由，通过重分发策略映射为 Community。
    
- 不同网络域的 Community 定义可能不同，操作前必须核对。
    
## topo



https://zenlayer.atlassian.net/wiki/x/rAEX2AI


https://zenlayer.atlassian.net/wiki/spaces/NGRSCS/folder/12374736961?atlOrigin=eyJpIjoiZDg1ZTg3NTg3NWNhNGIyNTk3ZGU4Y2FjYjBiMjVlN2IiLCJwIjoiYyJ9

#  缩写

## RFO
**RFO = Reason for Outage（故障中断原因）**。在网络运维工单里，「催 RFO」就是请供应商提供故障说明，通常会写明中断原因、影响时段和恢复措施。

## PDU

这里的 **PDU** 是 **Power Distribution Unit（电源分配单元）**。在数据中心，它相当于装在机柜里的配电插排，把一路输入电源分配给服务器、交换机、路由器等设备。

|缩写|全称|作用|
|---|---|---|
|PDU|Power Distribution Unit|给机柜里的多台设备分配电源|
|UPS|Uninterruptible Power Supply|市电中断时，给下游设备提供临时供电|

截图里说的 **「PDU 高度超出机柜限制」**，指的是客户提供的定制 PDU **物理尺寸太高，超出了机柜可用的安装空间**。比如，一条计划竖装在机柜后侧的长条形 PDU，可能因为上下空间不足而装不进去。截图没有给出具体尺寸或安装方式。

Equinix 计划 **12 月 7 日介入处理**，PDU 的更换方案仍需确认。



## raid

**RAID** 全称 **Redundant Array of Independent Disks**，中文叫**独立磁盘冗余阵列**。早期也写作 **Redundant Array of Inexpensive Disks**。

RAID 将多块物理盘组合成一个逻辑存储单元。不同级别通过**条带化、镜像或奇偶校验**，在可用容量、读写性能和磁盘故障容错之间取舍。

### 常见 RAID 级别

|级别|原理|最少盘数|可用容量比例¹|容错|性能特点与常见用途|
|---|---|--:|--:|---|---|
|**RAID 0**|条带化，将数据分散到多块盘|2|100%|任意一块盘故障，整个阵列可能无法读取|可并行读写，适合缓存、渲染临时盘等可重建数据|
|**RAID 1**|镜像，两块盘各存一份相同的数据|2|50%|可坏 1 块|读取可由两盘分担，写入需要更新两份副本。常用于服务器系统盘|
|**RAID 5**|条带化 + 分布式单份奇偶校验|3|`(N−1)/N`|可坏 1 块|读取性能较好，小块随机写有校验更新开销。常用于文件存储|
|**RAID 6**|条带化 + 分布式双份奇偶校验|4|`(N−2)/N`|可坏任意 2 块|小块随机写的校验开销通常高于 RAID 5。适合需要双盘容错的存储阵列|
|**RAID 10（1+0）**|先两两镜像，再跨镜像组做条带化|4，通常为偶数|50%|每组可坏 1 块，同一组坏 2 块会导致阵列失效|可并行读写，常用于高 I/O 数据库和业务服务器|

¹ 按所有盘等容量计算，`N` 是阵列成员盘数。

### 硬件 RAID 与软件 RAID

|类型|由谁管理阵列|特点|
|---|---|---|
|**硬件 RAID**|专用 RAID 控制器，例如 Dell PERC、Broadcom MegaRAID|控制器承担镜像、校验等处理，操作系统通常看到一个逻辑盘。部分控制器带断电保护的写缓存|
|**软件 RAID**|操作系统，例如 Linux 的 `mdadm`|无需专用阵列卡，由宿主机 CPU 处理镜像或校验，性能取决于 RAID 级别和 I/O 负载|
|**固件辅助 RAID**|主板固件与系统驱动配合，例如部分 Intel RSTe 配置|通常依赖对应平台和驱动，阵列处理仍可能使用宿主机 CPU|

### 裸金属服务器上的例子

两块 **1 TB SSD** 做 **RAID 1**，系统通常看到约 **1 TB** 的逻辑盘。坏一块后，阵列进入 **Degraded（降级）**，通常还能靠另一块盘继续运行。换盘后，阵列进入 **Rebuild（重建）**，完成后恢复镜像冗余。

RAID 提供的是**磁盘故障容错**。误删文件会同步到镜像盘，恢复误删文件需要独立备份或可用的历史快照。

## 三字码（sgn+yto/yvr)


**SGN** 源自胡志明市旧称 **Saigon（西贡）**。

---

**YYZ** 是多伦多皮尔逊国际机场（**Toronto Pearson International Airport**）的 IATA 三字码，可以拆成 **Y + YZ**。

| 部分           | 来源                                                                                                                                                                                                                               |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 第一个 **Y**    | 加拿大早期航空气象编码中，常见的历史解释是 **Yes**，表示气象观测站与机场同址。[www.tol.ca](https://www.tol.ca/en/the-township/resources/about-the-township/history-heritage/TOL-Our-Shared-History-Background-Document-Final.pdf?utm_source=chatgpt.com#page=59)    |
| 后两个字母 **YZ** | 据密西沙加地方史，**YZ** 是 **Malton** 铁路站的电报码，后来由当地机场沿用。加拿大交通部的档案也显示，1958 年 Malton 机场的气象电报已使用 **YZ**。铁路当初为什么选这两个字母，现有资料没有说明。[www.visitmississauga.ca](https://www.visitmississauga.ca/chapter-34-pearson-airport/?utm_source=chatgpt.com) |

## ip types

IPMI地址：管理地址，使用这个地址远程登录设备，进行操作，一般都是私网地址，需要上跳板机登录
IP：公网地址，在公网中通信用的

- bmc ip
	- https://zenlayer.atlassian.net/wiki/spaces/GSC/pages/12234686607/IP+IP+IP+-BMC?atlOrigin=eyJpIjoiYjlhNmYwNzNmZjRkNDJiOWFlZjI4MDIwMjJmYWRmZjgiLCJwIjoiYyJ9
##  产品线

https://zenlayer.atlassian.net/wiki/x/XQBvRAM
[设备端口描述规范 - Standards - Network Design / Device Configuration - Confluence](https://zenlayer.atlassian.net/wiki/spaces/NGRSCS/pages/8850573802)

### 类比

|名称|全称|可以理解成|
|---|---|---|
|Backbone|骨干网|自己修建的高速公路|
|IPT|IP Transit（IP 转接）|花钱借别人家的高速公路|
|PNI|Private Network Interconnect|两家公司之间修建的专属快速通道|
|IXP|Internet Exchange Point|大型交通枢纽（互联网交换中心）|
|BGP|Border Gateway Protocol|导航系统，在网络之间交换路由信息，帮助决定数据走哪条路|
### 内外部

| **前缀分类**    | **前缀** | **对应接口类型**                     |
| ----------- | ------ | ------------------------------ |
| 内部互联 - 同产品线 | IBB    | 近距互联                           |
|             | RBB    | 远距（跨城及以上）互联                    |
| 内部互联 - 跨产品线 | IDC    | 连接至 IDC 产品线                    |
|             | MHS    | 连接至 MHS 产品线                    |
|             | ZEC    | 连接至 ZEC 产品线                    |
|             | IPB    | 连接至 IPB 产品线                    |
|             | SDN    | 连接至 SDN 产品线                    |
|             | ZRT    | 连接至 ZRT 产品线                    |
|             | BMC    | 连接至 BMC 产品线                    |
|             | MGT    | 连接至 MGT 产品线                    |
|             | ZDP    | 连接至 ZDP 产品线                    |
| 对外连接        | IPT    | 连接 Transit 线路接口                |
|             | IXP    | 连接 Internet Exchange Point 的接口 |
|             | PNI    | 连接 Private Peer 的接口            |
|             | CUS    | 连接至本产品线客户或由客户完整租用              |
|             | CLD    | 连接公有云的接口                       |
|             | NNI    | 连接其他合作伙伴网络的接口                  |
| 其他          | AVL    | 空闲可用端口                         |


## telin 

**Telin 是印度尼西亚（Indonesia）的公司，不是瑞典的。**

|项目|Telin|
|---|---|
|全称|Telekomunikasi Indonesia International|
|所属国家|印度尼西亚|
|母公司|Telkom Indonesia（印尼电信）|
|主要业务|国际网络连接、海底光缆、数据中心、IP Transit|
|新加坡业务|数据中心、网络互联及跨境连接|

容易混淆的运营商：

- **Telin**：印度尼西亚，Telkom Indonesia 旗下。
- **Telia**：瑞典电信运营商品牌，其原国际骨干网业务现称 Arelion。
- **Arelion**：原 Telia Carrier，提供全球 IP Transit、骨干网等服务。
    

因此，你的 Zenlayer 工单中 `AP-Singapore3 (Telin)` 指的是**新加坡与印尼 Telin 相关的接入点**，不是瑞典运营商 Telia。


|节点|城市|三字码由来|编号含义|
|---|---|---|---|
|`CAN5`|广州 Guangzhou|`CAN` 取自广州的旧英文名 **Canton**|广州 5 号站点|
|`CTU4`|成都 Chengdu|`CTU` 取自旧拼写 **C**heng**tu**，即首字母 `C` 加末尾 `TU`。现为成都双流国际机场的 IATA 代码。 [upload.wikimedia.org](https://upload.wikimedia.org/wikipedia/commons/f/f3/NLC404-01J001383-31498_%E6%B0%91%E7%94%A8%E8%88%AA%E7%A9%BA_1948%E5%B9%B49%E6%9C%9F.pdf?utm_source=chatgpt.com#page=30)|成都 4 号站点|
|`SHA5`|上海 Shanghai|`SHA` 取自 **Sha**nghai 的前三个字母|上海 5 号站点|
|`PEK2`|北京 Beijing|`PEK` 取自北京的旧英文名 **Peking**|北京 2 号站点|

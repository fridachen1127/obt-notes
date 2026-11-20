
# 学习内容

| 任务                | 备注                                      |
| ----------------- | --------------------------------------- |
| ipt视频234 kentik部分 | 操作和case明日综合整理， mitigation作业做了           |
| mobax操作           | 改配置，user session导入而不是左上角session；替换掉$和{} |
| gcsc 工作流程文档       | 了解日常遇到的问题分类和升级流程                        |


kentik文档：
1. https://zenlayer.atlassian.net/wiki/spaces/GSC/pages/2148307689/Kentik?atlOrigin=eyJpIjoiMmM5NjA4ZjM1ODc2NGE0ZWI1ZTZhMWM1MDUyNzY2ZWEiLCJwIjoiYyJ9
2. https://zenlayer.atlassian.net/wiki/x/qYAw1QI

ip工具
- https://ip-lookup.net/
- https://ping.pe/
明天补做bgp作业
# 作业 mitigation

> 从 Kentik 的 Protect > Mitigations 页面（链接见本页幻灯片脚注）中挑一条 method 为某 bhrr 的 mitigation, 找出攻击开始的时间，找出触发 mitigation 的 policy 的 condition


## 操作步骤  

- protect-mitigation，选policy, 输入bhrr
- 选active，点击policy
- 进入alert policy，点击具体name，展开activate & clear


![[IMG-20261117170204879.png]]

![[IMG-20261117170342060.png]]


![[IMG-20261117170433898.png]]

![[IMG-20261117170847548.png]]

## 结论分析 & 疑问

condition: 
- warning: 1.5g (policy也是基于此命名)
- major（比警告更严重）: 2g

日常2weeks流量情况

kentik ai 分析
This spike event features a traffic volume of **70.17 Mbits/s** directed to **103.106.190.124** in Hong Kong. The activity originates primarily from **China Telecom,CN (4134)** at **42.10 Mbits/s** and secondarily from Vietnam. The data paths traverse through the **4.cncr.idc.hkg2** device within the **as21859_s2124_HKG** site.

<mark style="background:#fff88f">为什么 Kentik 的历史图表只显示约 70 Mbps，却曾触发 1.5 Gbps 的 RTBH 策略？</mark>


![[IMG-20261117174419080.png]]

# **kentik**
## **Kentik 原理**

### **1. 产品定位与主要用途**

Kentik 是一个 SaaS（Software as a Service）服务，后端服务器和服务维护不由我们公司负责。

日常工作主要使用两个功能：

|功能|作用|应用场景|
|---|---|---|
|Traffic Visibility（流量观测）|可视化网络中的流量来源、去向和变化|流量工程、故障诊断、历史回溯|
|DDoS Defense（DDoS 防护）|识别攻击流量、定位被攻击 IP、触发告警|大流量攻击检测与自动化防护|

**流量观测的两个意义：**

- 流量工程（Traffic Engineering）：如果网络里面经常有接口跑高，需要进行调整，就需要一些可视化的东西作为指导依据。
- 故障诊断和回溯：有时候客户过了很久才来报故障，故障已经恢复了，需要通过历史记录看之前网络当中发生了什么，再根据经验推测原因。
    

**DDoS 防护：**

- Grafana 可以看到流量尖峰，但很难直接知道究竟是哪个客户 IP 被打。
- Kentik 可以通过流量观测定位被攻击 IP，并实时触发自动化告警。
- 遇到“刚才坏了，现在好了”的情况，可以检查历史 DDoS 记录。
    

### **2. RTBH：远程触发黑洞**

RTBH = Remotely Triggered Black Hole（远程触发黑洞）

黑洞路由的原理很简单，就是把指定目的的网络流量直接在设备上丢弃。

但如果只在 DC 的 CR 上黑洞：

- 可以保护内部 BB（Backbone）网络。
    
- 无法保护 DC 连接上游运营商的线路。
    

例如，一条连接 AS1299 的 100G 上联线路，即使 CR 把攻击流量丢掉，上联仍然可能被打满。

**RTBH 的处理方式：**

```
检测到客户 IP 遭受攻击
          ↓
生成黑洞路由
          ↓
携带约定的 BGP Community
          ↓
向上游运营商传递
          ↓
上游根据 Community 执行黑洞
          ↓
攻击流量提前丢弃
```

这样可以避免攻击流量继续占用我们与上游之间的线路。

扩展：RTBH 通常针对目的 IP，例如 IPv4 `/32`，正常流量也可能一起被丢弃。

### **3. FlowSpec：根据流量特征过滤**

FlowSpec = BGP Flow Specification（BGP 流量规范）

通过 BGP 传递类似 ACL 的匹配规则，让网络设备对符合特定条件的流量执行丢弃等动作。

- 有些攻击特征与正常业务相符，不能常态化配置 ACL。
    
- 等攻击发生以后再手动配置 ACL，效率太低。
    
- Kentik 可以识别攻击特征，配合自动化系统生成 FlowSpec 规则。
    
- 通过 BGP 将规则传递给网络设备，在网络入口过滤攻击流量。
    

**典型案例：扫段攻击**

攻击针对整个网段，但单个 IP 的流量不一定很大。

如果直接把整个网段黑洞，代价太大。可以使用 FlowSpec 匹配攻击流量的协议、端口或地址特征，只过滤符合规则的流量。

|对比|RTBH|FlowSpec|
|---|---|---|
|全称|Remotely Triggered Black Hole|BGP Flow Specification|
|主要依据|目的 IP / 前缀|IP、协议、端口等特征|
|BGP 传递内容|黑洞路由及 Community|流量匹配规则和动作|
|典型场景|单 IP 大流量攻击|扫段攻击、特定协议攻击|
|影响|正常流量可能一起丢弃|可保留不匹配规则的正常流量|

扩展：Spec = Specification，表示“规范、规格说明”，也出现在 API Spec、Protocol Spec 等术语中。

## Kentik 采集

### **1. 为什么不在所有设备上采集？**

如果要对流量经过的所有网络设备进行完整的可视化，最直接的办法是在每台设备的入接口采集。

但存在两个问题：

- 硬件开销：采集点越多，对设备资源的占用越大。
- 带宽成本：Kentik 是 SaaS 平台，采流数据需要通过公网发送，大量重复采流会引入很高的网络带宽开销。
    

因此，Kentik 借助 **BGP 路由表预测流量路径**，主要在网络域边界设备的入接口采集。

```
边界设备入接口采集流量
          ↓
获取设备的 BGP 路由表
          ↓
计算流量下一跳
          ↓
根据下一跳设备的路由表继续计算
          ↓
构建网络中的流量路径
```

因为路径是计算出来的，可能存在不准确或者抓不到流量的情况。

### **2. 采集技术与流量还原**

|技术|原理|特点|
|---|---|---|
|NetFlow / IPFIX|基于流记录进行采集和导出|需要维护流缓存，实时性相对较差|
|sFlow|基于数据包进行抽样|基本无状态，资源开销较小|
|Traffic Mirroring|复制完整流量|全球公网环境下成本过高|
|SNMP|获取接口计数器和接口名称|辅助校验采流还原结果|

公司内部混用 NetFlow/IPFIX 和 sFlow，因为不同厂商、型号的设备，交换芯片和特性支持存在差异。

**抽样采集：**

- 常见采样比例约为 `65535:1`，具体取决于设备。
- 不发送完整数据包，通常只截取到传输层头部。
- Kentik 根据采样比例反算流量。
- 允许一定误差，只要在可接受范围内即可。
- SNMP 获取接口计数器，用于检查采样还原的流量是否存在较大偏差。
    

### **3. DC 与 PB 的采集设计**

共同原则：主要采集网络域边界的入向流量，借助 BGP 路由表计算没有直接采集的出向流量。

![[IMG-20261117150814457.png]]

![[Pasted image 20261119153929.png]]

![[IMG-20261119153905334.png]]

| 对比     | DC 网络                   | PB（AS4229）网络         |
| ------ | ----------------------- | -------------------- |
| 主要采集设备 | CR、ECR                  | CR、ER                |
| 通常不采集  | CS                      | AR                   |
| 原因     | CS 只有默认路由，缺少完整 BGP 路由信息 | AR 虽有全表，但采集成本和资源开销较高 |
| 采集范围   | 站点采集域边界                 | 将 AS4229 按站点切分，独立采集  |
| 主要关注   | 站点流量及路径                 | 跨站点、跨洲的长途骨干链路        |

**DC 为什么不采 CS？**

CS 通常只有默认路由，没有完整 BGP 路由表，无法为基于全表的路径推算提供足够信息，因此通常排除在采集范围之外。

**PB 为什么不采 AR？**

- AR 也是全表设备，从技术上可以采集。
- PB 的流量工程主要关注长途骨干链路，这些链路更宝贵、成本更高，也更容易出现故障。
- 因此主要采集 CR、ER，通常不采 AR，减少资源占用。
    

例如：

```
客户
 │
 ▼
 AR ─── 不采集
 │
 ▼
 CR ─── 在连接 AR 的入接口采集
 │
 ▼
BB 骨干链路
```

这样 Kentik 看到的采集入口可能是 CR 连接 AR 的接口，而不是 AR 连接客户的接口。

原文强调：这是在“资源占用”和“获取信息的丰富程度”之间取得平衡。


## 操作

### 1. Kentik 登录与常用页面

#### 个性化设置

- `User → Default → Landing Page`：可以设置为 Data Explorer，减少每次登录后的操作。
- `Time Zone`：根据团队使用的监控时间统一设置。
    

原文提到 UTC，但同时说国内团队使用北京时间；两者存在差异，实际操作时需要确认 UTC 与 UTC+8，避免故障时间错位。

### 2. Data Explorer：先选 Data Sources

原文强调，通常第一步选择 Data Sources（数据源），可视化呈现方式一般最后再选择。

为什么不直接使用所有数据源？

1. 查询会非常慢。
2. 一个网络流量可能穿越多个网络域，重复采集会导致算出来的流量带宽或峰值不准，从而造成误判。
    
#### 常用选择方式

- `Device`：直接选择设备，特殊情况下使用。
- `SITE` 标签：通常使用内部定义的站点标签。
- 平台自带的 Site 分类：不一定对应内部实际的逻辑站点。
### 3. 站点选择案例：马尼拉 NL

原文示例：

- `NL`：DC 2006。
- `NL3`：DC 2007。
    

站点编号要结合产品线使用，因为不同产品线可能存在相同编号。
例如，应说“DC 的 2006”，避免只说“2006”。
在 Kentik 搜索 NL 后，可以通过 `Edit` 查看完整站点列表。
DC 2006 的 NL 又可能分成三个逻辑站点：

|逻辑站点|范围|
|---|---|
|NL 整体|整个站点|
|NL 国内|国内网络的核心设备|
|NL 国际|连接 Transit、PB 等网络的国际设备|

根据关注的范围选择对应站点。

原文提醒：实际站点往往存在非标准配置，不能认为每个站点都严格符合标准拓扑，需要结合实际设备慢慢摸索。

### 4. Filters：筛选目标流量

选择 Data Sources 后，看到的仍然是站点的总流量。

如果想看某个前缀的流量，就需要使用 Filters。

- Source：源地址。
- Destination / Dest：目的地址。
- Prefix：指定网段。

通常对于前缀，使用等于或不等于进行精确匹配，逻辑比较简单。

如果需要同时匹配多个前缀，并且这些前缀是 OR（或）关系，可以使用逗号分隔：

```text
203.0.113.0/24, 198.51.100.0/24
```

同一个 Filter Group 中还可以添加多个筛选条件。

ip/cidr位置

![[IMG-20261117174527633.png]]
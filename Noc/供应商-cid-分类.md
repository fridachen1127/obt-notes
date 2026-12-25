


https://zenlayer.atlassian.net/wiki/x/LYAhSQM

#  英语
https://zenlayer.atlassian.net/wiki/x/P4H43gI


# vendor cid

|                                     |               |     |
| ----------------------------------- | ------------- | --- |
| oss->dcim->circuit go               | 线路/设备->供应商cid |     |
| zen router->resources->link->detail | 专线            |     |
| oss->线路资源                           | 转售，pw         |     |

#  维护工单 
``
- sf
- zds

maintenance


# p1

- 电力故障（单电报障也按P1话术去报）：Cabinet Power Failure | Urgent Resolution Needed
    
- 网络中断（IPT）：Network Outage | Urgent Investigation Needed
    
- 线路中断（SDN、DF等）：Major Circuit Down | Urgent Investigation Needed

# P2 

**P2常用问题简述：（一定要写）**

- 网络中断（适用于IP网上联供应商）：Network Outage | Immediate Repair Required
- 线路中断（适用于上联供应商，专线，本地线等）：Circuit Down | Immediate Repair Required
- IP不通（适用于IP网上联供应商）：IP Unreachable | Immediate Repair Required
- 路由问题（适用于IP网上联供应商）：Routing Issue | Immediate Confirmation Required
## **P3常用问题简述：（一定要写）**

- 丢包：Packet Loss | Prompt Resolution Required
- 延时升高：Increased Latency | Prompt Resolution Required
- 路由绕路、路由限制：Route Issue | Prompt Resolution Required
- 端口问题（非中断，如入向CRC、收光弱等）：Port Ingress CRC Errors/Weak Optical Signal Detected | Prompt Resolution Required
    



# 产品线

https://zenlayer.atlassian.net/wiki/x/TgAdSgM
## ZCS

Zenlayer Connectivity Solution(ZCS)

- 纯线路类的转售（本地线、海缆、路缆、Darkfiber、楼内线等）两端都接的不是我们的设备。
- 特殊：转售的服务器或者IPT资源都不是ZCS。

在 Zenlayer 的产品线体系中，**ZCS** 的全称是 **Zenlayer Connectivity Solution**，即 **纯线路转售** 产品线。

- **核心定义**：主要为客户采购并提供第三方/海外本地运营商（如 Zayo, Lumen, Cogent, Arelion, EXA 等）的物理或逻辑线路。
- **“纯线路转售”的核心特征**：
    
    - **两端不接自研设备**：线路的两端通常直接连入客户自备的设备或机柜，**不经过 / 不接入 Zenlayer 的自有骨干设备（如 SDN/OTN）**。
    - **黑盒/通道化**：Zenlayer 在此业务中不部署中间交换机或路由器，内部监控系统无法直接感知链路的实时状态，故障排查与恢复主要依赖客户侧提供端口/收光状态，并由 Zenlayer NOC/MO 推动底层供应商（Carrier/ISP）定位与抢修。
- **ZCS 内部包含的线路类型**：
    
    1. **裸纤 / 暗光纤（Dark Fiber）**：直接租用未点亮的物理纤芯，客户在两端自备光设备点灯。
    2. **一层专线 / 波长服务（Layer 1 / Wavelength）**：基于 DWDM 波分系统提供的波长物理通道（如 10G / 100G / 400G），低时延且物理隔离。
    3. **二层专线（Layer 2 Ethernet）**：运营商以太网口交付的点到点电路（EPL/EVPL）。
    4. **按路由跨度划分**：涵盖机房间连接（Campus / Metro Connect）、同城专线（Metro）、跨城市长途（Longhaul）、以及跨国/国际海缆专线（International Circuit / 定制化海缆拼接）。






线路状态、网络路径、路由、丢包、延迟、Flap、相关告警以及底层运营商或传输资源等方面的排查。

**尽可能的描述故障现象是什么，尽可能提供故障相关日志或者T1的排查结果等（MTR-我们可以自己测；线路两端的收发光；相关线路抖动的监控图等），不要把客户客户报障原封不动的粘贴复制给我们，至少要进行一次判断。并且告知我们需要供应商做什么，如优化路由，调整上联，定位丢包原因等等。恢复类故障需要供应商RFO/RCA报告等。**


- 网络中断（适用于IP网上联供应商）：Network Outage | Immediate Repair Required
    
- 线路中断（适用于上联供应商，专线，本地线等）：Circuit Down | Immediate Repair Required
    
- IP不通（适用于IP网上联供应商）：IP Unreachable | Immediate Repair Required
    
- 路由问题（适用于IP网上联供应商）：Routing Issue | Immediate Confirmation Required

---

- 丢包：Packet Loss | Prompt Resolution Required
    
- 延时升高：Increased Latency | Prompt Resolution Required
    
- 路由绕路、路由限制：Route Issue | Prompt Resolution Required
    
- 端口问题（非中断，如入向CRC、收光弱等）：Port Ingress CRC Errors/Weak Optical Signal Detected | Prompt Resolution Required

# 设备失联


在网络运维与数据中心运营（NOC / IDC）场景下，**“设备失联”**（Device Unreachable / Device Offline / Outage）通常指网管监控系统、运维人员或业务平面无法与目标网络设备（路由器、交换机、防火墙、服务器等）建立通信。

设备失联在**监控告警、管理平面、业务数据平面、机房物理现场**四个维度具有明显的表现特征：

### 一、监控与告警层面的表现（最先察觉）

1. **ICMP 拨测中断（Ping Down / 100% Packet Loss）**
    
    - 监控系统（如 Flashcat、夜莺、Zabbix、AIOP 等）对设备管理 IP、Loopback IP 或业务 IP 的 Ping 检测连续超时，丢包率达到 100%。
2. **SNMP 轮询超时（SNMP Timeout / No Response）**
    
    - 监控平台无法继续采集设备运行指标（CPU、内存、温度、端口流量、接口状态、光功率等），相关指标图形出现“断点”或直接留白。
3. **动态路由协议/邻居会话全部 Down（BGP / OSPF / IS-IS Session Down）**
    
    - 与该设备互联的上下游核心设备（PE/CR/RR）上，直连或多跳的 BGP、OSPF、IS-IS 邻居状态从 `Established/Full` 变为 `Down/Idle/Active`。
4. **大面积端口/链路失联级联告警（Cascade Link Down / LOS）**
    
    - 对端直连设备批量上报物理端口 Down、收无光告警（Loss of Signal, LOS）或 LACP 聚合链路降级。
5. **日志（Syslog / Telemetry）突然中断**
    
    - 集中日志平台上该设备的实时日志推送彻底停止，最后时刻可能记录有异常重启前兆、电压异常、内存耗尽或 Kernel Crash 信息。

### 二、管理平面与远程接入层面的表现

1. **带内（In-band）登录失败**
    
    - 通过 SSH / Telnet / Web 界面连接设备管理 IP 时，提示 `Connection timed out`（超时）或 `No route to host`（无路由可达）。
2. **带外（Out-of-band / Console / IPMI / iDRAC）响应异常**
    
    - **完全失联（连带外也断）**：若机房机柜整体断电，或带外管理网交换机故障，带外管理口/Console Server 同样无法连通。
    - **带内断但带外可连（假死/系统卡死）**：如果带外能够登录但命令行无响应、卡在 Grub/Boot 引导界面、或屏幕上持续打印 `Kernel Panic / Core Dump / Watchdog Reboot`，说明是操作系统/控制平面崩溃。

### 三、数据平面与业务层面的表现

1. **业务端口流量断崖式归零（Traffic Drop to Zero）**
    
    - 设备承载的公网出口、骨干专线、客户端口出入向流量瞬间跌至 0 Gbps。
2. **路由黑洞或路径中断（Blackhole / Route Convergence）**
    
    - **Traceroute / MTR**：路径追踪在失联设备的上一跳发生中断（显示为连续 `* * *`）。
    - **若有冗余保护（如 ECMP / FRR）**：流量会触发全网路由重新收敛切至备用链路，但可能伴随短时间丢包或备用链路拥塞跑满。
3. **客户业务中断报障**
    
    - 承载在该设备上的裸金属（BMC）、云主机（ECP）、IP Transit、SDN 专线直接瘫痪，客户发起 Network Outage / Circuit Down / IP Unreachable 等高优先级报障。

### 四、物理层与机房现场层面的表现

1. **指示灯异常**：
    
    - **整机断电**：电源指示灯（PWR）及面板所有接口灯全灭，设备静音（风扇停转）。
    - **硬件/风扇故障**：STATUS / ALM 告警灯变为**琥珀色闪烁或红色常亮**。
    - **光纤/链路断**：面板端口只有绿色电源灯，但 Link/ACT 灯熄灭（无光信号）。
2. **机房供电异常**：
    
    - 机柜 PDU 跳电、双路供电中断，同机柜或同排多台设备同时失联。

### 五、常见原因对照表（便于快速定界）

表现特征

高频根因

建议排查手段

**同机柜/多台设备同时失联**

机房电力故障、PDU 跳电、上联汇聚设备宕机

联系机房现场查看动力/PDU与指示灯状态

**仅单台设备失联，带内外全不通**

双电源模块损坏、主板硬件损坏、电源线松脱

安排 Onsite 现场工程师检查硬件供电

**设备无响应，但对端端口依然 Up**

设备控制平面卡死（CPU 100% / Deadlock）、管理 ACL 误配封堵

检查带外 Console 终端，尝试重启或恢复配置

**设备 Ping 不通，对端端口也 Down**

上联光缆物理中断、光模块损坏、传输设备故障

检查对端端口光功率（Rx/Tx），报障线路供应商
# 线路中断，网络中断
## 一、线路中断与网络中断的核心区别

| 维度       | 线路中断（Circuit Down / Line Down）                                        | 网络中断（Network Outage / Interruption）                                           |
| -------- | --------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| **所属层级** | 偏物理层、数据链路层（L1/L2）                                                     | 主要体现为网络层及以上（L3+）的通信不可用                                                        |
| **关注对象** | 单条物理链路、传输通道或专线                                                        | 端到端通信、网络服务及业务可用性                                                              |
| **影响范围** | 特定线路或电路                                                               | 客户、网段、节点、区域甚至全网                                                               |
| **典型成因** | 光缆中断（Fiber Cut）  <br>光模块故障  <br>端口物理 Down  <br>波分传输中断  <br>交叉连接（XC）脱落 | 设备宕机  <br>BGP/OSPF 路由异常  <br>DDoS 导致带宽饱和  <br>ACL/VLAN 配置错误  <br>无可用备用路径的线路中断 |
| **监控现象** | Port Down  <br>LOS（Loss of Signal）  <br>Rx/Tx 光功率异常  <br>底层传输告警       | 端到端 Ping 不通  <br>节点失联  <br>目标网段丢包 100%  <br>TCP 连接超时  <br>业务不可达               |
| **排查方式** | 检查端口状态  <br>检查光模块收发光  <br>检查跳线及光路  <br>联系运营商断测                        | 双向 MTR/Traceroute  <br>检查 BGP 邻居  <br>核对路由表及转发表  <br>检查设备负载及安全策略              |
| **业务影响** | 取决于冗余保护及切换情况                                                          | 受影响范围内的网络通信不可用                                                                |
| **恢复方式** | 更换模块、跳线或设备  <br>修复光缆及传输通道                                             | 流量切换、路由调整、策略修复、设备恢复等                                                          |

## 二、两者的逻辑关系

|故障场景|线路中断|网络中断|原因|
|---|:-:|:-:|---|
|单线接入，光缆被挖断|✅|✅|无备用路径|
|主备线路同时中断（双断）|✅|✅|所有可用路径失效|
|双上联中一条中断，切换成功且无丢包|✅|❌|备用线路正常承载流量|
|ECMP 一条成员链路中断，剩余路径正常承载|✅|❌|多路径冗余保护|
|备用线路中断，主线路正常|✅|❌|业务仍通过主线路转发|
|BGP 邻居 Down，目标路由全部撤销|❌|✅|控制平面异常|
|错误配置黑洞路由（Blackhole）|❌|✅|流量被主动丢弃|
|ACL 错误拦截全部目标流量|❌|✅|安全策略异常|
|DDoS 打满带宽，业务完全不可达|❌|✅|网络资源耗尽|
|所有线路及网络服务正常|❌|❌|正常运行|

> 冗余切换过程中仍可能发生短暂的网络中断，具体取决于故障检测、协议收敛及备用路径容量。

## 三、实际运维与 SLA 影响

|维度|线路中断|网络中断|
|---|---|---|
|**故障定位依据**|Circuit ID（CID）、设备、接口、A/Z 端|源/目的 IP、客户资源、网段、节点、业务|
|**报障对象**|Carrier、ISP、IDC、现场工程师|NOC、网络工程师、对应产品线 T3 团队|
|**处理优先事项**|确认线路状态、冗余情况及报障|优先恢复业务、切流、缩小影响范围|
|**工单标题示例**|`[SIN1-FRA2]-Circuit Down`|`[SIN1]-Network Outage`|
|**恢复判定**|线路恢复、端口正常、光功率及连通性正常|端到端通信及客户业务恢复|
|**SLA 指标**|Circuit Availability（线路可用性）|Network Availability（网络可用性）|
|**Downtime 计算**|根据具体电路的 SLA 条款计算|根据约定的网络服务不可用时间计算|
|**根因报告**|供应商 RFO、光缆故障原因等|RCA、影响范围、恢复过程及改进措施|

## 四、相关术语区分

|英文|中文|关注对象|
|---|---|---|
|Port Down|端口中断|设备接口|
|Link Down|链路中断|相邻设备间的链路|
|Circuit Down|线路中断|特定电路或传输通道|
|BGP Session Down|BGP 会话中断|BGP 邻居关系|
|Network Outage|网络中断|网络通信可用性|
|Service Outage|业务中断|客户实际使用的服务|
|Network Degradation|网络质量劣化|丢包、延迟、抖动、吞吐量下降|
|Loss of Redundancy|冗余丢失|网络保护能力下降|

**核心判断标准**

- **线路中断**：某条线路是否仍然可用？
- **网络中断**：源地址与目的地址之间是否仍然能够通信？
- **业务中断**：客户是否仍然能够正常使用服务？

三者分别描述不同的故障对象，在 NOC 处理中需要分别确认。


# 分类


1. 丢包问题排查；
    
2. 延迟升高问题排查；
    
3. 网络中断问题排查；
    

4. 端口Down问题排查；
    
5. 路由异常问题排查；
6. BGP邻居异常问题排查；
    

7. 设备状态异常排查；
    
8. 基础链路质量分析；
    
9. 常见网络故障恢复操作。

## origin


| Origin 类型               | 触发主体             | 核心触发场景                       | 是否需注意去重                             |
| ----------------------- | ---------------- | ---------------------------- | ----------------------------------- |
| **Alert**               | 监控系统             | 核心端口 Down、硬件异常、高延时丢包需人工修复/报障 | 若同事件多个告警只开一个主 FE                    |
| **Customer**            | 客户 / T1 升级       | 客户报障业务受影响、客户要求故障原因溯源         | **需查重**：若已有 Alert FE 则直接关联          |
| **Internal Team**       | 内部团队（架构/SRE/安全等） | 内部巡检发现隐患、变更后遗留异常、非告警类技术需求    | 内部跨部门协同推进                           |
| **Vendor Notification** | 运营商 / IDC 供应商    | 供应商发来主动中断通知、海缆故障通报、要求我方协查    | **需查重**：若已有 Alert/Customer FE 则直接关联 |


# 一、产品线（Product Line）

## 1. 公网及互联网接入

|产品线|故障范围|
|---|---|
|**Zenlayer IP Transit(IPT)**|① IPT产品线设备和硬件  <br>② IPT产品上联故障  <br>③ 骨干本地线、专线等两端直接接IPT设备的（不过OTN、SDN）  <br>④ 直接接IPT产品线最后一公里线路  <br>⑤ IPT上联或者接SDN、OTN、DWDM端口流量跑高  <br>  <br>**特殊：**一些PNI接在了SDN PE上，实际上是给IPT用的，如果是这个PNI中断算IPT的故障。|
|**Resold IP Transit**|① 纯转售的IPT线路|

## 2. 软件定义网络及广域网

|产品线|故障范围|
|---|---|
|**Zenlayer Cloud Networking(SDN)**|① SDN产品线设备和硬件  <br>② 两端直连SDN的骨干线路故障（包括本地线、楼内线、海缆、路缆、Darkfiber等）  <br>③ SDN直连云的线路或者云厂商  <br>④ SDN接客户的最后一公里线路  <br>⑤ SDN骨干流量跑高  <br>⑥ SDN平台或者控制器的问题|
|**Zenlayer Cloud WAN(SDWAN)**|① SDWAN产品线的一切故障|

## 3. 光传输及线路连接

|产品线|故障范围|
|---|---|
|**Zenlayer Optical Transport Network(OTN)**|① OTN产品线设备和硬件  <br>② 直连OTN设备的本地线、专线故障  <br>③ 直连OTN的最后一公里线路|
|**Zenlayer Connectivity Solution(ZCS)**|① 纯线路类的转售（本地线、海缆、路缆、Darkfiber、楼内线等）两端都接的不是我们的设备。  <br>  <br>**特殊：**转售的服务器或者IPT资源都不是ZCS。|

## 4. 服务器及云计算

|产品线|故障范围|
|---|---|
|**Zenlayer Bare Metal Cloud(BMC)**|① BMC产品线设备和硬件  <br>② BMC产品线服务器或者线路故障  <br>③ BMC网内、上联、接其他产品线的端口故障或者流量跑高  <br>④ BMC网内的网络问题  <br>⑤ VOB相关设备和服务器故障|
|**Zenlayer Managed Hosting(MHS)**|① MHS产品线设备和硬件  <br>② MHS网内线路故障  <br>③ MHS的服务器  <br>④ MHS上联故障，故障端在MHS这一侧  <br>⑤ MHS上联或者网内流量跑高|
|**Zenlayer Virtual Machines(ECP/ZEC/Easystack)**|① ECP产品线设备和硬件  <br>② ECP网内、上联、接其他产品线的端口故障或者流量跑高  <br>③ ZEC和Easystack相关的一切故障|

## 5. 数据中心基础设施

|产品线|故障范围|
|---|---|
|**Zenlayer Colocation(COLO)**|和机房相关的一切故障（比如机柜掉电，机房温度异常，机房告警，机房风火水电等）|

## 6. 安全及内容分发

|产品线|故障范围|
|---|---|
|**Zenlayer DDoS Protection(ZDP)**|DDoS产品线的一切故障|
|**Zenlayer Edge Computing Network(CDN)**|CDN产品线的一切故障|

## 7. 管理平台

|产品线|故障范围|
|---|---|
|**Zenlayer Zenconsole(Console)**|Console平台相关的一切故障（判断方式详情见 Young Huang 的培训视频）  <br>[20260826培训记录](https://zenlayer.atlassian.net/wiki/spaces/~712020dcf24655066446d1912ea03933a98d86/pages/14101974540)  <br>[console平台问题排查解析](https://zenlayer.atlassian.net/wiki/spaces/~712020dcf24655066446d1912ea03933a98d86/pages/12400820365)|


# 二、故障现象（Fault Symptoms）

## 1. 节点及设备可用性

|故障现象|原文说明|
|---|---|
|**POP Loss**|节点失联（所有节点失联都要选择这个，包括单上联线路中断）|
|**Device Loss/Restart**|设备失联或者重启（节点未失联，非电力问题导致的单台或者多台设备出现重启/失联）|

## 2. 物理链路及端口

|故障现象|原文说明|
|---|---|
|**Flap**|线路频繁中断抖动（注意：Flap只的是线路中断的抖动，不是Jitter这个单词，Jitter更多指代延时抖动，如果是延时有变化一律选择Latency Increase）|
|**CRC Error**|端口CRC问题|
|**Optical Signal Abnormal**|线路收发光异常|

## 3. 网络质量及带宽

|故障现象|原文说明|
|---|---|
|**Packet Loss/Latency Increase**|丢包和延时升高（这里要注意：非公网大面积丢包/非多条海缆同一时间出现抖动、丢包等）|
|**Bandwith Issue**|带宽问题（包括流量跑高，有限速等）|

## 4. 网络协议及配置

|故障现象|原文说明|
|---|---|
|**BGP Issue**|BGP故障（线路正常，比如路由超限，BGP协议本身出现故障）|
|**MTU Issue**|MTU配置导致的问题|

## 5. 设备及硬件

|故障现象|原文说明|
|---|---|
|**Hardware Issue**|设备硬件问题（电源模块、CPU、内存、硬盘、风扇等，设备板卡故障除外）|
|**Line Card Issue**|设备板卡故障（指设备没有重启，但是板卡重启或者板卡故障导致大面积客户端口有中断或者BGP等协议有中断导致客户业务中断）|
|**Device Temperature Abnormal**|设备温度异常（单设备温度异常）|
|**Server Issue**|服务器故障|

## 6. 机房电力及环境

|故障现象|原文说明|
|---|---|
|**Rack Power Loss**|机房机柜掉电（机房电力问题导致，如机柜单电或者双电问题）|
|**Cooling Abnormal**|机房温度异常（影响2台以上的设备-包括2台，出现温度告警）|

---

# 三、故障原因（Fault Cause）

## 1. 外部供应商（Vendor）

|故障原因|原文说明|
|---|---|
|**Direct Vendor Issue**|直连供应商网内的一切供应商问题导致的故障，包括转售的。|
|**Non-directly Vendor Issue**|远端非直连供应商或者对端网络异常导致。|

## 2. 自有设备及物理设施（Device / Hardware / Link）

|故障原因|原文说明|
|---|---|
|**Zenlayer Device Issue**|我们自己网内设备故障导致，这里包括板卡故障。|
|**Zenlayer Hardware Issue**|我们自己设备如电源模块、CPU、内存、端口模块等硬件故障。|
|**Zenlayer Link Issue**|我们自己拉取的尾纤、楼内线发生故障。|

## 3. 网络容量及流量攻击（Capacity / DDoS）

|故障原因|原文说明|
|---|---|
|**Zenlayer Capacity Issue**|我们自己骨干流量跑满导致的故障，微突发也可以选择这个。（客户自己线路跑满不算）|
|**DDoS**|指我们自己的上联或者网内骨干/互联被打满。|

## 4. 人为操作、配置及路由调整（Operation / Configuration）

|故障原因|原文说明|
|---|---|
|**Zenlayer Human Error**|我们内部人为故障。|
|**Zenlayer Configuration Issue**|配置错误导致客户的故障（比如给客户带宽设置错了）|
|**Routing Optimization**|路由调整。比如我们给客户公网进行优化。|

## 5. 控制器及平台（Controller / Platform）

|故障原因|原文说明|
|---|---|
|**Controller or Platform Issue**|平台问题，比如Console类的。|

## 6. 客户侧（Customer）

|故障原因|原文说明|
|---|---|
|**Customer Reason**|客户承认自己的问题导致，或者供应商告知是客户侧的问题导致。|

## 7. 未知原因（Unknown）

|故障原因|原文说明|
|---|---|
|**Unknown Cause**|没有定位出是哪里的问题，故障自行恢复。（无法知晓RFO的小故障，大故障需要定位根因，这里包括报障供应商，但是供应商没有查出来异常）。|

---

共 **13 个产品线、15 种故障现象、13 种故障原因**。仅新增辅助分类标题及表格排版，保留原文措辞、英文拼写及特殊情况说明。

#  az端

AZ 端是无向的，方便检索
也就是，  
A = Z  
B = Y  
C = X
有的，就是比如 AZ 代表“端到端”的两个端，BY 代表最后一公里（xc/楼内线），CX 代表最后十公里（本地线/local-loop）
越靠近字母表中心代表越远离最终客户
这是个通用表示法，不只是在 SDN 的 zenrouter 上

| 端   | 线路id | 靠近客户程度 |
| --- | ---- | ------ |
| az  | cc   | cus    |
| by  | xc   | 1km    |
| cx  | ll   | 10km   |

# 线路id


https://zenlayer.atlassian.net/wiki/x/HAADDQM

背景：客户对于SDN线路报障会提供各种各样的CID，Support需要根据这些CID去查询确认对应产品线，及供应商信息，好做进一步处理。

不同的线路ID，对应怎么查

不同线路ID查询流程：

1、dcc-xxxxx：一般是内部Private Line，SDN专线，登录zenrouter平台，即可查看线路状态及相关信息；

2、dll-xxxxxx：一般是非转售的Local Loop，dark fiber，direct line；在OSS--线路资源--客户线路，根据dll的ID，可以查询线路A/Z信息，及线路供应商/WO等相关信息；

3、dxc-xxxxx：一般是非转售的cross connect，查询方案同上； 或DCIM--线路管理--跳线查询；

4、CODC/KUL2/PL-100704：内部线路编号，在OSS--DCIM--专线上，查询线路相关信息；

转售：

5、tcc-xxxxx：一般是转售Private Line，通过OSS--线路资源--客户线路可查询到供应商/WO相关信息；

6、tll-xxxxxx：一般是转售的Local Loop，dark fiber，direct line，同dll查询流程；

7、txc-xxxxx：一般是转售的cross connect，同dxc查询流程；

8、ZEN/006929/LAX2/DFW1/IPL-001：L1/IPT转售线路，以ZOOM资源主要代表，在OSS--线路资源--Master Circuit进行查询线路相关信息。

特殊：

8、ZL-32767-20240311-5，客户直接提供订单号，OSS查询复杂；

9、22264703，客户提供供应商CircuitId，OSS需要CircuitGo多级查询，才能确认是否该客户使用；

10、CUG-ZL-CUHK-SG/MS-CUHK-3，客户提供客户内部线路，现有平台无法查询，通过表格单独记录；

通过AI实现的目的是什么--思考/价值

1、规范数据查询渠道，原不同CID有多种查询方式；

2、明确报障CircuitID标准；

3、数据层管理，方便配合后续其他AI插件开发；自动化流程链条其中一环

# 转售类型

除了纯线路转售，还有哪些转售类型？

在 Zenlayer 的业务、BSS 采购与故障分类（如 FE 2.0 规范）中，转售（Off-Net / Resale）通常指**为满足客户特定需求而向第三方采买的非自有资源**。除了 ZCS 纯线路外，主要还有以下几类转售：

#### 1. 公网带宽转售（Resold IP Transit / DIA）

- **是什么**：直接向海外 Tier-1 / 本地 ISP 采买互联网公网出口（IPT）或办公楼专线互联网接入（DIA）转售给客户。
- **与 ZCS 的区分**：在故障分类和产品归属上，纯转售的公网带宽独立归类为 `Resold IP Transit`，而不属于 ZCS。

#### 2. 机房与物理空间转售（Colocation / XC 转售）

- **是什么**：在非自建或第三方数据中心（如 Equinix、Digital Realty、KIO 等），根据客户要求代采：
    
    - **机柜与电力**（Rack Space & Power）；
    - **机房内物理跳纤**（Cross Connect / XC 转售）；
    - **机房现场运维代维服务**（Remote Hands）。

#### 3. 硬件与算力资源转售（Resold Server / Third-Party BMC / MHS）

- **是什么**：当 Zenlayer 某些偏远边缘节点没有自营裸金属（BMC）库存，或客户需要特殊配置的物理机时，向当地第三方 IDC/服务器供应商代采并转售的裸金属服务器（Bare Metal）或托管服务器（Managed Hosting）。

#### 4. 三方交换中心与云平台端口转售（Fabric / IX Port 转售）

- **是什么**：转售第三方 Internet Exchange（如 DE-CIX、AMS-IX、Equinix Fabric、Megaport 等）的公有对等端口（IX Port）或互联端口资源。

#### 5. 商业层面的渠道转售模式（Partner / Reseller 模式）

- 除了**产品/资源层面的转售**，在商务模式上还有 **渠道转售（Reseller Partner）**：即合作伙伴（Partner）按折扣价打包买断 Zenlayer 的全线自营资源（如云主机 ZEC、裸金属 BMC、SDN 云网等），再自主加价转售给其下游的终端子客户。
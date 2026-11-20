

# 开会

1. salesforce及时关单，方便其他同事分析数据
2. cid-资源，流量监控图
# 作业
## 1 bmc重启

https://zenlayer.atlassian.net/wiki/spaces/GSC/pages/12234948793/BMC
### 1.1 bops查询失败

| 教程步骤                                                                    | 工具      | 截图                             | 结果                         |
| ----------------------------------------------------------------------- | ------- | ------------------------------ | -------------------------- |
| 如BOPS显示设备出现预下线提示，升级SRE询问预下线原因，是否可以取消预下线状态进行操作                           | bops    | ![[IMG-20261113101520586.png]] | 查询无结果，无预下线提示               |
| BMC重启为高危操作，反复核实确认设备信息（SN,IP）以及归属，防止人为事故产生。此操作时，建议同时长ping操作服务器IP，以确认操作进度 | 无       | 无                              | sn序列号在产品上，ip是确认客户提供的ip是否正确 |
|                                                                         | 命令行ping | ![[IMG-20261113102156476.png]] | time out 丢包100%            |
| 涉及重启需求，应通过BOPS进入IPMI查看服务器所处状态，截图客户确认后方可操作                               | bops    | 同1                             | bops无ipmi信息                |

### 1.2 其他替代查询
- grafana bmc - ip usage 
·
![[IMG-20261113103533301.png]]

- oss-bmc

![[IMG-20261113103647703.png]]


## 2 操作换机


- 需求处理类-操作流程-换机, https://zenlayer.atlassian.net/wiki/spaces/GSC/pages/12234195855/BMC
- 指导手册, https://zenlayer.atlassian.net/wiki/spaces/GSC/pages/10398826744/BMC?xpis=eyJicmlkZ2UiOiJzbWFydExpbmtzIiwiaWQiOiIxNzk0NTM1MjU0NzIxIiwic291cmNlIjoiY29uZmx1ZW5jZSJ9
- 需求处理-bmc查询类-设备硬件查询, https://zenlayer.atlassian.net/wiki/spaces/GSC/pages/12234883245/-BMC

### 2.1 bops查zone

![[IMG-20261113104333412.png]]

SEL2D


### 2.2 oss 开wo

oss-交付任务-右上角新建BMC VIP Post-sale Replacement/ BMC Self-Service Post-sale Replacement


![[IMG-20261113104740866.png]]

输入ip，zone，客户名称。查询没有结果

![[IMG-20261113105133012.png]]


### 2.3 查库存

- oss-idc资源-设备管理，根据换机具体类型和详细信息进一步筛选
- grafana bmc - bmc - pub tools - sever detail by label：区域库存，装机来源

![[IMG-20261113110010171.png]]

![[IMG-20261113110119515.png]]


![[IMG-20261113110512933.png]]


# MTR：工作原理、结果分析与故障排查

## 1. 基础概念

MTR（My Traceroute）结合 Ping 和 Traceroute，持续探测数据包经过的路由器，统计每一跳的丢包率和往返延迟（RTT）。

| 工具         | 作用                 | 局限性                   |
| ---------- | ------------------ | --------------------- |
| Ping       | 测试目的 IP 的连通性、延迟和丢包 | 无法展示中间路径              |
| Traceroute | 通过 TTL 递增识别沿途路由器   | 默认探测次数少，结果可能不收敛       |
| MTR        | 持续逐跳探测，统计路径质量      | 中间节点可能因 ICMP 限速出现虚假丢包 |

MTR 适用于网络不通、延迟升高、丢包和抖动等问题的初步定位。

## 2. 工作原理：TTL 与 ICMP

### 2.1 TTL 逐跳探测

TTL（Time To Live）是 IP 报文头部的字段，每经过一台路由器减 1，归零后路由器通常丢弃报文并返回 ICMP 超时消息。

```
Source
   |
   | TTL = 1
   v
Router 1 ── ICMP Time Exceeded ──> Source
   |
   | TTL = 2
   v
Router 2 ── ICMP Time Exceeded ──> Source
   |
   | TTL = 3
   v
Router 3 ── ICMP Time Exceeded ──> Source
   |
   v
Destination
```

工作过程：

1. 源主机发送 TTL=1 的探测包，第一台路由器将 TTL 减至 0。
    
2. 路由器丢弃报文，通常返回 ICMP Time Exceeded（Type 11）。
    
3. 源主机根据返回报文识别中间路由器 IP，并计算 RTT。
    
4. TTL 逐次增加到 2、3、4……，逐跳发现路径。
    
5. MTR 持续重复探测，形成各跳的延迟与丢包统计。
    

### 2.2 ICMP、UDP、TCP 探测

|探测方式|英文全称|特点|
|---|---|---|
|ICMP|Internet Control Message Protocol|MTR 默认使用 ICMP Echo Request|
|UDP|User Datagram Protocol|Linux Traceroute 常用高位 UDP 端口|
|TCP|Transmission Control Protocol|可使用 TCP SYN 探测指定业务端口|

- Windows `tracert` 默认使用 ICMP Echo Request。
    
- Linux `traceroute` 通常默认使用 UDP。
    
- MTR 默认使用 ICMP，也支持 `-u` UDP 和 `-T` TCP。
    
- 三种探测方式在发现中间路由器时，主要依赖 ICMP TTL 超时报文。
    

不同探测协议可能受到不同 ACL、防火墙和负载均衡策略的影响。

## 3. MTR 输出字段

```
Host                 Loss%  Snt  Last  Avg  Best  Wrst  StDev
1. 192.168.1.1         0.0%  100   1.2  1.5   1.0   3.0    0.4
2. 10.0.0.1           70.0%  100   4.0  4.5   3.0   8.0    1.2
3. 203.0.113.1         0.0%  100  12.0 13.0  11.0  18.0    1.5
4. 198.51.100.1        0.0%  100  20.0 21.0  19.0  25.0    1.4
```

模拟数据，RTT 单位为 ms。

|字段|英文原词|含义|
|---|---|---|
|Host|Host|每跳路由器 IP / 主机名|
|Loss%|Packet Loss|探测响应丢失率|
|Snt|Sent|发送探测次数|
|Last|Last|最近一次 RTT|
|Avg|Average|平均 RTT|
|Best|Best|最低 RTT|
|Wrst|Worst|最高 RTT|
|StDev|Standard Deviation|RTT 标准差，反映延迟波动|

### DNS 反向解析

DNS（Domain Name System）反向解析通过 PTR（Pointer）记录，将 IP 地址转换为主机名。

例如：

```
203.0.113.1 → ae1.lax.example.net
```

可能推测：

- `ae1`：聚合接口。
    
- `lax`：洛杉矶节点。
    
- `example.net`：网络所属域名。
    

主机名由运营商自行命名，不保证准确反映实际位置或设备类型。必要时结合 ASN 和 BGP 信息确认。

### 报告时间与时区

|标识|含义|
|---|---|
|`+0000` / `Z`|UTC|
|`+0800`|UTC+8，北京时间|

分析历史故障时，需要将 MTR 报告时间与 Grafana、接口监控和客户报障时间对应。

## 4. Control Plane 与 Data Plane

为什么中间节点显示 80% 丢包，最后一跳却是 0%？

|对比|Control Plane（控制平面）|Data Plane（数据平面）|
|---|---|---|
|作用|处理控制报文、路由协议及 ICMP 差错报告|转发正常业务数据包|
|限制|可能受到 CoPP 限速|通常通过专门的转发机制处理|
|对 MTR 的影响|可能不回应部分探测|仍然可以正常转发业务流量|

CoPP（Control Plane Policing）是控制平面保护机制，通过限制送往控制平面的报文速率，避免路由器 CPU 过载。

因此：

- 中间路由器没有回应 ICMP，不代表它无法正常转发数据。
    
- 中间节点高 Loss% 可能是 ICMP 限速造成的虚假丢包。
    
- 中间节点 RTT 高，也可能是控制平面响应慢。
    
- 部分节点可能不回应探测，显示为 `???`。
    
- MPLS（Multiprotocol Label Switching）等技术可能使部分中间设备不可见。
    

## 5. 丢包与延迟判断

### 5.1 丢包：先看末跳，再从下往上分析

|现象|可能原因|判断|
|---|---|---|
|中间节点高 Loss%，末跳 0%|ICMP 限速、CoPP|通常不代表实际转发丢包|
|中间节点显示 `???`|不回应 ICMP、过滤、限速|不能直接判断故障|
|末跳持续丢包|路径、回程或目标主机异常|需要进一步验证|
|多个后续节点持续丢包|可能存在共同路径问题|结合双向 MTR 定位|

示例：

```
Hop 3    Loss 60%
Hop 4    Loss 60%
Hop 5    Loss 50%
Hop 6    Loss 40%
Hop 7    Loss 40%
Hop 8    Loss 40%  ← Destination
```

分析逻辑：

1. 先看末跳：40% 丢包，说明端到端探测存在异常。
    
2. 从下往上看：寻找丢包持续出现的范围。
    
3. 中间节点多出来的 Loss%，可能是 ICMP 限速。
    
4. 中间节点 Loss% 不能直接相加。
    
5. 样本少不收敛，建议发送 50～100 个探测包。
    
6. 索要反向 MTR，结合去程与回程判断。
    

末跳丢包也可能由目标主机对探测报文限速造成，不能仅凭 MTR 确定业务丢包。

### 5.2 延迟：关注 RTT 是否持续升高

|现象|可能解释|
|---|---|
|某跳 RTT 高，后续恢复|路由器控制平面响应慢|
|RTT 升高并持续到终点|远距离链路、绕路、拥塞等|
|跨洲链路 RTT 明显增加|可能是正常物理传播延迟|
|StDev 较高|RTT 波动较大，需要结合终点和业务判断|

例如，从伦敦到纽约跨越大西洋，RTT 明显增加可能是正常传播延迟。

## 6. 非对称路由与双向 MTR

非对称路由（Asymmetric Routing）指去程和回程经过不同的网络路径。

```
A → Z（去程）
A ── Zenlayer ── Zayo ── Z

Z → A（回程）
Z ── NTT ── Zenlayer ── A
```

- RTT（Round Trip Time）包含去程和回程时间。
    
- 去程探测经过某台路由器，返回的 ICMP 报文可能经过另一条路径。
    
- 某跳出现高延迟或丢包，不一定说明该跳的去程链路异常。
    
- 分别执行 A→Z、Z→A 的 MTR，有助于缩小故障范围，但不一定能精确定位某条物理链路。
    

如果目标是 Google 等公共服务，通常无法直接获取反向 MTR，可以结合其他探测点、外部故障报告和运营商监控辅助判断。

## 7. 常用命令与缩写记忆

### 7.1 参数对照表

|参数|英文原词 / 记忆词|作用|
|---|---|---|
|`-r`|Report|输出静态报告|
|`-w`|Wide Report|宽格式显示，减少主机名截断|
|`-c`|Count|指定探测次数|
|`-n`|No DNS|禁止 DNS 反向解析|
|`-b`|Both|同时显示 IP 和主机名|
|`-z`|AS Lookup|显示 AS 编号|
|`-4`|IPv4|强制使用 IPv4|
|`-6`|IPv6|强制使用 IPv6|
|`-u`|UDP（User Datagram Protocol）|使用 UDP 探测|
|`-T`|TCP（Transmission Control Protocol）|使用 TCP SYN 探测|
|`-P`|Port|指定目的端口|
|`-h`|Hops|指定最大跳数|
|`-v`|Version|显示版本信息（部分版本使用 `-V`）|

英文列主要用于辅助记忆。部分为功能概括，例如 `-z` 的 AS Lookup，并非参数字母的正式展开。

### 7.2 常用命令组合

|命令|作用|
|---|---|
|`mtr 8.8.8.8`|基础实时探测|
|`mtr -rwzc 100 8.8.8.8`|100 次探测，宽格式静态报告，显示 ASN|
|`mtr -b 8.8.8.8`|Both，同时显示 IP 和主机名|
|`mtr -n 8.8.8.8`|No DNS，关闭反向解析|
|`mtr -4 8.8.8.8`|IPv4 探测|
|`mtr -6 2001:4860:4860::8888`|IPv6 探测|
|`mtr -u 8.8.8.8`|UDP 探测|
|`mtr -T -P 443 8.8.8.8`|TCP + Port，测试 TCP 443 端口|

### 7.3 命令拆解

```
mtr -rwzc 100 8.8.8.8
```

```
mtr
 ├── r = Report       静态报告
 ├── w = Wide         宽格式
 ├── z = AS Lookup    显示 ASN
 └── c = Count        探测次数
          └── 100    每跳探测 100 次
```

按功能记忆：

- `r / w / c`：控制报告格式与探测数量。
    
- `n / b / z`：控制 IP、DNS 主机名与 ASN 信息展示。
    
- `4 / 6`：选择 IP 协议版本。
    
- `u / T / P`：选择探测协议及目的端口。
    

## 8. 故障排查逻辑

```
客户反馈网络异常
       |
       v
确认源 IP / 目的 IP / 故障时间
       |
       v
执行 MTR（建议 100 包）
       |
       v
检查末跳 Loss% / Avg / StDev
       |
       +-- 末跳正常
       |      └─ 检查是否为中间节点 ICMP 限速
       |
       +-- 末跳异常
              |
              v
       从下往上分析异常范围
              |
              v
       获取反向 MTR
              |
              v
       识别 IP / ASN / 上联运营商
              |
              v
       CR 查询 BGP 路由与下一跳
              |
              v
       Grafana 检查接口流量、拥塞
              |
              v
       判断 Zenlayer / 上联 / 客户侧问题
```

## 9. 核心知识点

- MTR = 持续逐跳探测 + 丢包和延迟统计。
    
- TTL 递增用于发现路径，ICMP 差错报文用于识别中间路由器。
    
- 中间节点高 Loss% 可能是控制平面保护造成的虚假丢包。
    
- 末跳 Loss% 更能反映端到端探测结果，但仍需考虑目标主机对探测的限制。
    
- RTT 包含去程与回程，非对称路由可能影响判断。
    
- 排查顺序：先看末跳 → 从下往上分析 → 双向 MTR → 结合 BGP 和接口监控定位。
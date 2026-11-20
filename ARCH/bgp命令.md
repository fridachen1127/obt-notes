


## **1. 判断厂商（Vendor Identification）**

通过设备提示符、查看命令和系统版本判断设备厂商。

|厂商|操作系统|常见提示符|查看版本命令|
|---|---|---|---|
|Cisco|IOS / IOS XE|`Router#`|`show version`|
|Huawei|VRP|`<Huawei>`|`display version`|
|Juniper|Junos OS|`user@router>`|`show version`|

**主要区别：**

- Cisco：使用 `show`，配置模式常见 `Router(config)#`。
    
- Huawei：使用 `display`，系统视图常见 `[Huawei]`。
    
- Juniper：使用 `show`，配置模式常见 `user@router#`。
    

提示符可以自定义，因此应优先使用版本信息确认厂商。

## **2. 判断协议（Routing Protocol Identification）**

### **常见路由协议**

|缩写|英文全称|中文 / 用途|
|---|---|---|
|BGP|Border Gateway Protocol|边界网关协议，AS 间及 AS 内 BGP 路由交换|
|OSPF|Open Shortest Path First|开放式最短路径优先，内部动态路由|
|IS-IS|Intermediate System to Intermediate System|中间系统到中间系统，运营商骨干网内部路由|
|RIP|Routing Information Protocol|路由信息协议|
|Static|Static Route|静态路由，手动配置|
|Connected|Directly Connected Route|直连路由|

### **不同厂商查询命令**

| 查询内容     | Cisco                   | Huawei                                     | Juniper                      |
| -------- | ----------------------- | ------------------------------------------ | ---------------------------- |
| IPv4 路由表 | `show ip route`         | `display ip routing-table`                 | `show route`                 |
| BGP 路由   | `show ip bgp`           | `display bgp routing-table`                | `show route protocol bgp`    |
| BGP 邻居   | `show ip bgp summary`   | `display bgp peer`                         | `show bgp summary`           |
| OSPF 邻居  | `show ip ospf neighbor` | `display ospf peer`                        | `show ospf neighbor`         |
| IS-IS 邻居 | `show isis neighbors`   | `display isis peer`                        | `show isis adjacency`        |
| 静态路由     | `show ip route static`  | `display ip routing-table protocol static` | `show route protocol static` |

### **Cisco 路由表协议标识**

```
Codes: C - connected, S - static, O - OSPF
       B - BGP, R - RIP, i - IS-IS

S 10.1.1.0/24       [1/0] via 192.168.1.1
O 10.2.2.0/24       [110/20] via 192.168.1.2
B 151.242.136.0/24 [20/0] via 192.168.1.3
C 192.168.1.0/24   is directly connected, Gi0/0
```

其中 `S / O / B / C` 表示路由表中各条路由的来源。

### **Route 与 Routing 英文区别**

|中文|英文|缩写 / 命令|
|---|---|---|
|路由|Route|`route`|
|路由选择|Routing|—|
|路由表|Routing Table|—|
|路由信息库|Routing Information Base|RIB|
|BGP 路由表|BGP Routing Table|`show ip bgp`|
|路由条目|Route Entry|—|
|下一跳|Next Hop|—|
|路由前缀|Route Prefix|`151.242.136.0/24`|
|路由宣告|Route Advertisement|—|
|路由注入|Route Injection|—|
|路由重分发|Route Redistribution|`redistribute`|

- **Route**：一条具体路由，例如 `151.242.136.0/24 via 10.0.0.2`。
    
- **Routing**：路由选择和路由处理过程。
    
- **Routing Table**：保存路由信息的表。
    
- **RIB**：路由信息库，通常用于表示路由器维护的路由表。
    

### `show ip route` **与** `show ip bgp` **的区别**

|对比|`show ip route`|`show ip bgp`|
|---|---|---|
|英文|IP Routing Table|BGP Routing Table|
|中文|IPv4 路由表|BGP 路由表|
|数据来源|Static、Connected、OSPF、BGP 等|本地注入、BGP 邻居|
|主要作用|查看已安装的路由及下一跳|查看 BGP 路径及选路属性|
|AS_PATH|不显示|显示|
|Community|不显示|详细查询可显示|
|候选路径|通常显示安装的路径|可显示多个 BGP 候选路径|
|转发作用|RIB 路由用于生成 FIB|BGP 路由需满足条件才能安装到 RIB|

**Cisco 示例：**

`show ip route`

```
R1# show ip route 151.242.136.0

S 151.242.136.0/24 [1/0] via 10.0.0.2
```

表示该前缀在 IP 路由表中是一条静态路由，下一跳为 `10.0.0.2`。

`show ip bgp`

```
R1# show ip bgp 151.242.136.0/24

   Network           Next Hop   Metric LocPrf Weight Path
*> 151.242.136.0/24  0.0.0.0    0             32768 i
```

表示该前缀已进入 BGP 表，是本地起源的 BGP 最佳路径。

**两者可以同时存在：** 静态路由用于实际转发，BGP 可以通过 `network` 命令将该前缀注入 BGP，随后依据出口策略向邻居宣告。

## **3. 命令分层（OSI Layers &** `show ip`**）**

`show ip` 中的 `ip` 是 **Internet Protocol**，通常表示查询 IPv4 相关信息。

|OSI 层|查询内容|Cisco 命令|
|---|---|---|
|L1 物理层|接口状态、速率、错误计数|`show interfaces`|
|L2 数据链路层|MAC、VLAN、Trunk|`show mac address-table`、`show vlan brief`|
|L3 网络层|IP、路由、OSPF、BGP|`show ip route`、`show ip bgp`|
|L2 / L3 关联|IP 与 MAC 映射|`show ip arp`|

### `show ip` **命令拆解**

```
show ip bgp
 │   │  │
 │   │  └── BGP 路由信息
 │   └───── IPv4
 └───────── 显示
```

| 命令                        | 含义             |
| ------------------------- | -------------- |
| `show ip route`           | 查看 IPv4 路由表    |
| `show ip bgp`             | 查看 IPv4 BGP 路由 |
| `show ip ospf neighbor`   | 查看 OSPF 邻居     |
| `show ip interface brief` | 查看 IPv4 接口摘要   |
| `show ipv6 route`         | 查看 IPv6 路由表    |

`show ip` 并非所有三层命令的固定前缀。例如 `show isis neighbors` 不包含 `ip`。

## **4. 命令缩写（CLI Abbreviations）**

### **常见缩写与英文全称**

|缩写|英文全称|中文|
|---|---|---|
|`sh`|Show|显示|
|`dis`|Display|显示|
|`int`|Interface|接口|
|`Gi`|GigabitEthernet|千兆以太网|
|`Te`|TenGigabitEthernet|万兆以太网|
|`Eth`|Ethernet|以太网|
|`ip`|Internet Protocol|互联网协议|
|`bgp`|Border Gateway Protocol|边界网关协议|
|`ospf`|Open Shortest Path First|开放式最短路径优先|
|`arp`|Address Resolution Protocol|地址解析协议|
|`vlan`|Virtual Local Area Network|虚拟局域网|
|`mac`|Media Access Control|媒体访问控制|
|`vrf`|Virtual Routing and Forwarding|虚拟路由与转发|
|`rib`|Routing Information Base|路由信息库|
|`fib`|Forwarding Information Base|转发信息库|
|`asn`|Autonomous System Number|自治系统编号|
|`sum`|Summary|摘要|
|`conf`|Configuration / Configure|配置（取决于上下文）|

### **完整命令与常见简写**

|厂商|完整命令|常见简写|
|---|---|---|
|Cisco|`show ip route`|`sh ip ro`|
|Cisco|`show ip bgp summary`|`sh ip bgp sum`|
|Cisco|`show interfaces`|`sh int`|
|Huawei|`display ip routing-table`|`dis ip rou`|
|Huawei|`display bgp peer`|`dis bgp peer`|
|Juniper|`show bgp summary`|`show bgp sum`|

CLI 通常允许使用能够唯一识别命令关键字的前几个字母，具体取决于厂商及系统版本。

- `?`：查看可用命令和参数。
    
- `Tab`：部分平台支持命令自动补全。
    

## **5.** `interface` **单复数**

`interface` 和 `interfaces` 的使用取决于设备 CLI 的固定语法。

### **Cisco 命令对比**

|命令|用途|单复数|
|---|---|---|
|`show interfaces`|查看所有接口详情|复数|
|`show interfaces Gi0/0`|查看指定接口详情|复数|
|`show interfaces status`|查看接口状态摘要（支持的平台）|复数|
|`show ip interface brief`|查看 IPv4 接口摘要|单数|
|`show ip interface Gi0/0`|查看指定接口 IPv4 信息|单数|
|`interface Gi0/0`|进入接口配置模式|单数|

### **三家厂商对比**

|查询目的|Cisco|Huawei|Juniper|
|---|---|---|---|
|所有接口详情|`show interfaces`|`display interface`|`show interfaces`|
|指定接口|`show interfaces Gi0/0`|`display interface GigabitEthernet 0/0/0`|`show interfaces ge-0/0/0`|
|接口简要状态|`show ip interface brief`|`display ip interface brief`|`show interfaces terse`|

**记忆规则：**

- Cisco：`show interfaces` 查看接口详情；`show ip interface` 查看 IPv4 接口信息。
    
- Huawei：通常使用单数 `interface`。
    
- Juniper：通常使用复数 `interfaces`。
    
- 即使只查询一个接口，命令也可能使用复数 `interfaces`。
    

## **排障查询顺序**

`判断厂商 → 查看 IP 路由表 → 判断路由协议 → 查询 BGP/OSPF 等协议详情 → 检查接口`

例如排查 `151.242.136.0/24`：

1. 使用 `show version` 或 `display version` 判断厂商。
    
2. 使用 `show ip route` 或对应命令确认路由是否存在、来自什么协议。
    
3. 如果是 BGP，使用 `show ip bgp` 查询 BGP 路径及属性。
    
4. 使用 `advertised-routes` 查询是否向指定 eBGP Peer 宣告。
    
5. 使用接口命令检查链路状态、错误计数和丢包情况。
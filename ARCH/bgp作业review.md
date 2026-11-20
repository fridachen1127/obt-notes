
# 作业设计思路


这几个检查实际上是在追踪一条 BGP 路由从**产生 → 策略处理 → 对外传播**的完整过程，目的是确认 Prefix 从哪里来、经过什么策略、最终有没有被邻居收到。

以之前的作业 `151.242.136.0/24` 为例。

## **1. 为什么要依次检查？**

|检查项目|核心问题|排查目的|
|---|---|---|
|① Origin AS|谁在公网起源这个 Prefix？|确认路由的起源自治系统，判断是否存在多源起源（MOAS）|
|② Origin Device|哪台设备最初将 Prefix 引入 BGP？|定位设备，检查本地路由及注入配置|
|③ Origin Site Community|这条路由携带哪些标签？|理解路由所属策略组及可能触发的处理规则|
|④ Advertisement Status|是否向指定 eBGP Peer 宣告？|验证 Export Policy 的实际结果|
|⑤ Peer Reception|对端是否收到并接受？|区分本端宣告问题与上联接收、过滤问题|

## **2. 对应的排查流程**

```
Prefix: 151.242.136.0/24
             │
             ▼
① Origin AS
   公网 BGP 数据显示哪些 AS 起源？
             │
             ▼
② Origin Device / Site
   哪台设备注入了这条路由？
   本地 RIB / BGP Table 是否存在？
             │
             ▼
③ Community
   这条 BGP 路由携带哪些标签？
   对应哪些 Route Policy？
             │
             ▼
④ Export Policy
   是否允许向指定 Peer 宣告？
             │
             ▼
⑤ Advertised Routes
   本端是否实际宣告？
             │
       ┌─────┴─────┐
       │           │
      Yes          No
       │           │
       ▼           ▼
  查对端接收     检查 Policy、
  与后续传播     Peer 和路由状态
```

## **3. 为什么 Origin AS 和 Origin Device 都要查？**

它们处于不同层级。

|对比|Origin AS|Origin Device|
|---|---|---|
|层级|自治系统|具体路由器|
|回答|哪个 AS 起源路由？|哪台设备将路由引入 BGP？|
|查询方式|公网 BGP Looking Glass、RouteViews、RIPE RIS|内部 BGP Table、路由配置|
|示例|AS21859|`3.cs.idc.mnl2`|
|作用|确定路由归属和公网可见起源|定位具体配置与故障点|

**一个 Origin AS 可能对应多台 Origin Device。** 同一 Prefix 也可能在多个站点注入，因此需要逐一核实。

## **4. 为什么要查起源站点的 Community？**

因为仅知道 Prefix 存在于 BGP Table，还无法判断它会如何传播。

例如：

|Prefix|Community|可能的策略含义|
|---|---|---|
|`151.242.136.0/24`|`21859:190`|网络域间传播|
|`151.242.136.0/24`|`21859:290`|向网络域内各类 Peer 宣告|
|`151.242.136.0/24`|`21859:666`|黑洞处理|

这些是之前提供的 Zenlayer 内部标签定义。

查看 Community 后，还要查看实际 Route Policy，确认标签如何被使用。一个 Prefix 可以同时携带多个 Community。

## **5. 为什么最后还要查看宣告状态？**

因为 **Community 和 Route Policy 只能帮助解释预期行为，Advertised Routes 才能验证本端实际向某个 Peer 发布了什么。**

例如：

```
Prefix 已注入 BGP
       │
       ▼
Community = 21859:290
       │
       ▼
Export Policy 允许
       │
       ▼
Peer Established
       │
       ▼
Advertised Routes
       │
       └── 151.242.136.0/24
```

如果最后没有看到该 Prefix，就需要检查路由是否有效、出站过滤规则、邻居状态及设备的宣告行为。

而即使本端显示已经宣告，也不能直接证明对端接受了这条路由。

## **6. 对应之前的 AS4229 作业**

你之前查到的情况是：

- 起源站点存在 `151.242.136.0/24` 的 BGP 注入。
    
- 起源站点没有与 AS4229 建立直接 eBGP 邻居关系。
    
- 没有发现针对 AS4229 的直接 Export Policy。
    

因此可以得出：

**起源站点不会直接向 AS4229 宣告该 Prefix。**

但不能因此断定 AS4229 完全学不到该 Prefix，因为它可能通过其他 AS 间接学习。

**这道作业的核心目的：** 通过 Origin AS 确定路由从哪个自治系统产生，通过 Origin Device 定位具体注入点，通过 Community 和 Route Policy 理解传播规则，最后通过 Advertised Routes 验证路由是否真正从指定 BGP 邻居出口发布。



# 作业

## 任务分层

以前缀 151.242.136.0/24 的 BGP 路由为例，找到：

寻找起源：
- 在全球公网的所有 origin AS
预期设置：
- 在起源站点内的所有 BGP community
- 向任意一个 EBGP peer 的宣告状态（给出带有 hostname 的命令和输出即可）
实际：
- 起源站点没有向 AS4229 宣告这个前缀的原因


起源AS：
 - 209612
起源设备
- 4.cs.idc.mnl2
- 3.cs.idc.mnl2
## 查起源AS

### hurricane

- 在全球公网的所有 origin AS：
	- 首先在hurricane查，如果客户把我们的as放的比较重要，显示了就很容易；如果没有需要去super looking glass搜索。然后逐个尝试zenlayer常见的几个asn。21859是正确的，但是对应的是idc，在全球有多个地点。
	- 有的as对应单一很具体的地点，然后设备就可以直接用这个城市的缩写了
	- 如果没有就得通过ip go, salesforce历史邮件等查询，得到是mnl

- <mark style="background:#fff88f">- AS4229 Zenlayer Inc – IPB (部分 IDC 站点的 transit)</mark>
- <mark style="background:#fff88f">- AS21859 Zenlayer Inc – IDC (ZEC 的 Premium BGP 的 transit)</mark>
- AS29752 Zenlayer Inc – ZEC 的 Standard BGP 的 transit
- AS62610 Zenlayer Inc – 通常情况下 ZEC 的 BGP 类型 EIP 的 origin AS / DPS (ZDP)
- AS153259 Edgerede Private Limited – Partner in India, not a Zenlayer Company (通常情况下 ZEC 在印度的 BGP 类型 EIP 的 origin AS)


- **AS4229**：Zenlayer 全球 IP Backbone（IPB），提供跨地区互联和 Transit 能力。
- **AS21859**：与 DC 产品线相关的 ASN，分布在不同地区。
- **两者关系**：AS4229 在多个站点充当 AS21859 的上游。所以先查21859

![[IMG-20261120131347122.png]]

![[IMG-20261120132059184.png]]

### 直接敲命令

![[IMG-20261120162421720.png]]

## 起源设备

![[IMG-20261120135914680.png]]


### mtr 工具查到对应as21859的ip

- https://ping.pe
- https://digtrace.net/zh-CN/mtr

###  oss查起源设备：具体节点是mnl2

- 然后用ip在oss  ip go查到具体节点是mnl2
- 点WO，资源设备交付，点开设备，就可以找到起源设备

![[IMG-20261120155759016.png]]


### session登录该ip，输入命令查询设备


![[IMG-20261120160055134.png]]

![[IMG-20261120160146065.png]]


#### 命令总结
- juniper的省略了ip，直接show route xxx

|命令|作用|
|---|---|
|`show configuration`|查看全部配置|
|`show configuration interfaces`|查看所有接口配置|
|`show configuration interfaces ae3`|只查看 ae3 的配置|
|`show configuration interfaces ae3 unit 102`|只查看 ae3 的逻辑单元 102|


![[IMG-20261120160559006.png]]

![[IMG-20261120160839690.png]]


####  字段解读

| 标记    | 含义                | 你的截图           |
| ----- | ----------------- | -------------- |
| `>`   | 协议优先，选中的下一跳       | `128.1.58.251` |
| 无 `>` | 同一条路由下列出的其他下一跳    | `128.1.58.253` |
| `*`   | Active Route，活跃路由 | 第一条 BGP 路径     |

description：对端设备描述

![[IMG-20261120161554024.png]]


![[IMG-20261120161633914.png]]

## community tag: show route detail

现在cr登不上去了
视频里的命令：华为的
![[IMG-20261120161842282.png]]

![[IMG-20261120162134514.png]]

- 红线：学习来源
- 绿：community
-  来源128，下一跳156

|目的|Juniper|Huawei|
|---|---|---|
|查看路由携带的 Community|`show route ... detail`|`display bgp routing-table ...`|
|查看 Community 定义|`show configuration policy-options community`|`display current-configuration configuration route-policy`|
|查看 BGP Export Policy|`show configuration protocols bgp`|`display current-configuration configuration bgp`|

## 向任意一个 EBGP peer 的宣告状态


#### hostname

给出带有 hostname 的命令和输出即可

frida.chen@3.cr.idc.mnl2> show bgp summary
           └─────────────┘
                Hostname

### juniper 

![[IMG-20261120162513676.png]]

|字段|邻居 156.59.170.169|邻居 156.59.170.179|
|---|---|---|
|Peer IP|156.59.170.169|156.59.170.179|
|Peer AS|24429|24429|
|状态|`Connect`|`Establ`|
|BGP 会话|未建立|已建立|
|含义|正尝试建立 TCP 连接|BGP 邻居正常建立|


![[IMG-20261120162937248.png]]

有一边没有成功
### hw

![[IMG-20261120164907330.png]]

都建立了，宣告成功
### peer

在网络工程中，**Peer（对等体）和 Neighbor（邻居）经常可以互换使用**，尤其是在 BGP 中。

主要区别在于术语侧重点和厂商命令习惯。

#### **一、概念区别**

|对比|Peer|Neighbor|
|---|---|---|
|中文|对等体、对等节点|邻居|
|强调|两个设备之间的协议对等关系|与本端建立协议关系的另一台设备|
|BGP 中|BGP Peer|BGP Neighbor|
|OSPF 中|较少使用|OSPF Neighbor|
|是否要求直连|不要求|不要求（BGP）|
|常见厂商用法|Huawei、Juniper|Cisco|

#### **二、BGP 中的 Peer 和 Neighbor**

假设本端属于 AS21859，对端属于 AS24429：

```
        AS21859                   AS24429
    3.cr.idc.mnl2
          |                          |
          |------ BGP Session ------|
          |                          |
       Local Router              BGP Peer
                                 BGP Neighbor
                               156.59.170.179
```

从 `3.cr.idc.mnl2` 的角度看：

- `156.59.170.179` 是它的 **BGP Peer**。
    
- `156.59.170.179` 也是它的 **BGP Neighbor**。
    
- 两者指向同一个 BGP 对端。
    

#### **三、三个厂商的命令对比**

|目的|Cisco IOS|Juniper Junos|Huawei VRP|
|---|---|---|---|
|查询所有 BGP 邻居|`show ip bgp summary`|`show bgp summary`|`display bgp peer`|
|查询指定邻居详情|`show ip bgp neighbors 1.1.1.1`|`show bgp neighbor 1.1.1.1`|`display bgp peer 1.1.1.1 verbose`|
|配置 BGP 对端|`neighbor 1.1.1.1 remote-as 65002`|`neighbor 1.1.1.1`（BGP group 内）|`peer 1.1.1.1 as-number 65002`|

Juniper 和 Huawei 的配置语法在不同版本、地址族下可能有所区别。

#### **四、Peer、Neighbor 和 Next Hop 的区别**

结合你之前的查询：

```
from 128.1.58.16
to   128.1.58.251 via ae3.102
```

|术语|示例|作用|
|---|---|---|
|BGP Peer / Neighbor|`128.1.58.16`（需通过邻居表确认）|与本端交换 BGP 路由信息|
|Next Hop|`128.1.58.251`|数据包转发的下一跳|
|Outgoing Interface|`ae3.102`|数据包离开设备的接口|

**特别注意：** BGP Peer 和 Next Hop 不一定是同一个 IP。通过 iBGP、Route Reflector（RR）学习路由时尤其常见。

**总结：** 在 BGP 场景下，Peer ≈ Neighbor；在 OSPF 场景下通常使用 Neighbor。不要把 BGP Neighbor 与数据平面的 Next Hop 混淆。



## 没有宣告


起源站点没有向AS4229宣告的原因：是community定义性质问题：起源设备上的 route-policy rp_STATIC-TO-BGP permit node 100 引入的 65290:6 的存在————65290:6 的定义是抑制向所有 Neighbor Type 为 Transit 的 neighbor 的宣告，而 AS4229 对于起源站点的所有 EBGP peer 都属于 IPT 也就是 Transit 类型。这个没查到很正常。

![[IMG-20261120163059003.png]]


### **1. BGP Policy 通常包含什么**

|组成部分|英文术语|作用|常见内容|
|---|---|---|---|
|策略名称|Policy Name|标识策略|`rp_IPT-OUT-IPB-HKG_202`|
|匹配条件|Match / From|判断哪些路由符合条件|Prefix、Community、AS_PATH、Protocol|
|执行动作|Action / Then|决定如何处理匹配路由|Accept、Reject、修改属性|
|策略条目|Term / Sequence|将多个条件与动作组合|`term REJ-ADVC`|
|执行顺序|Evaluation Order|按顺序匹配策略条目|从上到下|
|应用方向|Import / Export|控制接收或对外宣告|Import、Export|

### **2. 结合截图分析**

截图中的策略逻辑可以简化为：

```
policy-statement rp_IPT-OUT-IPB-HKG_202 {
    term REJ-ADVC {
        from community [
            cmm_ADVC-TYPE-REJ-TRANSIT
            cmm_ADVCASN-REJ-AS4229
        ];
        then reject;
    }
}
```

|配置|含义|
|---|---|
|`policy-statement`|定义路由策略|
|`term REJ-ADVC`|定义一个策略条目|
|`from community`|根据路由携带的 Community 匹配|
|`cmm_ADVC-TYPE-REJ-TRANSIT`|匹配指定的 Transit 拒绝类 Community|
|`cmm_ADVCASN-REJ-AS4229`|匹配针对 AS4229 的拒绝类 Community|
|`then reject`|拒绝该路由通过此策略条目|

**注意：** Junos 中同一个 `from community [A B]` 列表通常表示匹配 A 或 B，而非必须同时匹配。

截图还显示，`cmm_ADVC-TYPE-REJ-TRANSIT` 的定义包含 `65290:6`，因此携带该 Community 的路由会命中对应拒绝条件。

### **3. Policy 常见的匹配条件与动作**

|类型|常见配置|作用|
|---|---|---|
|Match|Prefix / Route Filter|按目标网段匹配|
|Match|Community|按路由标签匹配|
|Match|AS_PATH|按经过的 AS 路径匹配|
|Match|Protocol|按路由来源协议匹配|
|Action|Accept|允许路由通过|
|Action|Reject|拒绝路由|
|Action|Set Local Preference|修改本 AS 内的选路优先级|
|Action|Set MED|修改 MED 属性|
|Action|Add / Delete Community|添加或删除 Community|
|Action|AS Path Prepend|增加 AS_PATH 中的 AS 重复次数|

### **4. Policy、Community、Peer 的关系**

```
BGP 路由
151.242.136.0/24
        |
        v
携带 Community
例如 65290:6
        |
        v
Export Policy
rp_IPT-OUT-IPB-HKG_202
        |
        v
匹配 from community
        |
        +--- 命中 REJ-ADVC
        |          |
        |          v
        |      then reject
        |          |
        |          v
        |      不向该 Peer 宣告
        |
        +--- 未命中
                   |
                   v
            检查后续 Term
            或其他策略规则
```

在你的案例中：

- **Peer**：AS4229，路由可能宣告的对象。
- **Community**：`65290:6`，路由携带的属性。
- **Policy**：`rp_IPT-OUT-IPB-HKG_202`，控制哪些路由可以向该 Peer 宣告。
- **Term**：`REJ-ADVC`，策略中的具体判断规则。
- **Action**：`reject`，命中后拒绝宣告。
    

需要区分两个层次：截图中已经展示了拒绝规则及 Community 定义；要最终证明 `151.242.136.0/24` 被该规则拒绝，还需要确认它在对应出口策略评估时携带匹配的 Community，并且没有被前面的策略条目提前接受。

**总结：Policy 决定如何处理路由，Community 为 Policy 提供匹配依据，Peer 决定该 Export Policy 应用于哪个 BGP 邻居。**


# 命令总结


## **核心术语与命令结构**

| 功能   | Juniper                | Cisco                        | Huawei                                   |
| ---- | ---------------------- | ---------------------------- | ---------------------------------------- |
| 查看   | `show`                 | `show`                       | `display`                                |
| 路由   | `route`                | `ip route` / `ip bgp`        | `ip routing-table` / `bgp routing-table` |
| 邻居   | `neighbor`             | `neighbors`                  | `peer`                                   |
| 接收路由 | `receive-protocol`     | `routes` / `received-routes` | `received-routes`                        |
| 宣告路由 | `advertising-protocol` | `advertised-routes`          | `advertised-routes`                      |
| 路由策略 | `policy-statement`     | `route-map`                  | `route-policy`                           |
| 当前配置 | `show configuration`   | `show running-config`        | `display current-configuration`          |
| 过滤包含 | `match`                | `include`                    | `include`                                |
| 详细信息 | `detail` / `extensive` | 依命令而定                        | `verbose`                                |

## **juniper**

```
# 1. 查询路由
show route 151.242.136.0/24 detail

# 2. 查看 AS_PATH
show route 151.242.136.0/24 detail | match "AS path"

# 3. 查看接收的路由及 Community
show route receive-protocol bgp 128.1.58.16 151.242.136.0/24 detail

# 4. 查看 BGP 邻居
show bgp summary

# 5. 查看指定邻居
show bgp neighbor 98.98.231.62

# 6. 检查是否宣告
show route advertising-protocol bgp 98.98.231.62 151.242.136.0/24 detail

# 7. 查看 Export Policy
show configuration policy-options policy-statement rp_IPT-OUT-IPB_HKG_202

# 8. 查找 Community 的定义或引用
show configuration | match cmm_ADVCTYPE-REJ-TRANSIT  总结 Cisco，hw，命令
```
## **Cisco（IOS / IOS XE）**

```
# 1. 查询路由
show ip route 151.242.136.0

# 2. 查看 AS_PATH
show ip bgp 151.242.136.0

# 3. 查看接收的路由及 Community
show ip bgp neighbors 128.1.58.16 routes
show ip bgp 151.242.136.0

# 4. 查看 BGP 邻居
show ip bgp summary

# 5. 查看指定邻居
show ip bgp neighbors 98.98.231.62

# 6. 检查是否宣告
show ip bgp neighbors 98.98.231.62 advertised-routes

# 7. 查看 Export Policy
show route-map rp_IPT-OUT-IPB_HKG_202

# 8. 查找 Community 的定义或引用
show running-config | include cmm_ADVCTYPE-REJ-TRANSIT
```

## **Huawei（VRP）**

```
# 1. 查询路由
display ip routing-table 151.242.136.0 verbose

# 2. 查看 AS_PATH
display bgp routing-table 151.242.136.0

# 3. 查看接收的路由及 Community
display bgp routing-table peer 128.1.58.16 received-routes
display bgp routing-table 151.242.136.0

# 4. 查看 BGP 邻居
display bgp peer

# 5. 查看指定邻居
display bgp peer 98.98.231.62 verbose

# 6. 检查是否宣告
display bgp routing-table peer 98.98.231.62 advertised-routes

# 7. 查看 Export Policy
display route-policy rp_IPT-OUT-IPB_HKG_202

# 8. 查找 Community 的定义或引用
display current-configuration | include cmm_ADVCTYPE-REJ-TRANSIT
```

**补充：** Cisco、Huawei 的第 3、6 步通常会显示多条路由，需要进一步定位 `151.242.136.0/24`。部分 Cisco 平台可使用 `received-routes` 查看原始接收路由，但需要相应功能支持。上述命令以常见 IOS/IOS XE 和 VRP 版本为参考，具体以设备支持的语法为准。
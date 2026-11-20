
# 任务进度

- [x] 补bgp作业
- [x] NTT作业
- [x] kentik 邮件补充理解知识点
- [x] bmc重启 & 换机库存 update

# BMC

- 199.18.238.254，156.59.181.54都查不到

BMC设备重启：BOPS登录BMC设备查设备日志看是否有重启记录，以及为何重启就行。
<mark style="background:#fff88f">疑问：库存查询oss和grafana哪个用的多？</mark>
## reset log

details点进去，最下面

![[IMG-20261118174416706.png]]

![[IMG-20261118174650270.png]]


## console

![[IMG-20261118173917497.png]]

![[IMG-20261118173925857.png]]

## IPMI


![[IMG-20261118173759900.png]]
# BGP

## 起源AS，设备

起源AS：
 - 209612
起源设备
- 4.cs.idc.mnl2
- 3.cs.idc.mnl2

![[IMG-20261118153016137.png]]

![[IMG-20261118153051445.png]]

![[IMG-20261118153511426.png]]


![[IMG-20261118165032550.png]]

session文件没有，左上角session导入128.1.58.12

|设备|命令|关键查询结果|操作意义|
|---|---|---|---|
|DCR4|`show route 151.242.136.0`|BGP/170，4 条路径，AS_PATH `209612`；下一跳经 ae3.102、ae4.102|确认前缀的 BGP 学习来源及可用转发路径|
|DCR4|`show configuration interfaces ae4`|本地 `128.1.58.252/31`，对端 `128.1.58.253`（CS4）|确认 ae4.102 连接 `4.cs.idc.mnl2`|
|DCR4|`show configuration interfaces ae3`|本地 `128.1.58.250/31`，对端 `128.1.58.251`（CS3）|确认 ae3.102 连接 `3.cs.idc.mnl2`|
![[IMG-20261118162439790.png]]


![[IMG-20261118162517340.png]]


## bgp community

![[IMG-20261118164428034.png]]



## 向任意一个ebgp peer宣告状态

### **1. 查询已向 EBGP Peer 宣告的路由**

|厂商 / 系统|查询命令|
|---|---|
|Huawei VRP|`display bgp routing-table peer <PEER-IP> advertised-routes`|
|Cisco IOS / IOS-XE|`show ip bgp neighbors <PEER-IP> advertised-routes`|
|Cisco IOS-XR|`show bgp ipv4 unicast neighbors <PEER-IP> advertised-routes`|
|Cisco NX-OS|`show bgp ipv4 unicast neighbors <PEER-IP> advertised-routes`|
|Juniper Junos|`show route advertising-protocol bgp <PEER-IP>`|
|Arista EOS|`show ip bgp neighbors <PEER-IP> advertised-routes`|
|FRRouting (FRR)|`show bgp ipv4 unicast neighbors <PEER-IP> advertised-routes`|

命令可能因系统版本、地址族及 VRF 不同而变化。部分设备需要启用相应的路由记录功能才能完整查看宣告结果。

### **2. 结合你的 MNL2 设备**

**Huawei VRP —** `3.cs.idc.mnl2`

已知 EBGP Peer：`128.1.58.103`（AS141180）

```
display bgp routing-table peer 128.1.58.103 advertised-routes
```

**Juniper Junos —** `4.dcr.idc.mnl2`

```
show route advertising-protocol bgp <PEER-IP> 151.242.136.0/24
```

这里需要替换成 DCR4 实际的 EBGP 邻居 IP，不能直接使用之前查到的内部下一跳 `128.1.58.251` 或 `128.1.58.253`。

## 起源站点没有向AS4229宣告前缀的原因



![[IMG-20261118172622836.png]]


![[IMG-20261118172644003.png]]


![[IMG-20261118173004543.png]]


CS3、CS4 通过静态路由引入 `151.242.136.0/24`，并在 AS21859 内传播。由于客户仅购买菲律宾国内 Transit 服务，未购买国际 Transit 服务，相关 Community 和出口 Export Policy 对路由的国际宣告范围进行了限制，因此该前缀未通过相应出口向 AS4229 宣告。CS3、CS4 本身也没有与 AS4229 建立直接 EBGP 邻居。
### 宣告

**BGP 宣告的作用是告诉其他 AS：我可以提供到达某个 IP 前缀的路径。**

例如，Zenlayer（AS21859）向运营商 AS4229 宣告 `151.242.136.0/24`，意味着：

> 如果你需要把数据发送到 151.242.136.0/24，可以考虑通过 AS21859 转发。

但 AS4229 是否采用这条路径，还取决于它自己的 BGP 选路策略。

![[IMG-20261118173205187.png]]

# NTT

## 操作

- 特权模式#：enable
- 清空：ctrl+L
- 密码：个人密码+winauth验证码

## 结论

![[IMG-20261118144653891.png]]


| 检查项目           | 入站 IN                   | 出站 OUT                   |                |
| -------------- | ----------------------- | ------------------------ | -------------- |
| 方向             | AS9516 → AS4229         | AS4229 → AS9516          |                |
| Route Map      | `rp_CUS-IN-SAKURA`      | `rp_CUS-OUT-SAKURA`      |                |
| 删除位置           | Sequence 700            | Sequence 700             |                |
| Community List | `cmm_INVPRICM-TRUST-IN` | `cmm_INVPRICM-TRUST-OUT` |                |
| 正则             | `_6550.:.+_`            | `_6(4[6-9]\\             | 5[0-4])..:.+_` |
| 匹配范围           | `65500:*–65509:*`       | `64600:*–65499:*`        |                |
| 是否匹配 `65500:*` | **是**                   | 否                        |                |
| 处理结果           | **删除**                  | 不因该规则删除                  |                |

**最终结论：** 在 `3.ar.ipb.sin1` 上，AS9516 的入站 Route Map 明确配置了删除 `65500:*` Community 的操作。出站已检查的删除规则不匹配 `65500:*`。

这属于**配置层面的确认**。目前尚未取得一条在入站策略执行前携带 `65500:*` 的实际 BGP Update，因此不能据此断言已经观察到某条具体路由的 `65500:*` 被删除。

## CR和ER的登录问题


![[IMG-20261118132533184.png]]


![[IMG-20261118130305610.png]]


![[IMG-20261118104205150.png]]


![[IMG-20261118140212623.png]]


# kentik alert分析


![[IMG-20261118170933809.png]]

## 时间

实际上攻击的时间都非常短，用比较长的时间去筛选会比较难捕捉到，应该用该时间前后几分钟去筛选

## 公式 
在 Kentik 中，Gbps 和 PPS 是分析网络流量的两个核心指标。

- **Gbps（Gigabits per second）**：每秒传输了多少比特，衡量流量速率。
- **PPS（Packets per second）**：每秒传输了多少个数据包，衡量数据包速率。
$$ \boxed{\text{bps}=\text{PPS}\times\text{平均包长(Bytes)}\times8} $$

##  大小包pps

以 1 Gbps 为例：

|平均包长|PPS|设备处理压力|
|---|---|---|
|1500 Bytes|83,333|相对较低|
|500 Bytes|250,000|中等|
|64 Bytes|1,953,125|相对较高|

**结论：包越小，在相同 Gbps 下 PPS 越高。**

例如，一台设备可以转发 10 Gbps 的大包流量，但未必能以线速处理 10 Gbps 的最小包流量，因为后者要求更高的每秒包处理能力。

具体影响取决于设备的 ASIC、转发架构、功能配置和 PPS 容量。

## **为什么 DDoS 要同时看 Gbps 和 PPS？**

DDoS 攻击可能针对不同的资源。

**高 Gbps：带宽耗尽型攻击**

大量流量占用链路带宽，导致正常业务流量无法通过。

例如：一条 10 Gbps 链路收到 15 Gbps 的攻击流量，可能发生拥塞或丢包。

**高 PPS：包处理能力耗尽型攻击**

大量小包要求设备执行高速转发、ACL 检查、状态跟踪等操作。

例如：设备的实际包处理能力为 5 Mpps，却收到 8 Mpps，可能发生丢包或性能下降。

|Gbps|PPS|可能的现象|优先检查|
|---|---|---|---|
|高|高|大规模洪泛流量|带宽、设备 PPS、攻击源|
|高|相对低|大包流量占主导|链路利用率、拥塞|
|相对低|高|小包流量占主导|PPS 容量、ACL、CPU|
|低|低|流量规模较小|业务基线、其他异常指标|

这里的高低都应相对于链路容量、设备能力和历史基线判断。




# **Zenlayer BGP Community**

## **1. 基础概念**

BGP Community 是附加在 BGP 路由上的标签，用于让路由器根据预先配置的 Policy（策略）执行不同操作。

传统 Standard Community 格式为 `ASN:Value`，例如：

`21859:290`

- `21859`：Zenlayer 的 AS Number（自治系统编号）。
    
- `290`：Zenlayer 自定义的 Community Value。
    
- Community 本身不直接执行操作，需要 BGP Policy 识别后生效。
    

Community 主要用于控制路由传播、对外宣告、路由优先级及黑洞处理。

## **2. Zenlayer Community 汇总**

|Community|名称|英文全称或描述|作用|
|---|---|---|---|
|`21859:190`|TRANS-ND|Intra-network Domain Transfer|ND 内部路由传播|
|`21859:290`|ADVC-ND-ALL|Advertise to All BGP Peer Types within ND|向 ND 内各类型 BGP Peer 宣告|
|`21859:655`|ABUSE|Abuse|内部黑洞处理|
|`21859:666`|BLACKHOLE|Blackhole|向 EBGP Peer 应用上游 RTBH Community|
|`21859:902`|LOCAL-902|Undeclared Address Segment|V1 兼容：未宣告地址段|
|`21859:932`|LOCAL-932|Declared Address Segment|V1 兼容：已宣告地址段|

表中英文展开部分依据提供的描述整理；TRANS-ND、ADVC-ND-ALL 的缩写展开未经过内部命名文档验证。

## **3. 路由传播与宣告：190、290**

Network Domain（ND）可以理解为 Zenlayer 内部定义的逻辑路由管理范围。

|对比|`21859:190`|`21859:290`|
|---|---|---|
|名称|TRANS-ND|ADVC-ND-ALL|
|关注点|路由在 ND 内传递|向 ND 内各类型 Peer 宣告|
|典型用途|内部路由分发|控制 BGP Export|
|是否保证对外可见|否|否，仍需匹配实际出口策略|

示例：

```
Prefix: 203.0.113.0/24
Community:
  21859:190
  21859:290

逻辑：
  路由进入 Zenlayer
       |
       v
  ND 内部路由传播 (190)
       |
       v
  匹配 Peer 宣告策略 (290)
       |
       v
  BGP Export Policy
       |
       v
  向符合条件的 Peer 宣告
```

`290` 中的 ALL 指定义范围内的所有 Peer 类型，不代表无条件向全球所有 EBGP 邻居宣告。

## **4. 黑洞处理：655、666**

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

### **4.3 ABUSE 的命名来源**

ABUSE /əˈbjuːs/，名词，表示滥用。

在 ISP 行业中，Network Abuse 通常指 DDoS、Spam、Botnet、恶意扫描等网络滥用活动。

`21859:655` 被命名为 ABUSE，可能源于网络滥用事件处置的行业术语。

|名称|命名侧重点|
|---|---|
|ABUSE|网络滥用或安全事件处置|
|BLACKHOLE|黑洞技术及流量丢弃动作|

这属于命名上的合理解释，具体历史来源仍需内部文档确认。

## **5. V1 Compatible Community：902、932**

这两个标签用于兼容旧版 V1 路由策略。

|Community|名称|地址段类型|
|---|---|---|
|`21859:902`|LOCAL-902|Undeclared，未宣告地址段|
|`21859:932`|LOCAL-932|Declared，已宣告地址段|

### **5.1 Declared 与 Undeclared**

可以初步理解为：

- **Declared**：在内部地址段管理或宣告策略中标记为已宣告。
    
- **Undeclared**：在相应管理或策略中标记为未宣告。
    

这里的 Declared 具体指哪一层级的宣告状态，需要内部定义确认。不能直接等同于某个 Peer 当前的 Advertised Routes。

### **5.2 新旧版本对比**

|功能维度|V1 标签|其他已知标签|
|---|---|---|
|未宣告地址段分类|`902`|未知|
|已宣告地址段分类|`932`|未知|
|ND 内部传播|未知|`190`|
|ND Peer 宣告控制|未知|`290`|

目前不能推断 `902 → 190`、`932 → 290` 的迁移映射。V1 分类标签与 ND 传播控制标签描述的维度不同，也可能共存。

## **6. 实际 BGP 路由分析案例**

假设在 CR 上查询到：

```
Prefix: 203.0.113.0/24
AS Path: 64500
Community:
  21859:190
  21859:290
  21859:932
```

|字段|分析|
|---|---|
|Prefix|当前检查的目标网段|
|AS Path|AS_PATH 最右侧为 64500，通常表示起源 AS|
|`190`|具有 ND 内部传播标签|
|`290`|具有 ND Peer 宣告控制标签|
|`932`|具有 V1 已宣告地址段分类标签|

### **6.1 排查为什么没有向某个 Peer 宣告**

```
查询目标 Prefix
       |
       v
检查 BGP Route 是否存在
       |
       v
检查 Community
       |
       v
检查 Export Policy
       |
       v
检查目标 EBGP Peer 状态
       |
       v
检查 Advertised Routes
       |
       v
确认是否实际宣告
```

例如排查为什么没有向 AS4229 宣告某前缀：

1. 确认目标 Prefix 是否存在于起源 CR 的 BGP 表。
    
2. 检查路由携带的 Community，包括 `190`、`290`、`902`、`932`。
    
3. 检查面向 AS4229 的 Export Policy 是否允许该前缀。
    
4. 检查是否有 Prefix List、Route Map 或其他过滤条件。
    
5. 查询该 EBGP 邻居的 Advertised Routes，确认最终宣告状态。
    

不能只根据 `290` 或 `932` 判断已经向 AS4229 宣告。


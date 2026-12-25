# su


c3edge
Welcome@888!

# CLI

##  circuit id//bgp peer ip

在 **FE 2.0** 的「报障供应商（Fault Escalated）」流程及日常网络运维中，**IPT BGP 的 Peer IP** 指的是：

**我方路由器与上游公网运营商（Transit Provider，如 Lumen, Arelion/Telia, Cogent, NTT 等）建立 BGP 对等体（BGP Peer）互联时，

<u>对方（供应商侧）所使用的互联接口 IP 地址</u>

。**

为什么在 FE2.0 报障时填写它？（对应字段：`Circuit id / Peer ip`）

在向供应商报障界面中，该字段通常要求二选一填写：

- **如果是专线 / 传输线路故障**：填写供应商的 **Circuit ID**（线路电路编号）。
- **如果是 IPT（公网带宽 / IP Transit）故障**：公网运营商往往没有像传输线路那样的长途 Circuit ID，**供应商系统是通过 BGP 互联的 Peer IP 来唯一定位客户与端口业务的**。
    
    - 供应商 NOC 拿到该 Peer IP 后，可直接在设备后台搜索该 Neighbor IP，秒级定位到互联的物理板卡端口、BGP Session 状态、光衰以及流量状态。

### 二、实际填写规范与例子

在 `Circuit id/Peer ip` 字段中：

- **标准填写**：直接填写**供应商对端的互联 IP**（即 BGP Neighbor IP）。
    
    - _例如_：`198.32.160.1`
- **更严谨的推荐写法**：同时附上对端 IP 和我端 IP（便于供应商双向核对互联网段）：
    
    - _例如_：`Peer IP: 198.32.160.1 (Vendor) / Local IP: 198.32.160.2 (Zenlayer)`

### 如何获取某个 IPT 的 Peer IP？

1. **设备命令行查看**：
    
    - 登录该节点直连的骨干边缘路由器（Edge Router），执行查看对应供应商的 BGP 配置或状态：
        
        - Juniper：`show bgp summary | match

<Vendor_Name>`或`show configuration protocols bgp | match <Vendor_Name> `* Cisco：`show ip bgp summary | include </Vendor_Name>`

- 输出中的 `Neighbor` 列表对应的 IP 即为 **Peer IP**。

2. **查开通单（Delivery Notice / LOA）或资产系统（Netbox / CMDB）**：
    
    - 找到该节点的 IPT 采购记录，其中“互联互通（Interconnection IP /30 或 /31）”信息里标注为 **Gateway / Provider IP** 的即为 Peer IP。

</Vendor_Name>



![[IMG-20261223130423046.png]]


https://zenlayer.atlassian.net/wiki/x/VYEGhQI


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


# ript定位

https://zenlayer.atlassian.net/wiki/x/UQDOQQM

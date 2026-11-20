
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
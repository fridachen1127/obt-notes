

# chassis

| 单词        | 含义        |
| --------- | --------- |
| Cabinet   | 机柜        |
| Rack      | 机架        |
| Chassis   | 机箱、设备主体框架 |
| Slot      | 插槽        |
| Line Card | 业务板卡、线卡   |
| Port      | 端口        |

```
show chassis routing-engine
```

这是 **Juniper Junos** 的查询命令，用于查看路由引擎（RE）的运行状态，包括 CPU、内存、温度、主备状态及运行时间等。

### 1. 命令拆解

|关键字|含义|
|---|---|
|`show`|查看运行信息|
|`chassis`|机箱，设备硬件系统|
|`routing-engine`|路由引擎（RE），负责控制平面|

### 2. Routing Engine 是什么？

Juniper 路由器的核心架构分为两部分。

|对比|RE|PFE|
|---|---|---|
|全称|Routing Engine|Packet Forwarding Engine|
|中文|路由引擎|数据包转发引擎|
|平面|Control Plane 控制平面|Data Plane 数据平面|
|核心硬件|CPU、内存|ASIC 等转发芯片|
|职责|BGP、OSPF、IS-IS、路由计算、设备管理|查转发表、数据包转发、ACL、QoS|

RE 负责计算路由，并将转发信息下发给 PFE。

### 3. 命令输出示例

```
Routing Engine status:
  Slot 0:
    Current state                  Master
    Temperature                 35 degrees C
    CPU temperature             42 degrees C
    DRAM                      16384 MB
    Memory utilization          45 percent
    CPU utilization:
      User                      10 percent
      Background                 0 percent
      Kernel                     5 percent
      Interrupt                  2 percent
      Idle                      83 percent
    Uptime                      120 days, 3 hours
    Load averages:               1 minute   5 minute  15 minute
                                    0.45       0.32       0.28
```

|字段|含义|
|---|---|
|Slot 0|RE 所在槽位|
|Current state|当前主备角色，Master / Backup|
|Temperature|RE 温度|
|CPU temperature|CPU 温度|
|DRAM|物理内存容量|
|Memory utilization|内存使用率|
|User|用户态进程 CPU 占用|
|Background|后台低优先级进程 CPU 占用|
|Kernel|内核态 CPU 占用|
|Interrupt|中断处理 CPU 占用|
|**Idle**|**CPU 空闲率**|
|Uptime|RE 连续运行时间|
|Load averages|最近 1、5、15 分钟的平均系统负载|

具体输出字段因设备型号和 Junos 版本而异。[networkingdocs.hpe.com](https://networkingdocs.hpe.com/documentation/us/en/software/junos/cli-reference/topics/ref/command/show-chassis-routing-engine.html?utm_source=chatgpt.com)

**CPU 使用率 = 100% − Idle**

例如上述 CPU 使用率为 17%。

### 4. NOC 常见排障场景

|故障现象|排查方向|
|---|---|
|BGP 大量 Flap|RE CPU 是否过高|
|SSH 登录卡顿|CPU、内存、系统负载|
|路由收敛缓慢|RE 资源占用情况|
|设备疑似重启|Uptime、Last reboot reason|
|主备切换|Current state|
|设备高温告警|Temperature|

配合以下命令进一步排查：

```
show system processes extensive
```

查看具体进程的资源占用，例如路由协议进程 `rpd`。

```
show chassis environment
```

查看温度、风扇、电源等硬件环境。

```
show chassis alarms
```

查看机箱硬件告警。

**注意：RE CPU 跑满不一定导致业务立即丢包，因为 PFE 仍可依据已有的转发表继续转发，但可能影响 BGP 邻居维持、路由更新和设备管理。**

# fiber 


Tianao Chen - 陈天傲 12/21 13:55:22  
https://cn.fs.com/specials/fiber-patch-cables-buying-guide-s196.html  
  
Tianao Chen - 陈天傲 12/21 13:57:27  
https://cn.fs.com/blog/single-mode-cabling-cost-vs-multimode-cabling-cost-6188.html

| 维度    | Dark Fiber 裸线  | XC         | Pigtail 尾纤/ Patch Cord跳线 |
| ----- | -------------- | ---------- | ------------------------ |
| 本质    | 光纤资源           | 物理互连服务     | 光纤器件                     |
| 典型范围  | 跨机房、城域、长途      | 机房内部       | 设备、机柜、配线架                |
| 典型距离  | 公里级            | 数十至数百米     | 数米级                      |
| 提供方   | Fiber Provider | IDC / Colo | 客户、施工方                   |
| 常见费用  | 光纤租赁费          | 安装费、月租费    | 材料费                      |
| 故障责任方 | 光纤供应商          | IDC 服务商    | 驻场运维人员                   |

![[IMG-20261221170153758.png]]
### Dark Fiber（暗光纤）

已铺设但尚未点亮的光纤资源，供应商交付物理纤芯，客户自行部署光传输设备。

- **Dark** 指尚未承载光信号。
- 客户自行配置光模块或 DWDM、OTN 等设备。
- 可承载 10G、100G、400G 等业务，具体取决于光纤和传输设备。
- 点亮后，商业合同中仍可称为 Dark Fiber 服务。

### XC（Cross Connect）互联

数据中心提供的物理互连服务。

常见连接场景：

- 客户机柜 ↔ 运营商 MMR
- 客户机柜 ↔ 另一客户机柜
- 客户机柜 ↔ IX 交换平台
- 客户机柜 ↔ Dark Fiber 交付端口
### 尾纤，跳线
![[IMG-20261221131735306.png]]

| 维度     | Pigtail 尾纤 | Patch Cord 跳线 |
| ------ | ---------- | ------------- |
| 每芯接头数量 | 1 个        | 2 个           |
| 一端     | 光纤接头       | 光纤接头          |
| 另一端    | 裸纤         | 光纤接头          |
| 连接方式   | 熔接 + 插接    | 两端插接          |
| 常见位置   | ODF 内部     | 设备与 ODF 之间    |
| 更换难度   | 较高         | 较低            |

![[IMG-20261221132608040.png]]

|光纤类型|A 端|B 端|
|---|---|---|
|跳线（Patch Cord）|插接|插接|
|尾纤（Pigtail）|插接|熔接|

**简单记忆：熔接类似焊接，插接类似插拔网线。**
###  光纤接头：LC，SC

![[IMG-20261221132108206.png]]

![[IMG-20261221135707236.png]]

| 维度   | LC               | SC                   |
| ---- | ---------------- | -------------------- |
| 英文全称 | Lucent Connector | Subscriber Connector |
| 中文俗称 | 小方头              | 大方头                  |
| 插芯直径 | 1.25 mm          | 2.5 mm               |
| 固定方式 | 弹性卡扣式            | 推拉式                  |
| 接口密度 | 高                | 较低                   |
| 常见场景 | SFP/SFP+ 光模块     | ODF、光猫、FTTH          |

| 跳线规格  | 典型连接场景    |
| ----- | --------- |
| LC-LC | 光模块 ↔ 光模块 |
| SC-SC | 配线架 ↔ 配线架 |
| LC-SC | 光模块 ↔ 配线架 |

| 缩写 / 术语     | 英文全称                        | 中文      | 主要作用          |
| ----------- | --------------------------- | ------- | ------------- |
| IDC         | Internet Data Center        | 互联网数据中心 | 提供机房基础设施      |
| DCI         | Data Center Interconnect    | 数据中心互连  | 连接不同数据中心      |
| DF          | Dark Fiber                  | 暗光纤、裸纤  | 提供未点亮的光纤资源    |
| XC          | Cross Connect               | 交叉互连    | 实现机房内部物理连接    |
| MMR         | Meet-Me Room                | 互连机房    | 运营商及客户集中互连区域  |
| MDF         | Main **Distribution Frame** | 主配线架    | 集中管理通信线路      |
| ODF         | Optical Distribution Frame  | 光纤配线架   | 光纤成端、熔接、跳接及管理 |
| Pigtail     | Fiber Pigtail               | 尾纤      | 与干线光缆熔接       |
| Patch Cord  | Fiber Patch Cord            | 光纤跳线    | 连接设备与配线架      |
| Transceiver | Optical Transceiver         | 光模块     | 光电信号转换        |

### 熔接，插接

在光纤通信中，**熔接（Fusion Splicing）** 和 **插接（Connector Mating）** 是两种不同的光纤连接方式。

| 维度   | 熔接（Fusion Splicing） | 插接（Connector Mating）                                                                                                                             |
| ---- | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| 连接原理 | 通过电弧高温将两根光纤熔合       | 通过连接器将光纤端面对准连接                                                                                                                                   |
| 连接对象 | 裸纤与裸纤               | 光纤接头与适配器或设备接口。<br><br>利用预先安装好的光纤接头，通过适配器（Adapter）或光模块接口实现光信号传输。<br><br>常见形式：<br><br>- LC 接头插入 SFP 光模块。<br>- SC 接头插入 ODF 配线架。<br>- 两根跳线通过光纤适配器连接。 |
| 连接性质 | 永久性连接               | 可拆卸连接                                                                                                                                            |
| 所需工具 | 光纤熔接机、切割刀、剥纤钳       | LC / SC 接头、适配器等                                                                                                                                  |
| 典型损耗 | 约 0.02–0.1 dB       | 约 0.2–0.5 dB                                                                                                                                     |
| 维护难度 | 较高                  | 较低                                                                                                                                               |
| 常见场景 | 干线光缆、ODF 内部、断纤修复    | 光模块、设备端口、ODF 面板                                                                                                                                  |


# link card  

在数据中心与网络运维中，**“板卡”（通常对应英文 Line Card / Board）**既指大型模块化网络设备的硬件组件，也是在当前 **FE2.0 故障管理规范** 中被独立分类的专项故障类型。

### 硬件概念

在框式（Chassis）路由器、交换机或传输（OTN/DWDM）设备中，设备并非固定一体式，而是由一个机框底板（Backplane）和多个可插拔的**板卡（槽位模块）**组成：

1. **业务板卡 / 业务线卡（Line Card / Interface Card）**：
    
    - 负责具体的网络数据转发与接口接入（如提供若干个 10G/100G/400G 端口）。
2. **主控板（Supervisor / Route Processor / MPU）**：
    
    - 设备的大脑，负责控制面协议（BGP/OSPF 等计算）、管理、配置及下发转发表项。
3. **交换网板（Switch Fabric / SFM）**：
    
    - 负责各个业务线卡之间高速背板数据交换的交叉矩阵板卡。

### FE2.0 

根据 [https://zenlayer.atlassian.net/wiki/spaces/MO/pages/14128316494/FE2.0](https://zenlayer.atlassian.net/wiki/spaces/MO/pages/14128316494/FE2.0)，板卡故障具有明确的**故障现象**与**故障原因**归类边界：

#### 1. 故障现象：`Line Card Issue 设备板卡故障`

- **判断标准**：**设备整机没有重启**，但单张/多张**板卡发生重启、脱机（Offline）或硬件故障**，从而导致该板卡上的大面积客户端口中断、或相关的 BGP 等协议中断，最终造成客户业务中断。
- **与普通硬件故障的区别**：
    
    - `Hardware Issue`：仅指**电源模块、CPU、内存、硬盘、风扇**等硬件异常（标准中明确排除了板卡故障）。
    - `Line Card Issue`：独立用于定性板卡级别的问题。

#### 2. 故障原因（Root Cause）：`Zenlayer Device Issue`

- 当故障是由 Zenlayer 自有网内设备的板卡故障引发时，故障原因选择 `Zenlayer Device Issue`（标准中注明：_我们自己网内设备故障导致，这里包括板卡故障_）。
- _注：普通的模块、电源、内存故障则对应_ `Zenlayer Hardware Issue`。

### //nic


Tianao Chen - 陈天傲 12/21 14:01:43  
网卡说实话我们不大研究，但我一般都是优先看制造商官网，比如 Dell  
  
Tianao Chen - 陈天傲 12/21 14:02:36  
路由器/交换机这样的网络设备板卡我们也都是看厂商官方文档  
  
Tianao Chen - 陈天傲 12/21 14:03:04  
如果找不到官方文档入口的话，拿着线索问问 AI

![[IMG-20261221103527569.png]]


| 维度        | 板卡（Line Card / Board）        | 网卡（NIC）                               |
| --------- | ---------------------------- | ------------------------------------- |
| **英文全称**  | Line Card                    | Network Interface Card                |
| **中文名称**  | 业务板卡、线卡                      | 网络接口卡、网卡                              |
| **设备归属**  | 网络设备                         | 服务器、算力设备                              |
| **安装设备**  | 骨干路由器、核心交换机、OTN 波分传输设备       | BMC 裸金属服务器、虚拟化物理主机、存储服务器              |
| **主要功能**  | 高速端口接入、二三层硬件转发、连接交换矩阵        | 主机网络接入、数据封装与收发、网络处理卸载                 |
| **硬件形态**  | 插入网络设备机框专属槽位的模块              | PCIe 扩展卡、板载网卡（LOM）、智能网卡（SmartNIC/DPU） |
| **端口密度**  | 较高                           | 相对较低                                  |
| **典型规格**  | 48 × 25G、36 × 100G、32 × 400G | 2 × 25G、4 × 10G、2 × 100G              |
| **故障影响面** | 多条链路、多个客户                    | 通常为单台服务器                              |

|所在位置|硬件组件|作用|
|---|---|---|
|服务器内部|NIC|负责服务器网络收发|
|设备之间|Patch Cord / DAC / AOC|提供物理连接|
|网络设备内部|Line Card|提供物理端口及业务转发|
|网络设备内部|Switch Fabric|实现不同板卡之间的数据交换|

固定式交换机（Fixed Switch）通常将端口及转发芯片集成在主板上，没有独立可插拔的业务线卡。

| 分类维度       | 板卡故障（Line Card）                 | 网卡故障（NIC）                         |
| ---------- | ------------------------------- | --------------------------------- |
| **产品线**    | IPT / SDN / OTN                 | BMC / ECP（ZEC）/ MHS               |
| **故障现象**   | `Line Card Issue`               | `Hardware Issue` 或 `Server Issue` |
| **故障现象中文** | 设备板卡故障                          | 设备硬件问题或服务器故障                      |
| **现象定义**   | 整机未重启，但板卡重启或故障导致大面积客户端口或 BGP 中断 | 服务器硬件组件异常                         |
| **故障原因**   | `Zenlayer Device Issue`         | `Zenlayer Hardware Issue`         |
| **原因定义**   | 自有网络设备故障，包括板卡故障                 | 自有设备的 CPU、内存、网卡等硬件部件故障            |


#### 板卡故障（Line Card Issue）

- **影响范围**
    
    - 同一板卡上的多个客户业务端口同时 Down。
    - 多条聚合链路（LAG）成员接口同时 Down。
    - 多个 BGP 邻居同时中断。
    - 整机可能仍然正常运行。
- **排查重点**
    
    - ASIC 芯片异常或挂死。
    - 板卡脱机（Offline）。
    - 板卡异常重启（Restart）。
    - 电源供电异常。
    - 背板或交换矩阵通信异常。

#### 网卡故障（NIC Issue）

- **影响范围**
    
    - 通常影响单台服务器。
    - 存在 Bonding 冗余时，可能表现为单网口 Down、丢包或可用带宽下降。
    - 无冗余时，可能导致整台服务器网络失联。
- **排查重点**
    
    - PCIe 报错（AER）。
    - 网卡驱动异常（Driver Issue）。
    - 网卡固件异常（Firmware Issue）。
    - 网卡死锁（Hang）。
    - 网卡硬件损坏。
- **处理方式**
    
    - 重置网卡或重新加载驱动。
    - 更新驱动或固件。
    - 必要时重启操作系统。
    - 联系现场更换 PCIe 网卡（RMA）。

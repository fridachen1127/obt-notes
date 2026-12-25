

# raid

【【硬核科普】磁盘阵列是什么东西？为什么需要磁盘阵列？不同阵列之间的区别是什么？】 
https://www.bilibili.com/video/BV1VJ411s7T5/?share_source=copy_web&vd_source=3e18928c161f33f00e18034955f89089

## abod->raid
###  abod

just a bunch of disk
两个磁盘是完全独立的数据仓库

cons
- 浪费磁盘性能：只需要+调用disk a的数据，disk b在闲置

### raid

raid 全称
只能看到阵列盘，不能看到子磁盘
raid等级0-7

![[IMG-20261211170356687.png]]

## raid 0 并发

pros
- 连续读写性能翻倍提升
cons
- 无法提升随机读写性能（考验硬盘的寻道和寻址能力）
- 木桶短板：单块磁盘读写性能较弱，导致整体raid 0 读写能力弱于单块磁盘

![[IMG-20261211162003314.png]]



## raid 1 镜像


两个磁盘数据完全一模一样，自动实时备份
安全
空间利用率，速度最低
## raid 2 海明码校验 纠错

2^n

写入，读取都需要校验码，性能开销比较大，使用少

![[IMG-20261211172902579.png]]

![[IMG-20261211172921437.png]]





## raid 3 容灾恢复码

![[IMG-20261211173055301.png]]

恢复码的性能消耗相较于海明码比较少
性能接近raid 0

## raid 4

各组共用一个整体的恢复码

## raid 5 使用最多（NAS）

数据盘太多，单独1个恢复盘的数据块没有做完，下一次写入无法进行

![[IMG-20261211173608429.png]]


## raid 6

坏了2块磁盘还能恢复
![[IMG-20261211173702348.png]]


## raid 7

资料比较少
## 嵌套

### 组建顺序，容量计算

**组建顺序从物理盘往上看，容量也从底层小组开始算。** 按图里的盘数，假设每块盘都是 **2 TB**。

|步骤|RAID 10（RAID 1+0）|RAID 50（RAID 5+0）|
|---|---|---|
|① 物理盘分组|4 块盘分成 **2 组**，每组 2 块|9 块盘分成 **3 组**，每组 3 块|
|② 组内算可用容量|先做 **RAID 1 镜像**。两块盘存同一份数据，每组可用 **2 TB**|先做 **RAID 5**。校验占相当于一块盘的容量，每组可用 **`(3 − 1) × 2 TB = 4 TB`**|
|③ 组间算总容量|再用 **RAID 0** 把两组做条带化，**`2 × 2 TB = 4 TB`**|再用 **RAID 0** 把三组做条带化，**`3 × 4 TB = 12 TB`**|

图上虽然把 **RAID 0** 画在最上面，组建时它是最后一层。**组内先扣掉镜像或校验占的空间，外层 RAID 0 再把各组的可用容量加起来。**
### raid 10

![[IMG-20261211173752258.png]]

###  raid 50

![[IMG-20261211173816314.png]]



# console arch basic


## disk


在电脑或云主机配置里，Disk（磁盘）可以按用途、硬件类型、接口或协议，以及部署方式来分类。同一块盘可以同时有多个描述，比如 512 GB NVMe SSD 系统盘。

| 分类维度   | 常见分类                                                  | 看配置时怎么理解                                            |
| ------ | ----------------------------------------------------- | --------------------------------------------------- |
| 用途     | Boot Disk / System Disk 启动盘／系统盘、Data Disk 数据盘         | 这块盘用来启动操作系统，还是存放业务数据、文件和镜像                          |
| 硬件类型   | HDD（Hard Disk Drive，机械硬盘）、SSD（Solid-State Drive，固态硬盘） | HDD 用旋转盘片存储，SSD 通常用闪存，访问延迟更低                        |
| 接口或协议  | SATA、SAS、NVMe                                         | HDD 常见 SATA、SAS。SSD 可以用 SATA、SAS，也可以通过 PCIe 使用 NVMe |
| 部署方式   | Local Disk 本地盘、Cloud Disk / Cloud Volume 云盘／云硬盘       | 本地盘的存储介质位于主机上。云盘通常由独立的存储服务提供，再挂载给云主机                |
| 云盘性能档位 | 通用型、高性能型等                                             | 各云厂商的命名不同，具体看 IOPS（每秒读写操作数）和吞吐量（每秒传输的数据量）           |

**结合具体配置看**

| 配置写法                            | 拆开理解                                                |
| ------------------------------- | --------------------------------------------------- |
| Boot Disk · 512 GB NVMe SSD | `Boot Disk` 是用途，`512 GB` 是容量，`NVMe` 是协议，`SSD` 是硬件类型 |
| Data Disk · 2 TB SATA HDD   | 一块用于存数据的 2 TB 机械硬盘，使用 SATA 接口                       |
| Boot Disk · 50 GB Cloud SSD | 一块用于启动云主机的 50 GB SSD 云盘。`Cloud SSD` 通常是云平台提供的存储规格   |

如果配置表里同时有 Boot Disk、Disk Type、Disk Size，可以分别读成 系统盘、磁盘规格、磁盘容量。`Disk Type` 在电脑配置里常写 `HDD`、`SSD` 或 `NVMe SSD`，在云平台上也可能写具体的云盘档位。



##  memory  hierarchy

![[IMG-20261124153711321.png]]

https://notes.cs61c.org/content/caches-intro/memory-hierarchy/


| 体系结构中的位置 | 英文术语                             | 手机／电脑配置里的叫法            | 常见技术或设备                                               | 配置示例                           |
| -------- | -------------------------------- | ---------------------- | ----------------------------------------------------- | ------------------------------ |
| 寄存器      | Registers                        | 通常很少单独列出               | CPU 或 GPU 核心内部的寄存器                                    | RISC‑V `x0–x31`                |
| CPU 缓存   | CPU Cache                        | L1／L2／L3 缓存            | 通常用 SRAM（Static RAM）                                  | `32 MB L3 Cache`               |
| 系统主存     | Main Memory / System Memory      | 内存／运存，配置常写 RAM         | DRAM，如 DDR5、LPDDR5X                                   | `16 GB DDR5 RAM`               |
| GPU 内存   | VRAM（Video Random Access Memory） | 显存                     | 独显通常用专用 DRAM，如 GDDR6、GDDR7 或 HBM。手机 GPU 和电脑核显通常共享系统主存 | `8 GB GDDR6 VRAM`              |
| 辅存／持久存储  | Secondary Storage                | 存储，手机也常写 Flash Storage | SSD 和手机存储通常用 NAND 闪存。HDD 用磁性盘片                        | `512 GB NVMe SSD`、`256 GB UFS` |


「8 核」是指一颗 CPU 里有 8 个物理处理核心（cores）。 每个核心都能执行指令。操作系统可以把不同任务分配给多个核心，所以多核对同时运行多台虚拟机、编译代码等场景有帮助。

| 配置里的写法                | 意思                                                                                  |
| --------------------- | ----------------------------------------------------------------------------------- |
| 8 核（8 cores）      | CPU 有 8 个物理核心                                                                       |
| 8 核 16 线程（8C/16T） | 8 个物理核心，操作系统看到 16 个逻辑处理器。同一核心上的两个线程会共享核心资源                                          |
| 6P + 8E           | 6 个性能核（Performance cores）加 8 个能效核（Efficient cores），一共 14 个物理核心。部分 Intel 处理器会这样标 |
| Ryzen 7 / Core i7 | AMD 和 Intel 各自的产品系列名。型号里的 7 表示产品档次，具体核心数要看完整型号                                  |


| 对比          | AMD                                 | Intel                                         |
| ----------- | ----------------------------------- | --------------------------------------------- |
| 常见电脑 CPU 系列 | **Ryzen**，如 Ryzen 5、Ryzen 7         | **Core**，如 Core i5、Core i7、Core Ultra 7       |
| 指令集         | 常见 Ryzen 电脑用 **x86-64**             | 常见 Core 电脑也用 **x86-64**，两者通常可以运行同一套 x86-64 软件 |
| 核心设计        | 很多 Ryzen 型号使用同类核心，部分型号搭配标准核心和更紧凑的核心 | 部分 Core 型号混用 **P 核和 E 核**，也有其他配置              |
| 硬件平台        | 台式机要配对应的 AMD 插槽和主板                  | 台式机要配对应的 Intel 插槽和主板                          |


# 关80，443

主要是出于**中国大陆 ICP 备案合规要求**，防止客户直接使用云服务器搭建未经备案的公网网站。

### 1. 为什么是 80 和 443？

|端口|协议|用途|
|---|---|---|
|TCP 80|HTTP|明文网站访问|
|TCP 443|HTTPS|加密网站访问|
|UDP 443|QUIC / HTTP/3|新一代 Web 访问|
|TCP 22|SSH|Linux 远程管理|
|TCP 3389|RDP|Windows 远程桌面|

80 和 443 是公网网站最常用的服务端口，关闭它们可以有效限制未经审核的 Web 服务上线。

### 2. 为什么涉及合规？

根据工信部《非经营性互联网信息服务备案管理办法》，在中国境内提供非经营性互联网信息服务需要履行备案手续，包括仅通过 IP 地址访问的网站。 [fgw.sh.gov.cn](https://fgw.sh.gov.cn/cmsres/5b/5b1196fae47947dabf373ab38edb5b27/69a66ab4b5130774de42358b80f538eb.pdf?utm_source=chatgpt.com#page=1)

对于 Zenlayer 这样的云服务商，默认关闭相关端口可以降低违规接入风险。

这是厂商采取的合规管控措施，法规本身并未统一规定必须关闭这两个端口。

### 3. 为什么只关闭入向（Inbound）？

假设客户购买了一台 ZEC 云服务器。

|流量方向|场景|是否受该策略影响|
|---|---|---|
|Internet → ZEC:80|外部用户访问客户网站|❌ 受限|
|Internet → ZEC:443|外部用户访问客户 HTTPS 服务|❌ 受限|
|ZEC → Internet:443|云服务器访问外部 API|✅ 不受影响|
|ZEC → Internet:80|云服务器下载软件包|✅ 不受影响|
|Internet → ZEC:22|SSH 登录服务器|✅ 不受该策略影响|

### 4. 从 NOC 排障角度理解

如果客户反馈国内 ZEC：

- Ping 正常
- SSH 正常
- Nginx 正常运行
- 操作系统防火墙已放行
- 80、443 仍然访问超时

就需要考虑**云平台层面的默认入向访问控制策略**，并检查备案状态及端口开放条件。

截图没有说明具体是在安全组、宿主机还是上游网络 ACL 实施限制，也没有明确是否覆盖 UDP 443，需要结合内部配置确认。


# 宿主机故障 Hypervisor

https://zenlayer.atlassian.net/wiki/x/FIAa3AI


| **Label**                                                                                                                                                                                                                                                                                                             | **问题**                                                       | **方案**                                                                                                                                                                                                                                                                  |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **MEX2B-106-2-28016X-B-01**                                                                                                                                                                                                                                                                                           | Critical Interrupt<br><br>Sensor-specific Discrete           |                                                                                                                                                                                                                                                                         |
| [**BOG2A-AN25-8-28593**](https://zencloud.zenlayer.net/#/cloud-server/device/server_view?uuid=2752fd46-a1c0-4744-9d45-421d001fbc4c&server_id=28593&flag=0&up_flag=0 "https://zencloud.zenlayer.net/#/cloud-server/device/server_view?uuid=2752fd46-a1c0-4744-9d45-421d001fbc4c&server_id=28593&flag=0&up_flag=0")     | Uncorrectable ECC (UnCorrectable ECC \| DIMMB3)              |                                                                                                                                                                                                                                                                         |
| **BOG2A-AN20-9-28604**                                                                                                                                                                                                                                                                                                | Uncorrectable ECC (UnCorrectable ECC \| DIMMA2)              |                                                                                                                                                                                                                                                                         |
| [**JNB2B-DC21B27-2-17608**](https://zencloud.zenlayer.net/#/cloud-server/device/server_view?uuid=2c5486dc-cf0e-4529-a384-79f8f672f30c&server_id=17608&flag=0&up_flag=0 "https://zencloud.zenlayer.net/#/cloud-server/device/server_view?uuid=2c5486dc-cf0e-4529-a384-79f8f672f30c&server_id=17608&flag=0&up_flag=0")  | state: warning  <br>type: Memory                             | 已更换 B5的内存条.                                                                                                                                                                                                                                                             |
| **IAD4E-1399-6-27994**                                                                                                                                                                                                                                                                                                | B13内存错误                                                      | 需要迁移50到其他设备<br><br>迁移30台后发现内存major_page_faults 还是存在<br><br>**1.最终还是重重设置大页配置才能完全解决。**                                                                                                                                                                                    |
| **LOS1A-1812-7-12247**                                                                                                                                                                                                                                                                                                | 软raid5 最后一块硬盘失效。                                             | 迁移vm到备机上,新加需要2-4周时间。<br><br>增加一块硬盘,有风险？                                                                                                                                                                                                                                 |
| [**HAN1B-K12B-12-25835**](https://zencloud.zenlayer.net/#/cloud-server/device/server_view?uuid=292f9631-e9d6-4609-ade9-ccfe3a03b577&server_id=25835&flag=0&up_flag=0 "https://zencloud.zenlayer.net/#/cloud-server/device/server_view?uuid=292f9631-e9d6-4609-ade9-ccfe3a03b577&server_id=25835&flag=0&up_flag=0")    | 软raid5 最后一块硬盘失效。                                             | 增加一块硬盘,有风险？                                                                                                                                                                                                                                                             |
| [**IAD4E-13098-4-27998**](https://zencloud.zenlayer.net/#/cloud-server/device/server_view?uuid=4727d03b-95a0-409d-ac25-dd5c258f34d8&server_id=0&flag=0&up_flag=0 "https://zencloud.zenlayer.net/#/cloud-server/device/server_view?uuid=4727d03b-95a0-409d-ac25-dd5c258f34d8&server_id=0&flag=0&up_flag=0")            | 2024-11-28出现CPU告警，warn级别，CPU 2 is throttled，新发现的告警，存在一定的宕机风险 | 有125台vm 需要找5台64核心的设备进行迁移操作,通知售前（唐亚军）CID`52461` 设备已装备好                                                                                                                                                                                                                   |
| [**MEX2B-207-2-12181**](https://zencloud.zenlayer.net/#/cloud-server/device/server_view?uuid=d9fad773-cc13-4537-88b8-1cb92041a9fc&server_id=0&flag=0&up_flag=0 "https://zencloud.zenlayer.net/#/cloud-server/device/server_view?uuid=d9fad773-cc13-4537-88b8-1cb92041a9fc&server_id=0&flag=0&up_flag=0")              | 内存故障 Generic Discrete<br><br>Assertion Event                 | TT 2台vm，现有资源可以迁移.迁移到(**28010**) 售前支持(张腾飞）                                                                                                                                                                                                                               |
| [**HAN1B-A07-5-27760**](https://zencloud.zenlayer.net/#/cloud-server/device/server_view?uuid=074c6861-f196-4bfd-a336-77f4b3552af1&server_id=27760&flag=0&up_flag=0 "https://zencloud.zenlayer.net/#/cloud-server/device/server_view?uuid=074c6861-f196-4bfd-a336-77f4b3552af1&server_id=27760&flag=0&up_flag=0")      | 网卡突然丢包率大增<br><br>重新在交换机上updown端口正常了.                         | TT 2台vm，现有资源可以迁移.迁移到(**27767**) 售前支持(张腾飞）                                                                                                                                                                                                                               |
| [**IAD4E-13100-2-2-14444**](https://zencloud.zenlayer.net/#/cloud-server/device/server_view?uuid=0976ddc3-fd88-4eff-a192-be450bf99b67&server_id=14444&flag=0&up_flag=0 "https://zencloud.zenlayer.net/#/cloud-server/device/server_view?uuid=0976ddc3-fd88-4eff-a192-be450bf99b67&server_id=14444&flag=0&up_flag=0")  | 重复绑核两台都需要重启下,做一下重新绑枋                                         | `Playable(cid:52707) 客户2024-12-10 目前还在密集使用，未确认时间.`<br><br>售前: 唐亚军/许剑波                                                                                                                                                                                                   |
| [**BOM3D-K19-3-**](https://zencloud.zenlayer.net/#/cloud-server/device/server_view?uuid=f046177b-3769-42a9-8693-e5df2951c51e&server_id=0&flag=0&up_flag=0 "https://zencloud.zenlayer.net/#/cloud-server/device/server_view?uuid=f046177b-3769-42a9-8693-e5df2951c51e&server_id=0&flag=0&up_flag=0")**21100**          | bcm网卡固件版本问题导致<br><br>会收到vlan的广播包                             | 升级bcm网卡的固件 到[Broadcom NetXtreme-E Network Device Firmware 22.0 \| Driver Details \| Dell Hong Kong](https://www.dell.com/support/home/en-hk/drivers/driversdetails?driverid=npnt5)<br><br>22.00.07.60<br><br>云网5台 李浩<br><br>10076 2台<br><br>21102 3台<br><br>`58346` 姜一凡 |
| [**JKT3E-H01-4-2-16384**](https://zencloud.zenlayer.net/#/cloud-server/device/server_view?uuid=642b36d2-1535-4a89-97e7-d59270ff4d64&server_id=16384&flag=0&up_flag=0 "https://zencloud.zenlayer.net/#/cloud-server/device/server_view?uuid=642b36d2-1535-4a89-97e7-d59270ff4d64&server_id=16384&flag=0&up_flag=0")    | E810网卡vf丢包问题 三台vm                                            | 迁移宿主机到16392<br><br>郭向阳                                                                                                                                                                                                                                                  |
| [**IAD4E-13098-5-27999**](https://zencloud.zenlayer.net/#/cloud-server/device/server_view?uuid=4601e7bf-6198-40f8-bf2f-93391ba2fcb5&server_id=0&flag=0&up_flag=0 "https://zencloud.zenlayer.net/#/cloud-server/device/server_view?uuid=4601e7bf-6198-40f8-bf2f-93391ba2fcb5&server_id=0&flag=0&up_flag=0")            | B6内存条出问题需要迁移<br><br>`128.14.93.237` 这台vm                     | 迁一台<br><br>售前: 唐亚军/许剑波                                                                                                                                                                                                                                                  |
| `IAD4E-1399-5-27993`                                                                                                                                                                                                                                                                                                  | 内存A12报错 迁移：107.151.128.57                                    | 迁移：107.151.128.57<br><br>售前: 唐亚军                                                                                                                                                                                                                                        |
| HAN1B-A16-5-27763                                                                                                                                                                                                                                                                                                     | 内网线缆故障                                                       | 售前: 郭向阳 bless                                                                                                                                                                                                                                                           |
| JNB2B-DC21B27-8-28644                                                                                                                                                                                                                                                                                                 | 公网线缆故障                                                       | 腾迅(`22270`):<br><br>迁移两台vm 到 宿主机ID:17608<br><br>(`107.155.35.4/107.155.35.5)`<br><br>于2024-12-23 1:17恢复网线                                                                                                                                                               |
| [**JNB2B-DC21B27-2-17608**](https://zencloud.zenlayer.net/#/cloud-server/device/server_view?uuid=2c5486dc-cf0e-4529-a384-79f8f672f30c&server_id=17608&flag=0&up_flag=0 "https://zencloud.zenlayer.net/#/cloud-server/device/server_view?uuid=2c5486dc-cf0e-4529-a384-79f8f672f30c&server_id=17608&flag=0&up_flag=0")  | 内存问题，导致重启，一台之前没做内存绑定导致,另一台无法启动.                              | 腾迅(`22270`):<br><br>迁移两台vm 到 宿主机ID:28644<br><br>(`107.155.35.4/107.155.35.5)`                                                                                                                                                                                           |
| [**KHI3C-rack10-3-3-28717**](https://zencloud.zenlayer.net/#/cloud-server/device/server_view?uuid=1128ef45-dfee-4cbb-8c71-d8fb4fa1b9ed&server_id=28717&flag=0&up_flag=0 "https://zencloud.zenlayer.net/#/cloud-server/device/server_view?uuid=1128ef45-dfee-4cbb-8c71-d8fb4fa1b9ed&server_id=28717&flag=0&up_flag=0") | 内存问题                                                         | garena(3015)<br><br>袁国典<br><br>162.128.32.110  <br>162.128.32.111<br><br>迁移到： 28724                                                                                                                                                                                     |
| LIM1A-M08-7-28728                                                                                                                                                                                                                                                                                                     | 内存问题                                                         | garena(3015)<br><br>128.1.200.207<br><br>迁移到：28738                                                                                                                                                                                                                      |
| SAO4K-G15-5-28671                                                                                                                                                                                                                                                                                                     | 公网网络断，网线的问题                                                  | garena(3015)<br><br>98.98.3.168<br><br>98.98.3.169<br><br>迁移到：28622                                                                                                                                                                                                     |
| [**LIM1A-M09-5-28732**](https://zencloud.zenlayer.net/#/cloud-server/device/server_view?uuid=2634fcb9-c7f5-4b2e-8e14-74d8cda313f4&server_id=28732&flag=0&up_flag=0 "https://zencloud.zenlayer.net/#/cloud-server/device/server_view?uuid=2634fcb9-c7f5-4b2e-8e14-74d8cda313f4&server_id=28732&flag=0&up_flag=0")      | 交换机网口问题，重新updown正常有风险                                        | garena(3015)<br><br>28732 迁7台 到28738<br><br>1台迁移28729                                                                                                                                                                                                                   |
|                                                                                                                                                                                                                                                                                                                       |                                                              |                                                                                                                                                                                                                                                                         |

### 一、 硬件层面故障 (Hardware Failures)

硬件故障是导致宿主机宕机、重启或服务不可用最常见的原因，通常可通过 **IPMI/BMC** 带外日志排查定位：

<mark style="background:#fff88f">1. **内存故障 (RAM / DIMM Issue)**</mark>
    
    - **不可纠正的 ECC 错误**（如 `Uncorrectable ECC (DIMM Exx)`）：导致宿主机系统崩溃、蓝屏或直接重启。
    - **内存硬件老化或异常缺页**（如频繁 `major_page_faults`），影响宿主机内存映射，甚至导致其上虚拟机无法启动或运行异常。
2. **CPU 异常与过温保护 (CPU Issue / Thermal Trip)**
    
    - **高温保护**：风扇停转或散热不良触发 `Thermal Trip`，导致系统硬停机保护。
    - **CPU 降频与硬件告警**：如 `CPU is throttled` 告警、微码/核心故障，可能引起系统无响应或异常宕机。
<mark style="background:#fff88f">3. **存储与 RAID 阵列故障 (HDD/SSD & RAID Issue)**</mark>
    
    - **物理磁盘损坏**：坏道增多、SSD 寿命耗尽、掉盘。
    - **RAID 降级与损坏**：多块硬盘连续失效超出冗余能力（如软 RAID5 掉盘），导致底层存储只读或崩溃。
    - **RAID 卡/背板异常**：RAID 卡固件 Bug、电池老化、背板连接接触不良。
3. **电源与风扇故障 (Power & Fan Issue)**
    
    - 单/双路电源模块（Power Supply）告警或供电中断。
    - 散热风扇模块故障引起机箱内部过热。
4. **物理网卡及主板故障 (NIC & Motherboard Issue)**
    
    - 网卡芯片故障、VF 虚拟化接口丢包异常（如 E810 网卡 VF 丢包）。
    - 主板传感器告警（如 `Critical Interrupt Sensor-specific Discrete`）或主板总线故障。

### 二、 系统与虚拟化层软件故障 (OS & Hypervisor Issues)

1. **内核崩溃与系统卡死 (Kernel Panic / System Hang)**
    
    - 操作系统内核发生 Panic，KVM 远程控制台无响应，按键指示灯（如 CapsLock）不响应。
    - 内核软锁（Soft Lockup）或驱动程序（如网卡驱动、RAID 驱动）异常死锁。
2. **虚拟化组件 Bug (QEMU/KVM/OVS)**
    
    - QEMU 进程 Core Dump：由于异常流量冲击、端口未做 ACL 限制触发底层 QEMU Bug，导致进程退出。
    - 虚拟交换机/网络驱动异常（如 Open vSwitch 内核模块崩溃、网络瞬断）。
3. **资源枯竭 (OOM & 存储满载)**
    
    - **磁盘存储耗尽**：宿主机系统盘根分区打满，或多盘多挂载点（如 `/data`, `/data1`）因未做容量隔离导致某些挂载目录写满，使得虚拟机磁盘 I/O 挂起并宕机。
    - **内存超分与 OOM**：内存资源耗尽触发系统 OOM Killer，误杀虚拟化关键服务。

### 三、 物理网络与上联交换机链路 (Network & Link Issues)

宿主机自身可能存活，但因外部网络通信中断被判定为“机器失联”：

1. **物理层连接介质**：网线、光纤松动/断纤、光模块（AOC/DAC/光模块）损坏。
2. **交换机侧异常**：
    
    - 上联交换机端口 Down、接口频繁抖动。
    - 物理层出现大量 **CRC 错包、丢包、Drops 计数**。
    - 交换机 VLAN、Trunk 或安全限速配置错误导致网络不通。

### 四、 人为操作与维护变更 (Human Error & Maintenance)

1. **计划内维护与割接影响**：IDC 机房割接、网络维护、固件升级时未提前对齐影响范围，导致误判为突发故障。
2. **现场误操作**：
    
    - 机房驻场巡检/维修时，未核对设备 SN / U 位 / ID 灯，导致误关机或误拔插正在运行机器的网线、电源或硬盘。
3. **配置与平台误操作**：后台在操作虚拟机生命周期（如重装、释放）时误选为宿主机标签，导致宿主机被重装或关机。

### 五、 机房基础设施环境 (Data Center Infrastructure)

1. **机房供电异常**：机柜 PDU 跳闸、市电中断且 UPS/发电机未无缝切换。
2. **机房制冷失控**：机房精密空调停运，机柜局部热点温度激增导致整机柜服务器过热保护关机。

# BMC

在 IT、云计算与数据中心基础设施领域，**BMC** 主要对应两大核心方向：在云基础设施层常指 **裸金属云（Bare Metal Cloud）**，在底层硬件与运维层常指 **服务器基板管理控制器（Baseboard Management Controller）**。此外，在企业级软件中也指 **BMC Software 公司及其产品**。

以下为您梳理各个方向的核心概念与相关产品：

### 一、Bare Metal Cloud（裸机云 / 裸金属云）

**裸金属云（BMC）** 是介于“传统物理机租用（如托管主机 MHS）”与“虚拟化云服务器（如 CVM / ZEC）”之间的算力产品形态。它本质上是将**独享的物理服务器硬件**与**数据中心网络、弹性云化自动交付能力**相结合的 IaaS 计算服务。

#### 1. 核心概念与特性

- **独占物理机（No Noisy Neighbors）**：无虚拟化 Hypervisor 层，用户独占整台物理机的 CPU、内存、存储与物理网卡，彻底消除虚拟化损耗（Overhead）与邻居争抢，提供极高的单机性能、极致的重 I/O 表现与强隔离合规性。
- **云化敏捷与自服务（On-Demand & Self-Service）**：打破传统物理机数天的人工上架与配置流程，用户可在控制台按需自主选型、秒级/分钟级自动装机（PXE）、自动分配网络与弹性退订。
- **硬件免运维**：底层物理硬件、机房设施、网络路由均由服务商负责维保与 SLA 承诺，用户只需专注 OS 层及以上业务。

#### 2. 关联产品与配套组件

- **算力实例型号（Models / Specs）**：
    
    - **高频/轻量型（如 S 系列）**：常搭载单路高主频 CPU（如 AMD EPYC 或 Intel Xeon E 系列），高性价比，常用于游戏服、低延迟音视频、边缘推流。
    - **计算型/通用型（如 M / L 系列）**：搭载双路高性能多核 CPU、大内存及 NVMe 存储，适合数据库、大规模容器集群与复杂后端运算。
- **网络配套产品（Networking）**：
    
    - **公网出口（IP Transit / EIP / CIDR）**：提供优质多线 BGP/CN2 出口，支持随机器分配的默认公网 IP、弹性公网 IP（EIP）、连续 CIDR 地址段（/29~/24），以及客户自带 IP 与自带 ASN 宣告（BYOIP）。
    - **私网互联（Global VPC / SDN）**：同可用区/同机房内多台裸金属机器可通过 VPC/私有虚拟接口（PrVI）实现内网高速互通；跨机房、跨区域或与公有云（AWS、GCP、腾讯云等）互联则通过 SDN 专线（二层 Private Connect 或三层 Cloud Router）打通。
    - **NFV 网络功能虚拟化**：配套的负载均衡（LB / ZLB，支持四层 TCP 及七层 HTTP/HTTPS 流量分发）、BGP 智能网关等。
- **衍生与同类产品对比**：
    
    - **VOB（VM Over BMC）**：在高性能裸金属上虚出的独享型云主机，复用 BMC 高性能网络与网卡直通能力，且不做超卖。
    - **MHS（Managed Hosting Service，传统托管主机）**：人工上架交付、高度可定制，但缺乏云化自助弹性和自动化管理。
    - **ZEC / ECS（弹性虚拟化计算）**：基于虚拟化底座的多租户弹性云服务器。

### 二、Baseboard Management Controller（基板管理控制器）

在服务器硬件与带外管理（OOB - Out-of-Band Management）层面，**BMC** 是一颗嵌入在服务器主板上的**独立专用微控制器（SoC 芯片）**，相当于服务器主板上的“微型独立电脑”。

#### 1. 核心概念与工作原理

- **独立带外管理**：BMC 拥有自己独立的 CPU、固件、内存和专用管理网口。只要服务器接入电源插座，无论服务器主机处于**关机、蓝屏、系统死机或主操作系统网络断开**状态，BMC 均能正常运行。
- **与裸金属云的关系**：裸金属云之所以能做到自动化开关机、装机、硬件健康检测，底层正是控制系统通过专用的 OOB 交换机网络对接每台机器的硬件 BMC 接口（如通过 IPMI / Redfish 协议）实现的。

#### 2. 核心功能与技术标准

- **远程电源控制**：通过带外网络发送指令，实现服务器远程上电开机、强制关机、冷重启等。
- **KVM over IP 与虚拟媒体（vMedia）**：将远程电脑的键盘、鼠标、显示器重定向到服务器控制台，甚至远程挂载本地 ISO 镜像，无需跑机房即可排错或重装系统。
- **硬件传感监控**：实时采集主板电压、CPU/机箱温度、风扇转速、电源功率及内存 ECC 错误日志。
- **管理协议与接口**：
    
    - **IPMI（Intelligent Platform Management Interface）**：经典的带外管理通信标准。
    - **Redfish**：现代基于 RESTful API 的服务器硬件管理行业标准，逐渐替代 IPMI。

#### 3. 常见主流商业与开源产品

- **Dell iDRAC**（Integrated Dell Remote Access Controller）
- **HP iLO**（Integrated Lights-Out）
- **Supermicro IPMI / SSM**（美超微远程管理平台）
- **联想 XCC**（XClarity Controller）
- **OpenBMC**：Linux 基金会主导的开源协作项目，已被 Google、Meta、微软、浪潮等广泛采用为新一代开放式 BMC 固件。

### 三、其他常见领域的 BMC

在非硬件与云计算专属语境下，BMC 还可能指：

1. **BMC Software（企业级 IT 软件厂商）**：
    
    - **BMC Helix**：知名的 IT 服务管理与运维平台（ITSM / ITOM，包括经典产品 Remedy）。
    - **Control-M**：行业领先的企业级工作流调度与批处理自动化软件。
2. **Business Model Canvas（商业模式画布）**：
    
    - 商业咨询与产品规划中用于梳理价值主张、客户细分、收入来源等 9 大模块的可视化工具。

# 带外管理 out of band 

**带外管理（Out-of-Band Management，简称 OOB 或 OOBM）** 是数据中心、网络通信与服务器运维中的核心支撑体系。

它的本质是：**在主生产网络（业务网）之外，建立一条完全物理或逻辑隔离的、独立的专用控制通道**，专门用于对网络设备、服务器等 IT 设施进行远程监控、配置、维护和应急灾备。

### 一、带外管理（OOB）与 带内管理（In-Band）的对比

|维度|带内管理（In-Band Management）|带外管理（Out-of-Band Management）|
|---|---|---|
|**通信网络**|走生产业务网，与业务流量共享网络物理链路|独立的管理专网、独立网口或 Console 串口|
|**依赖条件**|通常依赖操作系统正常运行、网络协议栈与网卡驱动完好|不依赖业务操作系统；BMC 在主机未开机但具备待机供电时也可运行|
|**典型访问方式**|SSH、RDP、Web 生产端口、SNMP|专用 BMC 管理口（IPMI / Redfish / WebUI）、Console 串口服务器|
|**日常角色**|日常业务发布、应用配置与系统级运维|底层硬件配置、系统装机、网络故障应急管理与灾难恢复|
|**可用性风险**|生产网络拥堵、配置错误或操作系统崩溃时，可能失去管理能力（脱管）|业务网络中断或操作系统崩溃时，只要独立管理通道及相关硬件正常，仍可进行管理|
### 二、带外管理的核心组件与架构

在典型的数据中心与裸金属云（BMC）机房中，带外网络由以下几部分组成：

```
                    [ 远程运维人员 / 自动化管控系统 ]
                                  │ (VPN / 专线 / 4G 逃生通道)
                                  ▼
                    ┌────────────────────────────┐
                    │      带外防火墙 / 跳板机     │
                    └─────────────┬──────────────┘
                                  │ 独立管理网段
            ┌─────────────────────┴─────────────────────┐
            ▼                                           ▼
┌─────────────────────────┐               ┌─────────────────────────┐
│  OOB 带外汇聚/接入交换机  │               │   Console Server 串口服务器 │
└───────────┬─────────────┘               └─────────────┬───────────┘
            │ 专用管理网线 (RJ45)                        │ Console 串行线
            ▼                                           ▼
┌─────────────────────────┐               ┌─────────────────────────┐
│     服务器 (BMC/IPMI)   │               │    交换机/路由器/PDU     │
│ (独立管理芯片，如 iDRAC/iLO)│               │    (Console 控制台接口)  │
└─────────────────────────┘               └─────────────────────────┘
```

1. **终端受控端（Device End）**：
    
    - **服务器设备**：每台服务器主板配备独立的管理网口，直连 **BMC 芯片**（支持 IPMI、Redfish 协议，如 Dell iDRAC、HP iLO、联想 XCC）。
    - **网络设备**：交换机、路由器、防火墙通常提供独立的 **Management 口（以太网）** 和 **Console 串口（RJ45/RS-232）**。
    - **动力设施**：智能 PDU（电源分配单元）、UPS 的网关管理卡。
2. **带外接入交换机（OOB Switch）**：
    
    - 机柜内专门部署的接入层交换机（如 1G 以太网交换机），专供机柜内所有服务器的 BMC 口与设备管理口接入，**严禁与业务数据交换机（TOR/MIXWP）串联**。
3. **串口服务器（Console Server / Terminal Server）**：
    
    - 针对没有独立 IP 管理口或网络设备失联无法 SSH 的场景，通过多端口 Console Server（如 16/32/48 口）集中连接机架上所有网络设备的 Console 口，提供串口转网络访问能力。
4. **远程接入与保底通信路径（Backbone & Escape Path）**：
    
    - **专线/内网互通**：总部/控制器与各机房之间通过 SDN 专线、管理网专线直连。
    - **无线蜂窝网保底（4G/5G 逃生通道）**：在核心机房或边缘节点部署 4G/5G 工业路由器（CPE），一旦有线光缆被挖断或上联全断，依然能通过蜂窝移动网络远程接入带外网络进行急救。

### 三、带外管理的核心功能

1. **硬件级生命周期控制（Power & Hardware Control）**
    
    - **无条件电源管理**：不受操作系统死机影响，随时执行远程上电开机、软关机、强制断电（Hard Power Off）、冷重启（Power Cycle）。
    - **硬件状态监控**：实时采集主板电压、CPU 温度、风扇转速、电源冗余状态、内存 ECC 错误等硬件级传感日志（SEL）。
2. **虚拟控制台与挂载（KVM over IP & vMedia）**
    
    - **远程重定向**：将远程终端的屏幕、鼠标和键盘完全重定向到目标服务器，就像人直接搬着显示器坐在机房物理控制台前一样，甚至可以在 BIOS/UEFI 自检阶段进行设置。
    - **虚拟介质（Virtual Media）**：远程挂载 ISO 镜像文件，实现无网络引导下的重装系统或急救启动。
3. **自动化部署底座（Bare Metal Automation）**
    
    - 裸金属云平台（BMC 控制器）调用带外接口（Redfish / IPMI），自动配置 BIOS 启动项为 PXE 网络引导，完成自动化装机与资产初始化。
4. **网络设备“防假死”与配置救砖（Disaster Recovery）**
    
    - 网络工程师修改交换机 ACL 或路由策略时，一旦手误把自己“踢出”业务网络，只能通过带外的 Console 串口连接进去撤销错误配置。

### 四、安全与合规关键要求

由于带外管理拥有设备的**最高硬件级权限**（可直接关机、格式化磁盘、重装系统），其安全防范等级通常高于普通生产网络：

- **物理与逻辑强隔离**：严格独立的物理布线与专用 IP 地址段，禁止带外网络向公网暴露。
- **堡垒机与统一认证**：所有带外访问需经过统一跳板机（Jumpserver/Bastion），对接企业 AAA 系统（TACACS+ / RADIUS / LDAP），开启多因素认证（MFA）。
- **严格的固件管理与基线**：及时升级 BMC 固件、禁用过时的明文协议（如 Telnet、SNMPv1/v2、IPMI 1.5），推荐采用强制加密的 SSH、HTTPS 和 Redfish。


# CPE

**CPE** 是电信、计算机网络与 SD-WAN 领域非常核心的概念，全称为 **Customer Premises Equipment（用户驻地设备 / 客户前置设备）**。

### 一、核心定义

**CPE** 指的是**安装在客户物理场所（如企业分支办公室、数据中心机柜、园区或家庭），负责将客户本地局域网（LAN）接入服务商/运营商广域网络（WAN）的所有终端网络通信设备**。

它位于客户网络边界与运营商网络的交界点（Demarcation Point），相当于连接“内部业务”与“外部网络”的物理或软件桥梁。

### 二、常见业务场景中的 CPE

#### 1. SD-WAN 场景中的 CPE（企业互联的核心节点）

在 SD-WAN 架构中，CPE 通常作为**边缘网关（SD-WAN Edge）**部署在各个企业分支或数据中心：

- **多链路接入与聚合**：同时接入 MPLS 专线、宽带互联网（Internet）和 4G/5G 移动网络。
- **智能选路与隧道建立**：根据延时、抖动和丢包率自动调度流量，并通过 IPsec 等安全协议建立跨分支/上云的虚拟专线。
- **集中云端管控（ZTP）**：支持零接触上线（Zero Touch Provisioning），通电插网线后自动从云端控制器（Controller）拉取配置，无需工程师到场。

#### 2. 无线通信中的 4G/5G CPE（无线网关）

常指配备 SIM 卡槽与高增益天线的移动宽带设备：

- **功能**：将 4G/5G 蜂窝网络信号转换为本地有线以太网或 Wi-Fi 信号。
- **典型用途**：
    
    - 光纤未覆盖或铺设成本高的临时办公点、工业物联网、偏远分支机构。
    - **机房带外管理（OOBM）的逃生通道**：作为备用上联出口，当机房主光缆中断或业务网络瘫痪时，运维人员通过 4G/5G CPE 拨入带外交换机/Console Server 抢修设备。

#### 3. 传统宽带与电信接入

- 家庭或企业早期的 ADSL Modem、光猫（ONT/ONU）、企业级接入路由器、PBX 电话交换机等，在电信定义中均属于传统 CPE。

### 三、CPE 的形态演进与分类

随着网络功能虚拟化（NFV）的发展，CPE 从专用硬件逐渐演进出多种形态：

形态

名称与概念

特点与优势

**Traditional CPE**

**专用硬件 CPE**

传统网络厂商的软硬一体专用设备（如专用路由器/防火墙）。性能稳定但缺乏灵活性，升级换代需更换物理盒子。

**uCPE**

**通用 CPE（Universal CPE）**

基于通用 x86 / ARM 白盒硬件服务器。底层跑轻量级虚拟化系统，支持以虚拟网络功能（VNF / CNF）的形式按需灵活加载 SD-WAN、防火墙、路由等不同厂商的软件。

**vCPE**

**虚拟化 CPE（Virtual CPE）**

纯软件形态，以虚机（VM）或容器部署在公有云（AWS/Azure/GCP）或服务商的边缘机房 POP 点内，用于云端流量汇聚。

### 四、总结

- **广义上**：只要放在客户现场用来接入服务商网络的设备，都叫 CPE。
- **在 SD-WAN / 组网语境下**：特指放在各分支节点、负责连接控制面与建立企业互联隧道的 **SD-WAN 边缘网关设备**。
- **在带外（OOBM）/ 应急场景下**：常指用于**无线保底逃生**的 **4G/5G 工业路由器**。
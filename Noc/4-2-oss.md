
[OSS 3.0](https://boss.cengfengnetwork.com/clientmanager/client_View?path=clientmanager%2Fclient_View%3Fid%3D26684&m=ossOld_clientmanager%2Fclient_View%3Fid%3D26684&l=cn&t=%E6%9D%8E%E5%B0%94%EF%BC%88%E4%B8%AD%E5%9B%BD%EF%BC%89%E6%8A%95%E8%B5%84%E6%9C%89%E9%99%90%E5%85%AC%E5%8F%B8)

# PO, WO

在 Zenlayer 的 OSS 系统及运维/交付业务（包括当前您正在编辑的《**AI OSS Circuit Go 自动化查询**》流程）中，**PW 单号** 与 **WO 单号** 的定义、作用及关联关系如下：

### 一、定义与常见格式

| 单号类型      | 全称与业务含义                                  | 常见格式示例                                           | 记录的核心信息                                                                      | OSS 系统主要入口                             |
| --------- | ---------------------------------------- | ------------------------------------------------ | ---------------------------------------------------------------------------- | -------------------------------------- |
| **PW 单号** | **Purchase Work**  <br>（采购交付工单 / 资源交付实例） | `PW0031081`  <br>`PW0020916`  <br>（以 `PW` 开头+数字） | 供应商名称（Vendor）、供应商资源ID（Vendor Resource ID / ISP CID）、跳线/端口/机柜交付信息、关联的 PO/PR 等 | **OSS 交付服务** → 所有工单 (3.0) / 采购交付       |
| **WO 单号** | **Work Order**  <br>（客户业务工单 / 交付运维工单）    | `W52232`  <br>`W42819`  <br>（通常以 `W` 开头+数字）      | 客户名称、客户业务标识、客户线路编号（如 `TLL-xxxx`）、Service ID、资源分配（Resource Allocation）等       | **OSS 工单管理** → All WOs / All WOs (3.0) |

### 二、在 Circuit Go 自动化流程中的关联与定位逻辑

在日常告警和维护查询中，对于**转售（Resell）类线路**，供应商邮件中通常只包含其自身的 Circuit ID，需要通过 PW 与 WO 的逐级跳转才能确定最终影响的客户：

```
供应商维护邮件 / 告警
       │
       ▼ (提取 Vendor Circuit ID)
Circuit Go / OSS 线路资源
       │
       ▼ (匹配底层采购交付资源)
    PW 单号 (Purchase Work)
       │
       ▼ (在 PW 详情的 Related WOs 关联查找)
    WO 单号 (Work Order)
       │
       ▼ (获取客户侧业务标识)
影响客户业务的线路编号 (如 TLL-xxxx) / 客户名称 / 业务状态
       │
       ▼
自动回写 Salesforce 并发送维护通知
```

1. **Vendor CID $\rightarrow$ PW 单号**：通过供应商提供的资源标识，在 OSS 中定位是哪个采购交付单（PW）交付的该段资源；
2. **PW 单号 $\rightarrow$ WO 单号**：进入该 PW 详情，查看关联的客户业务工单（Related WOs），确认该资源分配给了哪位客户的哪笔业务；
3. **WO 单号 $\rightarrow$ 最终客户业务**：从 WO 中提取最终受影响的客户线路编号及业务详情，输出至 Salesforce。

### 三、OSS 手工查询路径参考

- **通过 PW 单号查信息**：
    
    - 路径：`OSS` $\rightarrow$ `交付服务` $\rightarrow$ `所有工单 (3.0)` $\rightarrow$ 输入 PW 单号。
    - 用途：查看 Vendor、Vendor Resource ID，并在 “Related WOs” 中找到关联的客户工单。
- **通过客户线路查 PW / WO**：
    
    - 路径：`OSS` $\rightarrow$ `线路资源` $\rightarrow$ `客户线路` $\rightarrow$ 搜索客户 CID（如 `TLL-xxxx`） $\rightarrow$ 点击线路详情即可看到对应的 PW 单号与供应商信息。
- **通过 WO 单号查资源**：
    
    - 路径：`OSS` $\rightarrow$ `All WOs (3.0)` $\rightarrow$ 搜索 WO 单号 $\rightarrow$ 在 “Resource Allocation” 中查看绑定的具体线路与设备端口。
# 带宽组流量图


﻿**客户更新问题**：我们有办法测试吗？ 把我们那个<font color="#ff0000">blended里的CM temporary disable...</font>就只让我们用CT, CU...然后看下效果。。。。这个只是问题，不是让你们马上修改，不要乱动。 
﻿
Hi， 我需要circuit utilization graph，今天的从早上8点到傍晚6点， sha475499 cn2, sha467226 blended

- `475499`：带宽组名称为 `李尔_CN_SHA5`
- `467226`：带宽组名称为 `李尔_CN_SHA5`
## CN2

### CN2电信

https://zenlayer.atlassian.net/wiki/spaces/GSC/pages/11841667709?atlOrigin=eyJpIjoiYTk0YTJiNGFmMjM3NGQ4MWJiYjkzNjRjZTUxODI1MTAiLCJwIjoiYyJ9


### 老版

![[IMG-20261218112215482.png]]

### 新版

1. 第二列勾选
2. 选定时间

![[IMG-20261218113839804.png]]

![[IMG-20261218113943434.png]]


![[IMG-20261218114130723.png]]

## blended

![[IMG-20261218112301824.png]]


CN BGP IP transit
CN Single CT IP transit
CN CN2 IP transit


国内有单电信/单联通/单移动/BGP混合线路

https://zenlayer.atlassian.net/wiki/x/M4LWwQI



<3.cs.idc.sha5>dis cu int 10g1/0/18

interface 10GE1/0/18
 undo portswitch
 description CUS:cid(26684):w(80751):st(SHA467226):d(805-u36):p(T0/1/0):bw(10G):cm(WAN-1):xcid(22400881):xc(0213:1225461port19,-)
 ip binding vpn-instance IPT-BGP-UCLOUD-SHANGHAI
 ip address 10.90.241.249 255.255.255.252
 device transceiver 10GBASE-FIBER

return
<3.cs.idc.sha5>dis cu int 10g1/0/12

interface 10GE1/0/12
 undo portswitch
 description CUS:cid(26684):w(86628):st(SHA458286):bw(1G):xcid(22394498):p(1,-)
 ip binding vpn-instance IPT-BGP-UCLOUD-SHANGHAI
 device transceiver 1000BASE-T
 negotiation disable
 speed 1000

return
<3.cs.idc.sha5>dis cu int 10g1/0/17

interface 10GE1/0/17
 undo portswitch
 description CUS:cid(26684):w(86628):st(SHA475499):d(805-u36):p(G0/0/0):bw(10G):cm(CN2-1):xcid(22399504):xc(0213:1303292:PORT 3,-)
 ip binding vpn-instance IPT-CN2-YLF-2
 ip address 10.90.240.249 255.255.255.252
 device transceiver 10GBASE-FIBER

return
<3.cs.idc.sha5>dis cu int 10g2/0/17

interface 10GE2/0/17
 undo portswitch
 description CUS:cid(26684):w(86628):st(SHA475499):d(807-u36):p(G0/0/0):bw(10G):cm(CN2-2):xcid(22399503):xc(0213:1303292: PORT 4,-)
 ip binding vpn-instance IPT-CN2-YLF-2
 ip address 10.90.240.253 255.255.255.252
 device transceiver 10GBASE-FIBER

return
<3.cs.idc.sha5>dis cu int 10g2/0/18

interface 10GE2/0/18
 undo portswitch
 description CUS:cid(26684):w(80751):st(SHA467226):d(807-u36):p(T0/1/0):bw(10G):cm(WAN-2):xc(22399502):xcid(0401:1294432:PORT22,-)
 ip binding vpn-instance IPT-BGP-UCLOUD-SHANGHAI
 ip address 10.90.241.253 255.255.255.252
 device transceiver 10GBASE-FIBER

return
<3.cs.idc.sha5>


#  机器是否开通过&状态

群名：Zenlayer-CID133088-YUNSU NETWORK售后群  
原话：CID133088 98.96.240.244  
这台机器，我们曾经开过吗？当前这个机器，是什么状态？

![[IMG-20261217164151714.png]]



![[IMG-20261217163609432.png]]

注意ip allocation的cid是所属产品线的cid

![[IMG-20261217163924474.png]]

sf确认客户是否有多个cid

# 层峰oss

## cid

群名：Zenlayer-NM2503&135847-迅游 售后支持群  
原话：CID2503 麻烦给下广州电信联通统计流量的vlan号

nm: network management
135847：可以查到
2503：空
麻烦给下广州 电信 联通 统计流量的vlan号

![[IMG-20261217123131237.png]]

## 首页带宽组输入CAN

广州：CAN（Canton）
![[IMG-20261217123350653.png]]

## vlan 端口号
CU 65
CT 64
CM 66

![[IMG-20261217112505293.png]]



![[IMG-20261217123149630.png]]


![[IMG-20261217123159552.png]]

![[IMG-20261217123208001.png]]

# 查流量图
## 总结


- 参考文档, https://zenlayer.atlassian.net/wiki/spaces/GSC/pages/12211814494/-IPT?atlOrigin=eyJpIjoiNTkwMzczZTZmNDMwNGRiNWE2ZjBjMjkxMGNjZmM1ZDQiLCJwIjoiYyJ9
- 回顾反思
	- oss查专线
	- bmc 查设备ip
	- ipgo先定位
## ipt 

请帮忙查询162.128.175.0/28 11月份的流量图 

### 确定产品线

1. ipgo，确定cid44467，hkg，site id 2002
![[IMG-20261207171137270.png]]


### 带宽组
还得是切版本，点带宽组名称大法
或者直接点击带宽组列，选11月，下发就会出现流量图（有延迟，有时候空白）
![[IMG-20261207171649449.png]]

### kentik

- site 2002
- src ip equal 162.128.175.0/28 
- 可能因为采集入向流量+递归推算，流量图不完全一致

![[IMG-20261207172433842.png]]

### grafana(zabbix)

基本废弃

g2 grafana, dashboard, idc device traffic，基本上采集很少，废弃

# pni收费查询


•CUS – 我们是 provider

•PNI – Peering (paid or unpaid)

•IXP – Peering (typically pays for L2 switching but BGP peering)

  - Peering with route server

  - Bilateral peering

•IPT – 我们是 customer


## 案例
![[IMG-20261202145611311.png|407]]

## 如何查看带宽组收费情况

dcim->ipt->ipt port->bandwidth name

![[IMG-20261202145239010.png]]
## 查询收费/免费的目的：负责人

免费和付费的升级负责人不通，付费找采购，免费找Mark Chen

## 如何找采购

https://zenlayer.atlassian.net/wiki/spaces/CPA/pages/11497147349/VENDOR+MANAGEMENT+TEAM+WORK+SCOPE

### 注意搜具体国家

- 中南半岛从东南亚单独拿出来了

![[IMG-20261202145325884.png]]

在 **Indo-China** 里，**Indo-** 是个前缀，意思是 **Indian / relating to India（印度的、与印度有关的）**。

|英文|含义|
|---|---|
|**Indo-China**|`Indo-`（印度）＋ `China`（中国），指印度与中国之间的中南半岛一带。|
|**Indo-Pacific**|`Indo-` 在这里指 **Indian Ocean（印度洋）**，整个词是「印度洋—太平洋」，简称「印太」。|
|**Indo-European**|`Indo-`（印度）＋ `European`（欧洲的），如 **Indo-European languages**（印欧语系）。|

所以你那张采购表里的 **Indo-China**，可以直接记成 **中南半岛采购区**。印尼（**Indonesia**）在同一张表里归 **South East Asia** 那一行。



# 开层峰oss

## 负责人

**update:** 
直接选oss，写明zl邮箱访问层峰oss，给自己的邮箱，正常审批流程riki->Jolen->Torry
不用经过IT的Rory和WIlliam。

----


|     | 最终负责人                                            | 职责                               | 工单  | 工单分类        |
| --- | ------------------------------------------------ | -------------------------------- | --- | ----------- |
| 1   | Lu Zhang                                         | 内部系统**账号**授权申请                   | 工单1 | 内部系统账号授权申请  |
|     | rory                                             | it。开通层峰邮箱，@cengfengnet.cn        |     |             |
| 2   | 最终通过人等待系统显示。一般是你的领导 -> Jolen Zhang -> Torry Wang | 有了邮箱之后，可以登入，但是没有数据库**权限**。需要额外申请 | 工单2 | oss权限，标明是层峰 |
两点：IT办公相关如公司的邮箱账号、域账号等等的是统一由IT那边在负责，各个业务系统的权限需要申请对应业务的系统权限

内部系统账号授权申请，oss，标明是层峰
两个工单负责的内容不一样，第一个工单是必须的，it给账号需要第一个工单，才能走流程

因为oss涉及oss那边负责的人，和单纯it负责的人不一样。所以得走一个oss内部的流程，Jolen，Torry/Lu Zhang都是oss的。至于具体是Torry还是zhang，取决于工单具体内容，估计要账号是Lu Zhang，要权限是Torry。

如果是临时admin账号，是it负责的，审批流程会很短，甚至自动审批。




![[IMG-20261216164712904.png]]





# 专线带宽

### oss: ip->WO->vll
![[IMG-20261215143012406.png]]


### 智能查询 
![[IMG-20261215143248825.png]]



###  vll 查限速
![[IMG-20261215145925299.png]]


###  fab & vll  & R-IPT

![[IMG-20261215153637523.png]]



这种就是 remote IPT, 专线一头接客户，另一头接我们自己的 IPT, 从而实现在专线的 A 端使用 Z 端的 IPT 接入公网
对的，是这么个概念，细节架构有好多种实现
比如专线可以是二层也可以是三层
IPT 侧可以是 IPT 设备也可以是 RIPT-BR，客户侧可以是 CUS 也可以是 NNI，然后反正可以各种混合/组合，和公司现有的/未来的其它产品


首先你知道我们的 SDN 2.0 (ZRT) 是基于 SR-MPLS 的
然后基于 SR-MPLS 的 VPWS 在处理城域网的时候有 overhead 开销大的问题，所以引入了基于 VXLAN EVPN 的 fabric, 用来解决长途 VPWS 的最后十公里问题
也就是 VLL 的两侧如果其中一端接到一个站点较多的城市的非 P 设备所在机房，为了减少城域网内的 P-PE 的 SR 开销，就用 fabric 吧用户所在机房和这个城市的 P 设备所在机房连起来
也就是说跨国段反而还是走 VLL 的，不走 fabric

https://zenlayer.atlassian.net/wiki/spaces/~63bd11e204b5f5c7b5ed0a0a/pages/11744116922/SDN+SR-MPLS?atlOrigin=eyJpIjoiZTE1NWZhNzM0ZTVjNGY1ZTk4ODY2NzI4MjI5MmE2YjIiLCJwIjoiYyJ9


### 专线提速找销售



![[IMG-20261215132618418.png]]


### 临时提速编辑

- 永久提速//临时提速
- @销售+私信提醒


![[IMG-20261215134857097.png]]



### 部署结束确认


![[IMG-20261215150710103.png]]


# sdwan 

## 功能，架构

![[IMG-20261215161100657.png]]
![[IMG-20261215161130329.png]]
## MCE

Virtual Edge -  MCE POP点在平台侧对于公网连接服务进行流量、隧道状态、时延丢包数据进行持续性监控，并可以自定义阈值来及时推送告警

![[IMG-20261215162353990.png]]

MCE为公司自研的多业务接入设备，可以通过MCE的公网和客户的公网对接IPsec或GRE隧道接入MCE。隧道上通过静态路由或EBGP将客户的本地路由发送到MCE，通过namespace（ns），类似vrf进行业务路由区分。MCE和sdn的PE之间起GRE，GRE上再起IBGP，通过BGP将客户本地路由引入到PE中，从而进入SDN骨干网。骨干网的对端连接的模式几乎涵盖公司所有产品，可能也是MCE再到客户的另一端公网，或者是SDN专线的IX端口互联，也可能是VM，BMC等等。

##  客户搜索

如客户提供dcc，vpn编号，直接查找业务即可

如只知道客户名称，通过模糊搜索客户名称，大部分业务可以找到。


##  流量

### MCE模糊搜索京东

https://router.zenlink.net/networks/0d7a23bd-caec-4060-8900-c46c353295ed


- 一定要选模糊
- vpn 08023

![[IMG-20261215160736044.png]]

### 首页vpf列表

![[IMG-20261215160719912.png]]


![[IMG-20261215160622688.png]]

![[IMG-20261215163319771.png]]

sin01
## 隧道

### 接入方式

![[IMG-20261215161031998.png]]
## hkg2  盈立

### 案例
![[IMG-20261215163441063.png]]

### 搜索，定位

https://router.zenlink.net/mceBusiness/6ee767c9-fec8-42d5-b436-2391564c56b3?pageNum=1&pageSize=300

![[IMG-20261215163430893.png]]


![[IMG-20261215163615446.png]]

### To-PE

![[IMG-20261215163645918.png]]

### ipsec
![[IMG-20261215164013666.png]]

### GRE

![[IMG-20261215164315750.png]]


## 多cid



| Account Name                                                                                                                           | Owner Full Name | ZL CID | Business Status | Website                                       | Industry           | Industry segmentation | Key Account Label |
| -------------------------------------------------------------------------------------------------------------------------------------- | --------------- | ------ | --------------- | --------------------------------------------- | ------------------ | --------------------- | ----------------- |
| [JD New Orbit Technology (Hong Kong) Limited](https://zenlayer.lightning.force.com/lightning/r/0016S000033oSpLQAU/view)<br><br>current | Ma Cooper       | 24640  | In Cooperation  | [www.jdcloud.com](https://www.jdcloud.com/)   | Cloud Platform/CDN |                       | Top Key Accounts  |
| [jd](https://zenlayer.lightning.force.com/lightning/r/001UL00000fMLXdYAO/view)                                                         | Ma Cooper       | 128220 | In Cooperation  |                                               | IT Services        |                       | Top Key Accounts  |
| [JD Cloud Technology Corporation Limited](https://zenlayer.lightning.force.com/lightning/r/001UL00000NTLQwYAP/view)                    | Ma Cooper       | 119872 | In Cooperation  | [www.jd.com](https://www.jd.com/)             | IT Services        |                       | Top Key Accounts  |
| [JINGDONG CLOUD AIOT](https://zenlayer.lightning.force.com/lightning/r/0013h000010rx7yAAA/view)                                        | Ma Cooper       | 9755   | Terminated      | [jd.com](https://jd.com/)                     | Cloud Platform/CDN | CDN                   | Top Key Accounts  |
| [JINGDONG Cloud Europe B.V.](https://zenlayer.lightning.force.com/lightning/r/001UL00000frfLeYAI/view)                                 | Ma Cooper       | 128195 | In Cooperation  | [www.jingdong.com](https://www.jingdong.com/) | E-Commerce         |                       | Top Key Accounts  |
| [JINGDONG Cloud Netherlands B.V.](https://zenlayer.lightning.force.com/lightning/r/001UL00000zACxgYAG/view)                            | Ma Cooper       | 134968 |                 | [www.jingdong.com](https://www.jingdong.com/) | E-Commerce         |                       | Top Key Accounts  |







# 专线流量打码

## dcc打码  CU



![[IMG-20261218101846963.png]]



# 主备线路延迟，抖动


## 场景

02157858
### BG000030233


群名：Zenlayer-N3309&122546-网宿 售后支持群  
原话：CID3309 [已计划]##BG000030233##Zenlayer 法兰克福-圣保罗 专线变更 维护通知  
这个时延变化多大及抖动情况是什么样的？帮忙确认一下 @Zenlayer-值班工程师

###  BG000030069

[已计划]##BG000030069##Zenlayer 区域-法兰克福 专线变更 维护通知 这个时延变化多大及抖动情况是什么样的？帮忙确认一下 @Zenlayer-值班工程师 @吴智强 您好 延迟预计上升6ms左右 预计维护开始和维护结束时会抖动下


## zds：受影响资源

![[IMG-20261217125731428.png]]


![[IMG-20261217125717178.png]]

Vll] fab(API):vll(P100565):cid(CID122546) 【路径保护:是】【路径角色:PRIMARY】【路径策略:SINGLE】【非中断维护通知: 是】【是否过路: 是】

## zen router 查询时延

- path
- 最前面展开详情

![[IMG-20261217133342746.png]]
Kevin查的那个，主备时延迟一样

![[IMG-20261217133334158.png]]

备用比主线多6

##  看底层


![[IMG-20261217132923652.png]]




##  原理

Felicity Qiu - 邱苓珂 12/17 13:09:54  
比如主线维护，维护期间流量切到备线，线路延迟就是备线的延迟  
  
Felicity Qiu - 邱苓珂 12/17 13:11:15  
如果主备两条都维护，且客户线路带保护，维护前我们会切到其他底层运行，一般是切到最优路径，具体维护期间走的哪条线路不能保证


客户问时延+抖动，实际上抖动是通过时延算的。单一线路算的时候，max-min，得到jitter。2条线路切换前后，直接减一下
抖动有俩意思，比如延迟对比前一次数据采集变化了多少，还有另一个概念就是闪断，线路在维护前做切换的时候会有一次闪断，维护完切回来也有一次闪断






# 保底带宽，突发带宽

![[IMG-20261202173223957.png]]



## zentour 

### 场景

- 资源连不上
- 专线流量
###  二层专线

- fabric vll
- cid

VLL = Virtual Leased Line（虚拟专线）

为什么需要专线？
客户可能在多个国家部署办公网、服务器或云业务。
通过公网互联虽然可以实现访问，但路由路径受运营商网络影响，质量可能不稳定。

要求比较高，提供：
SND：二层，**SND（SDN，Software Defined Network - 软件定义网络）**
OTN：一层，**OTN（Optical Transport Network - 光传送网）**


### 三层

- vpn
- vrf
在 Zenlayer SDN 里通常称为**虚拟路由转发实例**——是 VPN / Cloud Router 下承载三层转发的一块独立路由表。

|维度|Zenlayer 场景的 "VPN"（Cloud Router / 三层专网）|日常"伪装 IP 换国家"的 VPN|
|---|---|---|
|**本质**|企业**多站点私有组网**（MPLS L3VPN 那一类）|个人设备到国外服务器的**加密隧道**|
|**承载网络**|走 Zenlayer 自己的 SR **私有骨干**，不经公网|走**公网互联网**，流量引到国外出口|
|**隔离/保密手段**|每客户一份独立 **VRF 路由表**做逻辑隔离，**不靠加密**|**加密**（IPsec/WireGuard/OpenVPN）保机密 + 换出口 IP|
|**目的**|多分支 / 多云互联，低时延、高可靠、私有|匿名、隐私、改出口 IP、绕地理限制|
|**用户**|企业客户（按 CID），一串 N 编号、多 PE 网点|个人，一台设备装个客户端|
|**组成**|每台接入 PE 上一个 VRF + VRF 下接入子接口 + VRF 之间的 SR 隧道|单条客户端↔服务器隧道|


#  产品线
## 二三层

![[IMG-20261123112301248.png]]


![[IMG-20261123112250887.png]]


## Cloud Router / Private Connect 产品与业务缩写

| 缩写   | 英文全称                                                     | 中文名称 / 业务含义             | 涉及模块            |
| ---- | -------------------------------------------------------- | ----------------------- | --------------- |
| API  | Application Programming Interface                        | 应用程序编程接口 / API 自动化管控    | 两者              |
| BMC  | Bare Metal Cloud                                         | 裸金属云服务器                 | 两者              |
| CDI  | Custom Distributed Inference                             | 定制分布式推理                 | Private Connect |
| CDN  | Content Delivery Network                                 | 内容分发网络                  | Private Connect |
| CRB  | Cloud Router Backbone / Cross-Region Bandwidth           | 云路由器骨干网 / 跨区域带宽         | Private Connect |
| CUS  | Customer                                                 | 客户业务线路                  | 两者              |
| IDC  | Internet Data Center                                     | 互联网数据中心 / 机房托管          | Private Connect |
| IPB  | IP Backbone                                              | IP 骨干网                  | Private Connect |
| IPT  | IP Transit                                               | IP 转接 / 公网出口带宽          | Private Connect |
| MCE  | Multi-Cloud Edge                                         | 多云边缘接入 / 虚拟边缘           | Cloud Router    |
| MGT  | Management                                               | 管理网络 / 带外管理线路           | Private Connect |
| STT  | Short Term Test                                          | 短期测试线路                  | 两者              |
| TLN  | Transport Line Network / Telecom Leased Network          | 传输线路网络 / 运营商租用专线网络      | Private Connect |
| ZCR  | Zenlayer Cloud Router                                    | Zenlayer 云路由器           | Private Connect |
| ZDP  | Zenlayer DDoS Protection                                 | Zenlayer DDoS 防护        | Private Connect |
| ZEC  | Zenlayer Elastic Compute                                 | Zenlayer 弹性计算 / 云主机     | 两者              |
| ZGA  | Zenlayer Global Accelerator                              | Zenlayer 全球智能加速         | 两者              |
| ZRTM | ZenRouter Mesh / Zenlayer Routing Tool Mesh 或 Management | ZenRouter 网状互联 / 路由系统管理 | 两者              |

|模块|组网类型|截图中的业务标签|
|---|---|---|
|Cloud Router|三层多点组网|ZRTM、ZGA、CUS、API、STT、ZEC、BMC、MCE|
|Private Connect|二层点对点专线|ZRTM、ZGA、CUS、API、MGT、IPT、STT、IPB、CRB、IDC、ZEC、ZDP、CDN、BMC、ZCR、CDI、TLN|


## 2 sdn

### 2.1 图

- private connect-cid查询，ctrl f过滤ali信息-选4h-看图
- 最右侧操作下方故障检测

![[IMG-20261112173850190.png]]

![[IMG-20261112174023343.png]]

### 2.2 表

![[IMG-20261112174129666.png]]


##   切线日志

- zenrouter->activity log

##  多条专线缩小范围

1. cid/vll
2. 用a/z确定



# zcs

客户报障线路 dll-5765ddi1 在2026-12–02 13:00 出现中断，并且已经持续3小时了，需要马上修复

## circuit id 查询路径汇总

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


##  dll

## oss线路资源->客户线路

![[IMG-20261207175234660.png]]


DIYIXIAN.COM LIMITED,   
25125
LAX

## service id

搜dll后面的id->点击circuit id->service id->下方第二个resource list，sdn

![[IMG-20261207175330536.png]]



![[IMG-20261207175454475.png]]

## zenrouter

业务管理->cloud router输入cid，管理类型是router。点进去分别check 12月2中断情况，不匹配
zcr实例仅有一个，不匹配


其实转售的排查关键点并不是在于技术分析，而是通过工单动定位到整条线路完整拓扑。  
这里再给你补充下，转售和最后一公里线路有点区别。  
  
相同点是，都是从供应商直接采购的海缆、本地线、Darkfiber等等。  
  
但是我们说的转售线路一般指纯转售，内部产品线叫ZCS，就是客户线路完全是找供应商采购，不经过我们设备。这时候你也没有监控图或者日志能看到线路具体出现了啥问题，依赖于我们和客户沟通尽可能的收集信息并同步给供应商。  
有些转售线路是拼接的，就是不同段落可能由不同供应商负责，所以关键点就在于如何能尽快梳理出线路全貌。通过客户给的信息更快确认问题在哪一段。  
  
最后一公里线路一般指客户机房和我们机房不在一起，所以会采购一些本地线将客户设备和我们设备连起来，这段接客户到我们设备之间的线路也是第三方供应商负责，排查方式和转售类似。只是有一端接在我们本地侧，所以我们能看到接入端口状态等

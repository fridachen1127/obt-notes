
# 进度

- bgp作业：回去看了些bgp，prefix在整个过程中的作用，然后结合Jonas的作业，重新整理学习了一遍
- kentik抓高：理解了idc的采集原理之后，抓了一个简单的。另一个复杂的ipb的，视频里没涉及，还不太会，在问
- 工单变更定位：zds之外，还去grafana定位了下资源，但是好像没有太多意义；zentour也可以
- 新视频看了下相对简单，下周再学
# 工单变更定位资源update

- 直接输入日期，format：2026-05-14 21:00
- 日期：utc+8
- 时间维度：变更
## zds

![[IMG-20261120144942650.png]]



![[IMG-20261120145454202.png]]


![[IMG-20261120145433214.png]]



# kentik 抓高

## ams  idc 入向流量高
![[IMG-20261120151343800.png]]

![[IMG-20261120141144182.png]]

操作：
- 搜ams，选择idc asn21859
- 去掉total，historical，看具体贡献
- dimension改24，48
- 时间选定保障时间的，选local而非utc
![[IMG-20261120141130588.png]]


![[IMG-20261120142230930.png]]

![[IMG-20261120142339839.png]]


## 疑问

### v4, v6的CIDR所有的情况都要改24, 48吗？

### sin-bkk ipb 出向 怎么查

一个额外的case，视频没涉及
![[IMG-20261120151409466.png]]

抓取的cr->ar应该对应的是拓扑图里标红的那一段？
涉及2个site，sin和bkk，怎么在kentik同时选中？或者加next hop

![[Pasted image 20261120174718.png]]



![[IMG-20261120142353056.png]]

ipb怎么采集可能也需要确认下。我的理解是site的流量，要到区域中心。然后我画出来的箭头就和grafana里面的箭头不太一样。绿色的，要不要也集中到ER，我不清楚。我在grafana上面看到都有采集，然后点进去某个具体的，比如cr-ar，是保障的截图。那保障之后我们，要多看看其他采集的吗，比如cr-cr，er-cr的。

![[WXWorkCapture_17951681845779 1.png]]



# 学习内容

## kentik采集原理

- 采集入向

|              | 出向跑高，根据入向推断              | 入向跑高，直接采集ER | topo                                                                                                                                                        |
| ------------ | ------------------------ | ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ixp/pni/ipt  | AR-CR                    | ER          | https://zenlayer.atlassian.net/wiki/spaces/NGRSCS/pages/12215321004/IDC+Topology?atlOrigin=eyJpIjoiNTFlZGJhY2MyMTNjNDIyNzhiNjdmOTMwMjE3YTNlNjYiLCJwIjoiYyJ9 |
| bb: rbb, ibb | 疑似AR-CR, CR-CR, CR-ER都采集 |             | https://zenlayer.atlassian.net/wiki/spaces/NGRSCS/pages/8863126448/IPB+Topology?atlOrigin=eyJpIjoiMGRiYTE1MjIzM2UzNGI5M2I2Nzk3MGM1NWUzY2JjOWIiLCJwIjoiYyJ9  |

![[IMG-20261120151921878.png]]

## ASN site

<mark style="background:#fff88f">- AS4229 Zenlayer Inc – IPB (部分 IDC 站点的 transit)</mark>
<mark style="background:#fff88f">- AS21859 Zenlayer Inc – IDC (ZEC 的 Premium BGP 的 transit)</mark>
- AS29752 Zenlayer Inc – ZEC 的 Standard BGP 的 transit
- AS62610 Zenlayer Inc – 通常情况下 ZEC 的 BGP 类型 EIP 的 origin AS / DPS (ZDP)
- AS153259 Edgerede Private Limited – Partner in India, not a Zenlayer Company (通常情况下 ZEC 在印度的 BGP 类型 EIP 的 origin AS)

## time zone

**UTC（Coordinated Universal Time）= 协调世界时**，是全球统一的时间基准，时区偏移为 **UTC+0**。
UTC 与英国冬令时 GMT 的时间相同，但 UTC 是时间标准，GMT 是时区名称。

|缩写|英文全称|中文名称|UTC 偏移|
|---|---|---|---|
|**UTC**|Coordinated Universal Time|协调世界时|+0|
|**GMT**|Greenwich Mean Time|格林尼治标准时间|+0|
|**BST**|British Summer Time|英国夏令时|+1|
|**CET**|Central European Time|欧洲中部时间|+1|
|**CEST**|Central European Summer Time|欧洲中部夏令时|+2|
|**CST**|China Standard Time|中国标准时间|+8|
|**SGT**|Singapore Time|新加坡时间|+8|
|**JST**|Japan Standard Time|日本标准时间|+9|
|**KST**|Korea Standard Time|韩国标准时间|+9|
|**EST**|Eastern Standard Time|美国东部标准时间|−5|
|**EDT**|Eastern Daylight Time|美国东部夏令时|−4|
|**PST**|Pacific Standard Time|美国太平洋标准时间|−8|
|**PDT**|Pacific Daylight Time|美国太平洋夏令时|−7|

 **缩写命名规律**

|字母|英文|含义|
|---|---|---|
|S|Standard|标准时间，通常指冬令时|
|D|Daylight|夏令时|
|T|Time|时间|
|E|Eastern|东部|
|P|Pacific|太平洋|
|C|Central|中部|
|W|Western|西部|

**注意：CST 存在歧义。**

- China Standard Time：UTC+8
- Central Standard Time（美国中部）：UTC−6
- Cuba Standard Time：UTC−5

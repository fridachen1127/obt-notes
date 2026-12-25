


今天和明天先整理了解下：  
1、当T1给我们升级了Case，就是GCSC T1 - Network Support升级群，我们的人接单后会如何处理？  
2、T1给我们升级后的Case我们有几种处理方式？  
3、FE基本流程是什么，每一步是做什么的？  
4、FE如何更新或者交接？  
5、如何去开现场操作单或者报障单？  
  
你可以实际去开测试的FE看看，但是记得标题里面写好是测试的。

主要要点：  
1、FE上如何报障供应商，如何操作  
2、熟悉下报障单在SF是什么样的  
3、如何Merge工单  
4、供应商给出进展后，如何给客户进行更新


# 要点
## 接到升级单如何处理


## FE 流程


### RCA/RFO

Fault Event 2.0
[2934]迪拜dxb至法兰克福fra方向多条线路丢包严重 两端网段为128.14.7.96/27和23.90.147.32/27


客户从FRA访问DXB，是FRA BMC-VPC-CS-专线-DXB cs - BMC，专线接在5.cs.idc.fra5
VPC这边出向是负载到了6.cs.idc.fra5和5.cs.idc.fra5，直接走cs5是正常的，但是走cs6 - cr - cs5 - SDN就会丢包

先写了个静态将静态固定到了cs5上，具体原因已升级T3查看
FRA5B-0114-44U-CE6851-VPC

ip route-static 128.14.7.96 255.255.255.224 Eth-Trunk51 104.254.118.196 description cid2934-test


02151223    FE2-0005328 这个我来写吧 jacky chen
We experienced an outage on our backbone network between New York and London. Following an investigation, it was determined that the service interruption was caused by a fiber cut within our partner’s network along Lincoln Avenue in Saugus, Massachusetts, resulting from accidental damage to a production fiber cable. Our partner has confirmed that service has been fully restored following the replacement of the damaged fiber and completion of


FE2-0005641 cola
Lumen field technicians have successfully located the damaged fiber cable at a nearby construction site. Preliminary findings suggest that the cable may have been exposed during previous excavation or utility locating activities and subsequently sustained damage from equipment or vehicle traffic operating in the area. The circumstances surrounding the damage are still being evaluated to confirm the exact cause. With the damage location now identified, repair personnel can assess the extent of the damage and determine the necessary corrective actions to restore affected services.
## 更新 & 交接

### 勾选

- long-term follow-up
- change owner

![[IMG-20261221164906830.png]]
### chatter信息填写

> 基本格式：
> @xxx，该FE 2.0 已交接给你，请你继续跟进！
> 更新信息写有用的要点。

[@Fang GuoHua](https://zenlayer.lightning.force.com/lightning/r/0056S00000E4zR9QAJ/view) 该 Fault Event 2.0 - [55679] - TCP连接超时 已交接给你，请你继续跟进！  
  
更新信息：  
等mercy那边改好定位消息


[@Liu Heng](https://zenlayer.lightning.force.com/lightning/r/0053h000006RnWjAAK/view) 该 Fault Event 2.0 - Petaling Jaya 2.0 - Experiencing High Latency Going To AWS 已交接给你，请你继续跟进！  
  
更新信息：  
目前测试没有问题，客户反馈等他们反馈在异常时间点测试，有问题的时候他们回邮件反馈联系我们测试  
  
18.178.102.247 and 54.64.174.128) kul测试到这两IPmtr port 4195 443 端口


[@Zou Yan](https://zenlayer.lightning.force.com/lightning/r/0056S00000IJQBpQAP/view) 该 Fault Event 2.0 - [SGN]-[W412499 ]-询问是否完成接收 已交接给你，请你继续跟进！  
  
更新信息：  
We have added static routes for the IP ranges you requested. Please advertise them to Viettel IDC and verify.  
  
发给tianao了，明天看

[@Wang Limo](https://zenlayer.lightning.force.com/lightning/r/0053h000005u2k9AAA/view "@Wang Limo") 该 Fault Event 2.0 - [SGN]-[W412499 ]-询问是否完成接收 已交接给你，请你继续跟进！  
  
更新信息：  
单子被viettelidc内部转到[Ticket ID: 10259055] [SGN]-[Viettelidc]-[W400630]-IP Announcement -12/1/26这个里面了，所以我们都收不到回复，在Zenlayer and ViettelIDC_HCM这个WhatsApp群里直接问了，邮件也问了，没恢复就搜10259055

继续跟进，让他们发送前面备注4个段的路由过来
## 现场操作单，报障单
![[IMG-20261221164741394.png]]

-  onsite op：机房代码
- report to vendor：vendor cid查询方式

| 路径                                  |                 |
| ----------------------------------- | --------------- |
| oss->dcim->circuit go               | 跳线，互联，cr，cs设备名称 |
| zen router->resources->link->detail | 专线              |
| oss->线路资源                           | 转售，pw           |

#  总结

### 1、当 T1 升级 Case（GCSC T1 - Network Support 升级群）后，接单后如何处理？

接单人员（NOC / MO 工程师）在群内或系统中响应并承接后，主要按以下流程处理：

1. **工单评估与系统提醒流转分类**：
    
    - **关联已有 FE（Link a FE）**：核对当前故障是否已有告警或其他客户报障产生的 FE 正在跟进。如有，直接将 T1 升级的单子挂接/关联至已有 FE，合并推进。
    - **新建 FE（Create a FE）**：若内部当前无在跟进中的 FE，且需技术介入排查、处理、优化或报障供应商，则开立新的 FE2.0。
    - **无需跟进（No Need to do anything）**：若确认为瞬断已恢复（通知客户观察即可）、对端公网丢包、客户自身原因或 T1 误升级等，选择无需处理并手动填写说明（Note）。
2. **详细信息核对与录入**：
    
    - 检查 T1 提交的故障细节（线路 CID、故障现象、发生时间、排查测试结果等）；
    - 在 FE2.0 的 `Fault Detail` 中记录详情（如关联 SDN Link、涉及的 IPT 设备与端口、已执行的操作等）。
3. **技术排查与推进解决**：
    
    - 展开技术排障，根据定位结论决定是否需要调整内部配置、报障供应商、派发现场单，或在 30 分钟内无法定位时及时升级 T2/T3。
4. **客户沟通主导权**：
    
    - 工单升级到 NOC 后，**由 NOC 主导后续跟进与客户答复**。当供应商或内部排查有进展时，直接在工单向客户更新，无需让 T1 传话；若 T1 询问进度，同样由 NOC 处理人主动更新给客户并在 FE 中记录。

### 2、T1 升级后的 Case 有几种处理方式？

在业务与系统操作层面，主要涵盖 **工单决策分类** 与 **技术处理动作** 两个维度：

#### 维度一：系统流转/归类（三种方式）

- **Create a FE（新建 FE）**：内部无跟进中的 FE，需要我们深度排查、调整、跟进处理或报障。
- **Link a FE（关联已有 FE）**：该事件已由告警产生 FE，直接将 T1 升级工单挂到已有 FE 上统一闭环。
- **No Need to do anything（无需跟进/无需开 FE）**：
    
    - 瞬断且已自行恢复，优先告知客户观察；
    - 故障点在外部/对端，我方无须做操作；
    - 误升级的单据（如纯商务/需求单，需退回或转交对应团队）。

#### 维度二：技术处理与流转路径

1. **内部自主排查与配置调整**：路由调整、流量切换、端口状态处理等；
2. **报障供应商（Fault Escalated to Vendor）**：确认涉及底层光缆、运营商传输、BGP Peer 或三方资源，发起供应商报障；
3. **派发现场操作（Escalate to Onsite Team）**：涉及机房硬件、模块更换、跳线插拔等物理层问题，开现场操作单给交付团队；
4. **升级高级技术支持（Escalate to T2 / T3）**：30 分钟无法定位或重大复杂网络问题，在 FE 标记并升级至对应产品线 T2/T3 协同。

### 3、FE 基本流程是什么，每一步是做什么的？

| 步骤                 | 状态（Status）             | 主要操作与内容                                                                                                                                                                                                                                        |
| ------------------ | ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **步骤 1：新建 FE**     | `New`                  | 点击 **新建 Fault Event 2.0**，填写核心字段：  <br>① **Subject（标题）**：统一格式 `[Node/Node1-Node2]-Fault Title`，如 `[SIN1-FRA2]-Circuit down`  <br>② **Origin（起源）**：选择 `Customer`、`Alert`、`Vendor Notification` 或 `Internal Team`  <br>③ 若为 T1 升级的需求报障，单子类型选择需求单 |
| **步骤 2：提交基础信息**    | `New` → `Processing`   | 点击 **Submit Basic info**：  <br>① 填写故障优先级（Priority P0–P3）、开始时间、产品线、故障现象  <br>② 填写涉及的故障节点  <br>③ 点击 **Next**，状态变为 `Processing`（处理中）                                                                                                              |
| **步骤 3：调查排障与进展推进** | `Processing`           | 故障未恢复、处理中：  <br>① 在 **Fault Detail** 维护具体排查信息  <br>② 点击 **Submit Progress Update** 定期更新排障进展  <br>③ 如需外部协同，点击 **Fault Escalated** 报障供应商，或开立现场操作单  <br>④ 如需升级 T2/T3，勾选 `If the FE escalate to T2`  <br>⑤ 根据故障影响范围填写内部网络影响评估等级                    |
| **步骤 4：确认恢复与待根因**  | `Recover, Pending RCA` | 业务/线路确认恢复后：  <br>① 点击 **Mark as Recovered**，填写准确的恢复时间  <br>② 持续跟进故障根因  <br>③ 收到报告后填写 **RCA/RFO** 详细描述  <br>④ 选择对应的 **Root Cause**，如 `Direct Vendor Issue`、`Zenlayer Device Issue`、`DDoS`、`Customer Reason` 等                                   |
| **步骤 5：关闭工单**      | `Closed`               | ① 确认 FE 的 **RFO/RCA** 已填写完整  <br>② 确认关联报障单的恢复时间与 RFO 均已填写完整  <br>③ 点击 **Close FE2.0** 关单                                                                                                                                                       |

### 4、FE 如何更新或者交接？

#### （1）进展更新（Submit Progress Update）

- **操作路径**：在 FE 详情页点击 **Submit Progress Update**，在 `Update Message` 填写有效排查进展，内容会自动同步到工单 Chatter 中。
- **跟进频率（SLA 要求）**：
    
    - **P0**（重大故障/MFF）：每 **1 小时** 至少主动更新一次；
    - **P1**（日常中断类故障）：每 **2 小时** 至少主动更新一次；
    - **P2**（非中断类故障，如丢包抖动）：每 **4 小时** 至少主动更新一次；
    - **P3**（无直接业务影响类）：每 **8 小时** 至少更新一次；
    - 客户催促或有外部更新时，需主动同步刷新 FE。
- **长期跟进（Long-term Follow-up）**：
    
    - 如遇海缆中断修复周期长、等待现场作业或供应商明确需数天后提供 RFO，勾选 **If Need Long-term Follow-up** 并必须填写 **Next Update Time（下次更新时间）**。

#### （2）工单交接（Handover）

- **操作路径**：
    
    - 在 **Submit Progress Update** 弹窗中勾选 **If Need Handover**；
    - 在 **Change Owner** 选择接班同事；
    - 必须在 **Update Message** 中填写一次完整的当前有效进展；
    - 保存后，FE2.0 的 Owner 会变更为对方，系统会在 Chatter 自动 @ 对应同事。
- **交接规范**：
    
    - **严禁无效交接**：禁止在无任何实质进展的情况下复制粘贴上一班内容交接；
    - **告警 FE**：仅交接给下班次看告警的同学，交接前须确认是否已恢复（已恢复的推到 Waiting RFO/RCA）；等待交付现场的单子问明预计时间后设为长期跟进即可，无需交接；
    - **客户故障 FE**：Processing 状态的必须交接给下班次处理客户故障的同学，组内需均衡分配；
    - **Waiting RFO/RCA**：无需交接，每位工程师每周定期清理自己名下待 RFO 的单子；
    - **交接主体**：所有的交接均以 FE 为主，T1 侧工单为辅。

### 5、如何去开现场操作单或者报障单？

#### （1）开报障单（Report to Vendor）

1. 在 FE2.0 处于 `Processing` 界面点击 **Fault Escalated**；
2. 勾选 **If the FE need to report to Vendor**；
3. **填写基本信息**：
    
    - 填写报障单标题（Subject）；
    - 选择 `If Our Direct Vendor`（是否直连供应商）、`Product and Service`（产品线）、`Sub Type`（故障子类）、`Current Status`（当前状态）、`Channel For Fault reporting`（Email / Portal / 其他）、`Fault source`（报障来源）；
4. **填写线路与测试信息**：
    
    - 填写 `Vendor`、`Circuit id/Peer ip`（线路编号或对等 IP）、`Start Time of Fault`（故障开始时间）；
    - 在 `How Can We Test And Verify` 中整理并粘贴详细排查与测试证据（如 MTR、丢包率、光衰等）；
5. **提交报障**：
    
    - 若是 **Portal**：点击 Next，并在对应供应商系统上开单；
    - 若是 **Email**：核对并修改系统生成的邮件模板后发出；
    - 报障单会自动与当前 FE 建立关联；关单前务必回填报障单的恢复时间和 RFO。

#### （2）开现场操作单（Escalate to Onsite Team）

1. 在 FE 的操作协同入口（Fault Escalated / Onsite 任务入口）选择开立现场操作单；
2. **填写机房及设备信息**：明确所在数据中心（IDC/Node）、机房机柜号、目标设备主机名/序列号及机位；
3. **填写操作指引与分类**：
    
    - 明确操作内容（如：插拔/更换光纤线缆、更换光模块、服务器带外重启/接远程、硬件更换等）；
    - 根据故障紧急程度标明工单类型（重大故障/主节点中断选择**紧急现场单**，催促交付加急；普通维护选择**普通现场单**）；
4. 派发给交付团队（IDC Delivery / Onsite Team），并在 FE 中跟踪现场执行进度；如涉及预约时间或较长等待，在 FE 设置长期跟进与预计完成时间。




# T1升级报障要求

> T1给noc提供信息的程度

其实简单来说，目前升级上来的问题主要分为两个方面：  
  
1. 故障排查及升级处理  
  
首先，需要确认客户使用的具体资源类型，例如 IPT、SDN、BMC、ZEC 等。  
  
在提交故障排查升级时，需要明确说明目前已经完成了哪些排查工作，并尽可能提供以下信息：  
- 故障发生及恢复时间。  
- 故障 MTR 信息。  
- 故障源 IP、目的 IP。  
- SDN 故障对应的线路编号。  
- BMC 或 ZEC 故障对应的具体设备公网 IP。  
- 已经执行过的排查操作及排查结果。  
如果目前尚未进行排查，或者暂时无法定位具体故障原因，也需要明确说明，不能仅简单提交一个故障现象就直接升级。  
  
2. 供应商报障  
  
同样，首先需要确认客户使用的具体资源类型，然后明确以下信息：  
- 故障发生及恢复时间（如尚未恢复，需注明故障仍在持续）。  
- 需要报障的具体线路编号（Circuit ID）。  
核心要求：  
  
无论是故障排查升级，还是供应商报障，都需要先确认客户的具体资源，再根据不同的升级类型准备相应的信息。  
  
尽可能在升级前完成基础排查、收集必要信息，确保升级内容清晰、完整，避免因信息缺失导致和客户反复沟通，影响故障处理效率。
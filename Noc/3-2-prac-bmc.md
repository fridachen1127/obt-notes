
### grafana bmc ip 查询

在Grafana BMC中通过BMC Device Search by Label来找到设备156.59.181.54 的监控


#  ES easystack 

- https://zenlayer.atlassian.net/wiki/x/qQCArgI

## ip->wo->cid

### VM登录


https://192.254.89.202/auth_login/

前后空格都删除


# 问题背景

![[IMG-20261211165939089.png]]

156.59.145.246
10.10.37.86

oss ipgo 确定是bmc

# 磁盘挂载

## bmc后台

### 先后点击

暂时无权限无法截图
 1. ipmi
 2.  console
### 群内自动生成code

### 输入label，点黑色条

![[IMG-20261211164625543.png]]

## bops ipmi

### login 输入1
![[IMG-20261211163544977.png]]


### 跳转输入动态设备用户名和密码

![[IMG-20261211163708970.png]]


类似格式（bmc后台生成）
用户名：zenxdN04v27
密码：Szo2xjdD@2pTuOla


### 查看运行状态

![[IMG-20261211163942009.png]]




#  reinstall config

##  bops reinstallOS

![[IMG-20261211164202899.png]]


示例：
![[IMG-20261211164222544.png]]

## 装机文档

- 大客户，[3704换机/装机需求 - GSC - Global Service Center - Confluence](https://zenlayer.atlassian.net/wiki/spaces/GSC/pages/11037147150/3704?xpis=eyJicmlkZ2UiOiJxdWlja0ZpbmQiLCJpZCI6IjE3OTY5NzMzMTk4MDIiLCJzb3VyY2UiOiJjb25mbHVlbmNlIn0%3D)
## 容量分配

如果服务器把系统和业务数据分开存，**通常给 `/data` 分配更多容量**。`/` 主要放操作系统、软件和系统日志，`/data` 通常放数据库、备份、业务文件等增长较快的数据。

| 挂载点     | 你这份 `Part Info` 里的 `SIZE` | 典型用途         | 调整前          | 调整后                  |
| ------- | ------------------------: | ------------ | ------------ | -------------------- |
| `/`     |                       200 | 操作系统、软件、系统日志 | others(1700) | 200                  |
| `/data` |                      3320 | 数据库、业务文件、备份  | 50           | others数据分配更多容量（3320） |

## 网卡命名修改


> 1. 重装网卡命名规范为ethx模式， 内网eth0，公网eth1。用户指定具体名称


**命名含义解析**

- `eth`：**Ethernet**（以太网）的英文缩写，代表以太网物理/虚拟网卡接口。
- `x`：是一个**数字编号/索引**（通常从 `0` 开始递增，即 `0, 1, 2, 3...`），表示系统识别到的第几块网卡设备。

**为什么特别强调“ethx 模式”？**

- **现代 Linux 默认命名**：CentOS 7/8/9、Ubuntu 等系统默认采用了“一致性/可预测网卡命名规则”（Predictable Network Interface Names），网卡名字通常是 `eno1`、`ens33`、`enp2s0f0` 这种依赖硬件拓扑的复杂名称。
    
- **重装还原为** `ethx`：为了运维脚本的自动化与统一标准化交付，重装系统时通常会通过修改内核启动参数（如在 GRUB 中添加 `net.ifnames=0 biosdevname=0`）或编写 `udev` 规则，将网卡名强制统一改回经典、简洁的 `eth0`、`eth1`（即 `ethx` 模式）。

## hostname: WO

![[IMG-20261211164349665.png]]


# 作业
## 1 bmc重启

https://zenlayer.atlassian.net/wiki/spaces/GSC/pages/12234948793/BMC
### 1.1 bops查询失败

| 教程步骤                                                                    | 工具      | 截图                             | 结果                         |
| ----------------------------------------------------------------------- | ------- | ------------------------------ | -------------------------- |
| 如BOPS显示设备出现预下线提示，升级SRE询问预下线原因，是否可以取消预下线状态进行操作                           | bops    | ![[IMG-20261113101520586.png]] | 查询无结果，无预下线提示               |
| BMC重启为高危操作，反复核实确认设备信息（SN,IP）以及归属，防止人为事故产生。此操作时，建议同时长ping操作服务器IP，以确认操作进度 | 无       | 无                              | sn序列号在产品上，ip是确认客户提供的ip是否正确 |
|                                                                         | 命令行ping | ![[IMG-20261113102156476.png]] | time out 丢包100%            |
| 涉及重启需求，应通过BOPS进入IPMI查看服务器所处状态，截图客户确认后方可操作                               | bops    | 同1                             | bops无ipmi信息                |

### 1.2 其他替代查询
- grafana bmc - ip usage 
·
![[IMG-20261113103533301.png]]

- oss-bmc

![[IMG-20261113103647703.png]]


## 2 操作换机


- 需求处理类-操作流程-换机, https://zenlayer.atlassian.net/wiki/spaces/GSC/pages/12234195855/BMC
- 指导手册, https://zenlayer.atlassian.net/wiki/spaces/GSC/pages/10398826744/BMC?xpis=eyJicmlkZ2UiOiJzbWFydExpbmtzIiwiaWQiOiIxNzk0NTM1MjU0NzIxIiwic291cmNlIjoiY29uZmx1ZW5jZSJ9
- 需求处理-bmc查询类-设备硬件查询, https://zenlayer.atlassian.net/wiki/spaces/GSC/pages/12234883245/-BMC

### 2.1 bops查zone

![[IMG-20261113104333412.png]]

SEL2D


### 2.2 oss 开wo

oss-交付任务-右上角新建BMC VIP Post-sale Replacement/ BMC Self-Service Post-sale Replacement


![[IMG-20261113104740866.png]]

输入ip，zone，客户名称。查询没有结果

![[IMG-20261113105133012.png]]


### 2.3 查库存

- oss-idc资源-设备管理，根据换机具体类型和详细信息进一步筛选
- grafana bmc - bmc - pub tools - sever detail by label：区域库存，装机来源

![[IMG-20261113110010171.png]]

![[IMG-20261113110119515.png]]


![[IMG-20261113110512933.png]]



# BMC 

- 199.18.238.254，156.59.181.54都查不到

BMC设备重启：BOPS登录BMC设备查设备日志看是否有重启记录，以及为何重启就行。
<mark style="background:#fff88f">疑问：库存查询oss和grafana哪个用的多？</mark>
## reset log

details点进去，最下面

![[IMG-20261118174416706.png]]

![[IMG-20261118174650270.png]]


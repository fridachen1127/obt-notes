
### zrt view 区别

![[IMG-20261120124316352.png]]

| 排障问题                     | 优先查看                                     | 重点指标                         |
| ------------------------ | ---------------------------------------- | ---------------------------- |
| 骨干线路是否跑高？                | Backbone Port Traffic View               | In/Out bps、端口利用率             |
| 某台 PE 的 Ethernet49 是否拥塞？ | Device Port Traffic View                 | Interface Traffic、Port Speed |
| 某个站点整体流量是否异常？            | Traffic View V2.0                        | 流量趋势、峰值、站点维度                 |
| 设备是否掉线或异常？               | Device Status                            | Device Up/Down、CPU、Memory    |
| 维护后接口是否恢复？               | Device Status + Device Port Traffic View | Interface Status、流量是否恢复      |

### 线路命名参数

![[IMG-20261120095016813.png]]

`AP-SIN5-ZRT-PE-9:1/1/c2/1#AP-BKK4-ZRT-PE-2:1/1/c3/1`

| 字段         | 含义               | 说明                 |
| ---------- | ---------------- | ------------------ |
| `AP`       | Asia Pacific     | 亚太区域               |
| `SIN5`     | Singapore Site 5 | 新加坡第 5 站点          |
| `BKK4`     | Bangkok Site 4   | 曼谷第 4 站点           |
| `ZRT`      | 设备或网络产品标识        | 具体含义需根据内部命名规范确认    |
| `PE`       | Provider Edge    | 服务提供商边缘设备          |
| `9`、`2`    | 设备编号             | 同站点内区分设备           |
| `1/1/c2/1` | Interface        | 物理接口编号，具体层级取决于设备厂商 |
| `#`        | 分隔符              | 分隔链路两端             |

不同厂商接口命名不同。

|厂商|接口示例|解释|
|---|---|---|
|Cisco IOS|`Gi1/0/1`|GigabitEthernet，设备成员/槽位/端口等|
|Cisco IOS XR|`Hu0/0/0/1`|HundredGigE，机框/槽位/模块/端口|
|Nokia SR OS|`1/1/c2/1`|常见为槽位/MDA/连接器/通道|
|Juniper|`et-0/0/1`|高速以太网接口|
|Arista|`Ethernet49`|以太网端口 49|

截图中的 `1/1/c2/1` 具有 Nokia SR OS 常见的接口编号形式，但**仅凭名称不能确定设备厂商**。
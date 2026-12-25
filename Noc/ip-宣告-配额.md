

# IP


## 运营商回收IP地址段


## IPv6地址异常



## ip下发失败



## IP不通


# ip宣告

![[IMG-20261127112854491.png]]


## ip配额

在 **Juniper Junos** 上，用 `prefix-limit maximum` 设置**本机从 BGP 邻居接收的前缀数上限**。下面用 `IX-RS` 作为示例组名，假设组内会话已配置 IPv4 和 IPv6 单播。若工单里的 **IPv6 2,000** 是供应商对**我方宣告**设置的接收上限，需要由供应商在它那侧调高。[Juniper Networks](https://www.juniper.net/documentation/us/en/software/junos/cli-reference/topics/ref/statement/prefix-limit-edit-protocols-bgp.html?utm_source=chatgpt.com)

### 设置或调整上限

| 操作                           | Junos 配置模式命令                                                                   |
| ---------------------------- | ------------------------------------------------------------------------------ |
| 设置 IPv4 上限为 **10,000**       | `set protocols bgp group IX-RS family inet unicast prefix-limit maximum 10000` |
| 设置 IPv6 上限为 **2,000**        | `set protocols bgp group IX-RS family inet6 unicast prefix-limit maximum 2000` |
| 将 IPv6 从 **2,000 调到 3,000**  | `set protocols bgp group IX-RS family inet6 unicast prefix-limit maximum 3000` |
| 移除该组的 IPv6 `prefix-limit` 配置 | `delete protocols bgp group IX-RS family inet6 unicast prefix-limit`           |

**调高或调低都直接 `set` 新值**。如果只改一台 route server，可以把命令路径改为 `group IX-RS neighbor <peer-ip> family ...`。在 Junos 上，邻居层一旦单独配置了 `family`，就只用邻居层的 `family` 配置。如果原本从组级继承 IPv4 和 IPv6，只在邻居层加 `inet6` 可能让该邻居失去 IPv4 路由交换。修改前先看现有配置层级。[Juniper Networks](https://www.juniper.net/documentation/us/en/software/junos/cli-reference/topics/ref/statement/prefix-limit-edit-protocols-bgp.html?utm_source=chatgpt.com)

### 调整超限时的动作

只设 `maximum` 时，超过阈值会记录日志。如果已有 `teardown`，修改 `maximum` 会保留这个动作。以下是给 IPv6 **开启**和**移除** `teardown` 的命令，按所需行为选一条。[Juniper Networks](https://www.juniper.net/documentation/us/en/software/junos/cli-reference/topics/ref/statement/prefix-limit-edit-protocols-bgp.html?utm_source=chatgpt.com)

```
set protocols bgp group IX-RS family inet6 unicast prefix-limit teardown 80
delete protocols bgp group IX-RS family inet6 unicast prefix-limit teardown
```

`teardown 80` 里的 **80 是提前记录告警的百分比**。以上限 3,000 为例，超过 **2,400** 会记日志，达到配置的最大前缀数时会拆掉 BGP 会话。若现网配置写的是 `accepted-prefix-limit`，就沿用那条配置路径。它统计通过入站策略的前缀，`prefix-limit` 统计收到的前缀。[Juniper Networks](https://www.juniper.net/documentation/us/en/software/junos/cli-reference/topics/ref/statement/prefix-limit-edit-protocols-bgp.html?utm_source=chatgpt.com)

### 提交前后怎么核对

```
show configuration protocols bgp group IX-RS | display inheritance
show bgp neighbor <peer-ip>
show route advertising-protocol bgp <peer-ip>
```

- **我方收、我方设上限**：在 `show bgp neighbor` 中看对应地址族的 `Received prefixes`。如果用的是 `accepted-prefix-limit`，看 `Accepted prefixes`。调低前尤其要核对当前条数和 `teardown`。[Juniper Networks](https://www.juniper.net/documentation/us/en/software/junos/cli-reference/topics/ref/command/show-bgp-neighbor.html?utm_source=chatgpt.com)
- **我方发、供应商设上限**：用 `show route advertising-protocol bgp` 核对我方发给该邻居的前缀，再与供应商确认的接收上限比较。[Juniper Networks](https://www.juniper.net/documentation/us/en/software/junos/bgp/topics/topic-map/troubleshooting-bgp-sessions.html?utm_source=chatgpt.com)

在配置模式先执行 `show | compare` 和 `commit check`，确认范围正确后 `commit`。提交后用 `show bgp neighbor <peer-ip>` 核对会话仍为 `Established`，以及对应地址族的路由数。

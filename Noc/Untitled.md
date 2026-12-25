
# 1 雅加达IP: 129.227.44.138 和香港  156.59.99.126 无法互通，请检查原因，并给出修复方案。 （在链路中有几条多余配置，请尝试找出）

Ps：请不要修改服务器配置，如需登录156.59.99.126香港设备，可使用root/Welcome@888!

雅加达129.227.44.138是配置在雅加达服务器129.227.44.66上， IP show：

![[IMG-20261225145330521.png]]

![[IMG-20261225145330596.png]]  
没有放行vlan3003  
需要在接口添加  port trunk allow-pass vlan 1000 to 2000 4002 4005 3003  
![[IMG-20261225145330611.png]]这两个是多余的ip route-static 129.227.44.138 255.255.255.255 Vlanif3003 tag 902 description cyril:test

ip route-static 129.227.44.138 255.255.255.255 Vlanif3003 129.227.44.138 tag 902 description cyril:test

# 2、达拉斯到107.155.24.43 IP有周期性丢包，请检查原因，并给出调整方案。

![[IMG-20261225145330626.png]]  
dfw-sin方向看是走的ntt。在ntt丢包，  
![[IMG-20261225145330645.png]]  
sin-dfw方向走的骨干，骨干在对应时间点正常，检查确认可以确认为ntt域内异常  
![[IMG-20261225145330662.png]]调整方案：4.cr.idc.dfw1  ip prefix-list pl_FROM-LUMEN-LPC-PREF seq 50 permit 107.155.24.0 24  
将其他出口拉高，绕开ntt

# 3、要实现在1.cr.idc.sin1上查看IP:193.118.48.59的路由选路是走2.cr.idc.sin1的TATA，请给出调整命令

       2.cr.idc.sin1 set policy-options route-filter-list rf_FROM-TATA-LPC-PREF 193.118.48.0/21 exact

# 4、要实现在2.cr.idc.dxb1上查看107.155.27.35路由，选路走1.cr.idc.dxb1的ETISALAT，请给出调整命令

      1.cr.idc.dxb1 ip prefix-list pl_IPT-IN-ETISALAT-LPC-PREF seq 130 permit 107.155.27.0/24

# 5、要实现在3.cr.idc.eur1上查看23.90.168.50路由，选路是走的2.cr.idc.eur2的RASCOM，请给出调整命令?

  
2.cr.idc.eur2   ip ip-prefix pl_FROM-RASCOM-LPC-PREF index 110 permit 23.90.168.0 23


# 6、1.cr.idc.osa2的128.241.6.202 这个NTT peer在0:00-06:00有维护，你需要做什么操作，如果需要配置，请给出具体配置。  

![[IMG-20261225145330681.png]]  
![[IMG-20261225145330695.png]]

# 7、如果FJR节点失联，请给出你需要做什么操作

   1、电话联系t3和leader  
   2、通知客户  
![[IMG-20261225145330711.png]]  
3、报障上联供应商，给机房开单确认电力是否正常、并且安排现场  
[IPNOC@etisalat.ae](mailto:IPNOC@etisalat.ae)  ---供应商， ---20分钟不反馈。升级采购  
Deepak Kaushik <[deepak.kaushik@zenlayer.com](mailto:deepak.kaushik@zenlayer.com "mailto:deepak.kaushik@zenlayer.com")>

  
[smarthub@dc.etisalat.ae](mailto:smarthub@dc.etisalat.ae) (FJR1机房联系邮箱)

  
![[IMG-20261225145330723.png]]  
4、确认是设备问题后，跟t3确认维修方案，
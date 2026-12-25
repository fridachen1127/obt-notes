

# smokeping

![[IMG-20261202151011284.png]]

监控目标管理->group cid

这个group这里直接输入客户的cid就行，像TT就在我们这有很多监控
其实能搜到的还是少数，但是同一个客户名下的同段IP或者同个站点的都可以看看参考下

这个也是看客户丢包的时候用，有的客户我们给他添加监控了，他来报的时候我们可以直接查看，然后找到丢包时间可以看下有没有抓到mtr分析下在哪里丢包


![[IMG-20261202164654414.png]]

target ip: 103.103.42.43
from sin, to pk
探测点：sg

![[IMG-20261202164829752.png]]

优先ping.pe, aiop mtr比较卡

#  夜莺

夜莺用的不多，只有grafana看不了的再去这上面，但这也不说明夜莺的监控更全
grafana>>>夜莺

https://zenlayer.atlassian.net/wiki/x/OYC2zwI

搜索device traffic view 

![[IMG-20261202170738768.png]]


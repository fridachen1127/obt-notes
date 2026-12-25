


# geo

[128.1.170.133 | Hong Kong, AS21859, VPN Not Detected | IPinfo](https://ipinfo.io/128.1.170.133?lookup_source=search-bar)

# abuse

[02161548 | Case | Salesforce](https://zenlayer.lightning.force.com/lightning/r/Case/500UL00001D6yPoYAJ/view)

![[IMG-20261218171353806.png]]

# mobax


```
frida.chen@3.cr.idc.hkg3> show route 128.1.170.133

inet.0: 1084553 destinations, 1992188 routes (1084551 active, 0 holddown, 5187 hidden)
+ = Active Route, - = Last Active, * = Both

128.1.170.128/28   *[BGP/170] 8w2d 09:05:44, localpref 2000, from 45.43.32.26
                      AS path: I, validation-state: unverified
                       to 192.254.91.207 via ae16.101
                    >  to 192.254.91.209 via ae17.101
                    [BGP/170] 2w0d 12:37:32, localpref 2000, from 107.155.25.2
                      AS path: I, validation-state: unverified
                    >  to 192.254.91.207 via ae16.101
                    [BGP/170] 8w2d 09:05:44, localpref 2000, from 45.43.32.27
                      AS path: I, validation-state: unverified
                    >  to 192.254.91.209 via ae17.101

ZDP-PBR.inet.0: 3513 destinations, 3513 routes (3513 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

128.1.170.128/28   *[BGP/170] 8w2d 09:05:44, localpref 2000, from 45.43.32.26
                      AS path: I, validation-state: unverified
                       to 192.254.91.207 via ae16.101
                    >  to 192.254.91.209 via ae17.101

{master}

```

```
frida.chen@3.cr.idc.hkg3> show configuration interfaces ae17
description "IBB:d(6.cs.idc.hkg3):p(ae1):bw(100G)";
vlan-tagging;
aggregated-ether-options {
    lacp {
        active;
    }
}
unit 101 {
    description "IBB:d(6.cs.idc.hkg3):p(irb.101)";
    vlan-id 101;
    family inet {
        sampling {
            input;
        }
        address 192.254.91.208/31;
    }
    family iso;
    family inet6 {
        sampling {
            input;
        }
        address 2602:ffe4:0:162::2/126;
    }
}

{master}

```

```
frida.chen@6.cs.idc.hkg3> show route 128.1.170.133

inet.0: 3903 destinations, 7527 routes (3901 active, 0 holddown, 2 hidden)
+ = Active Route, - = Last Active, * = Both

128.1.170.128/28   *[Static/5] 8w2d 09:11:17, tag 902
                    >  to 209.177.84.198 via ae35.0
                    [BGP/170] 2w0d 12:43:05, localpref 2000, from 107.155.25.2
                      AS path: I, validation-state: unverified
                       to 192.254.91.208 via irb.101
                    >  to 192.254.91.110 via ae5.2011
                    [BGP/170] 8w2d 09:11:49, localpref 2000, from 107.155.25.16
                      AS path: I, validation-state: unverified
                       to 192.254.91.208 via irb.101
                    >  to 192.254.91.110 via ae5.2011

{master:0}

```


```
frida.chen@6.cs.idc.hkg3> show configuration interfaces ae35
description "CUS:cid(135735):w(643496):st(HKG1530607):bw(100G)";
aggregated-ether-options {
    lacp {
        active;
    }
}
unit 0 {
    family inet {
        address 209.177.84.197/30;
        address 209.177.84.245/30;
    }
    family inet6 {
        address 2602:ffe4:0:23b::1/126;
        address 2602:ffe4:0:23e::1/126;
    }
}

{master:0}

```
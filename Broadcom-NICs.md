##  HPE Eth 10Gb 2p 537FLR-SFP+ Adptr

```
none134@pci0:93:0:0:    class=0x020000 card=0x02c51590 chip=0x16d714e4 rev=0x01 hdr=0x00
    vendor     = 'Broadcom Inc. and subsidiaries'
    device     = 'BCM57414 NetXtreme-E 10Gb/25Gb RDMA Ethernet Controller'
    class      = network
    subclass   = ethernet
none135@pci0:93:0:1:    class=0x020000 card=0x02c51590 chip=0x16d714e4 rev=0x01 hdr=0x00
    vendor     = 'Broadcom Inc. and subsidiaries'
    device     = 'BCM57414 NetXtreme-E 10Gb/25Gb RDMA Ethernet Controller'
    class      = network
    subclass   = ethernet
```

Add to /boot/loader.conf for MidnightBSD 3.2.x

```
dev.bnxt.0.iflib.override_nrxqs="8"
dev.bnxt.0.iflib.override_ntxqs="8"
dev.bnxt.1.iflib.override_nrxqs="8"
dev.bnxt.1.iflib.override_ntxqs="8"
if_bnxt_load="YES"
```

Tested with HPE firmware

```
HPE Broadcom NetXtreme-E Firmware Package for BCM5741x adapters
Name: HPE Broadcom NetXtreme-E Firmware Package for BCM5741x adapters
Version: 232.1.132008
File name: bcm232.1.132008.Optimized.pup.fwpkg
Size: 8.07 MB
Uploaded: 2025-05-14 17:23
```


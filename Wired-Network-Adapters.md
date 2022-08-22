mports drivers
Supported NICs that aren't part of the main kernel, but require mports to build



net/aquantia-atlantic-kmod

Supports:

 * Aquantia AQtion 10Gbit Network Adapter
 * Aquantia AQtion 5Gbit Network Adapter
 * Aquantia AQtion 2.5Gbit Network Adapter



net/realtek-re-kmod

Supported devices:

* 2.5G Gigabit Ethernet
  - RTL8125 / RTL8125B(S)

* 10/100/1000M Gigabit Ethernet
  - RTL8111B / RTL8111C / RTL8111D / RTL8111E / RTL8111F / RTL8111G(S)
    RTL8111H(S) / RTL8118(A)(S) / RTL8119i / RTL8111L / RTL8111K
  - RTL8168B / RTL8168E / RTL8168H
  - RTL8111DP / RTL8111EP / RTL8111FP
  - RTL8411 / RTL8411B

* 10/100M Fast Ethernet
  - RTL8101E / RTL8102E / RTL8103E / RTL8105E / RTL8106E / RTL8107E
  - RTL8401 / RTL8402



net/intel-ixl-kmod

ixl driver supports all X710 and XL710-based 40-gigabit network connections.



net/intel-ix-kmod

The ix driver supports all 10-gigabit network connections based on
82599, 82598EB, X520, X540, and X550 series controllers. 
(there is also a driver in the base kernel for many of these)



net/intel-em-kmod

Intel gigabit network adapters.  Most of these are supported by the base kernel



MidnightBSD 2.1 kernel/module supported
The ae(4) driver supports Attansic/Atheros L2 PCIe FastEthernet controllers, and is known to support the following hardware:

ASUS EeePC 701

ASUS EeePC 900

Other hardware may or may not work with this driver.

The age(4) driver provides support for LOMs based on Attansic/Atheros L1 Gigabit Ethernet controller chips, including:

ASUS M2N8-VMX

ASUS M2V

ASUS M3A

ASUS P2-M2A590G

ASUS P5B-E

ASUS P5B-MX/WIFI-AP

ASUS P5B-VMSE

ASUS P5K

ASUS P5KC

ASUS P5KPL-C

ASUS P5KPL-VM

ASUS P5K-SE

ASUS P5K-V

ASUS P5L-MX

ASUS P5DL2-VM

ASUS P5L-VM 1394

ASUS G2S

The alc(4) device driver provides support for the following Ethernet controllers:

Atheros AR8131 PCI Express Gigabit Ethernet controller

Atheros AR8132 PCI Express Fast Ethernet controller

Atheros AR8151 v1.0 PCI Express Gigabit Ethernet controller

Atheros AR8151 v2.0 PCI Express Gigabit Ethernet controller

Atheros AR8152 v1.1 PCI Express Fast Ethernet controller

Atheros AR8152 v2.0 PCI Express Fast Ethernet controller

Atheros AR8161 PCI Express Gigabit Ethernet controller

Atheros AR8162 PCI Express Fast Ethernet controller

Atheros AR8171 PCI Express Gigabit Ethernet controller

Atheros AR8172 PCI Express Fast Ethernet controller

Killer E2200 Gigabit Ethernet controller

Killer E2400 Gigabit Ethernet controller

Killer E2500 Gigabit Ethernet controller

The ale(4) device driver provides support for the following Ethernet controllers:

Atheros AR8113 PCI Express Fast Ethernet controller

Atheros AR8114 PCI Express Fast Ethernet controller

Atheros AR8121 PCI Express Gigabit Ethernet controller

[i386,amd64] Adapters supported by the aue(4) driver include:

Abocom UFE1000, DSB650TX_NA

Accton USB320-EC, SpeedStream

ADMtek AN986, AN8511

Billionton USB100, USB100LP, USB100EL, USBE100

Corega Ether FEther USB-T, FEther USB-TX, FEther USB-TXS

D-Link DSB-650, DSB-650TX, DSB-650TX-PNA

Elecom LD-USBL/TX

Elsa Microlink USB2Ethernet

HP hn210e

I-O Data USB ETTX

Kingston KNU101TX

LinkSys USB10T adapters that contain the AN986 Pegasus chipset, USB10TA, USB10TX, USB100TX, USB100H1

MELCO LUA-TX, LUA2-TX

Netgear FA101

Planex UE-200TX

Sandberg USB to Network Link (model number 133-06)

Siemens Speedstream

SmartBridges smartNIC

SMC 2202USB

SOHOware NUB100

[i386,,amd64] The axe(4) driver supports ASIX Electronics AX88172/AX88178/AX88772/AX88772A/AX88772B/AX88760 based USB Ethernet adapters including:

AX88172:

AboCom UF200

Acer Communications EP1427X2

ASIX AX88172

ATen UC210T

Billionton SnapPort

Billionton USB2AR

Buffalo (Melco Inc.) LUA-U2-KTX

Corega USB2_TX

D-Link DUBE100

Goodway GWUSB2E

JVC MP_PRX1

LinkSys USB200M

Netgear FA120

Sitecom LN-029

System TALKS Inc. SGC-X2UL

AX88178:

ASIX AX88178

Belkin F5D5055

Logitec LAN-GTJ/U2A

Buffalo (Melco Inc.) LUA3-U2-AGT

Planex Communications GU1000T

Sitecom Europe LN-028

AX88772:

ASIX AX88772

Buffalo (Melco Inc.) LUA3-U2-ATX

D-Link DUBE100B1

Planex UE-200TX-G

Planex UE-200TX-G2

AX88772A:

ASIX AX88772A

Cisco-Linksys USB200Mv2

AX88772B:

ASIX AX88772B

Lenovo USB 2.0 Ethernet

AX88760:

ASIX AX88760

ASIX Electronics AX88178A/AX88179 USB Gigabit Ethernet adapters (axge(4) driver)

[i386,amd64] The bce(4) driver provides support for various NICs based on the QLogic NetXtreme II family of Gigabit Ethernet controllers, including the following:

QLogic NetXtreme II BCM5706 1000Base-SX

QLogic NetXtreme II BCM5706 1000Base-T

QLogic NetXtreme II BCM5708 1000Base-SX

QLogic NetXtreme II BCM5708 1000Base-T

QLogic NetXtreme II BCM5709 1000Base-SX

QLogic NetXtreme II BCM5709 1000Base-T

QLogic NetXtreme II BCM5716 1000Base-T

Dell PowerEdge 1950 integrated BCM5708 NIC

Dell PowerEdge 2950 integrated BCM5708 NIC

Dell PowerEdge R710 integrated BCM5709 NIC

HP NC370F Multifunction Gigabit Server Adapter

HP NC370T Multifunction Gigabit Server Adapter

HP NC370i Multifunction Gigabit Server Adapter

HP NC371i Multifunction Gigabit Server Adapter

HP NC373F PCIe Multifunc Giga Server Adapter

HP NC373T PCIe Multifunction Gig Server Adapter

HP NC373i Multifunction Gigabit Server Adapter

HP NC373m Multifunction Gigabit Server Adapter

HP NC374m PCIe Multifunction Adapter

HP NC380T PCIe DP Multifunc Gig Server Adapter

HP NC382T PCIe DP Multifunction Gigabit Server Adapter

HP NC382i DP Multifunction Gigabit Server Adapter

HP NC382m DP 1GbE Multifunction BL-c Adapter

[amd64, i386] Broadcom BCM4401 based Fast Ethernet adapters (bfe(4) driver)

[i386,amd64] The bge(4) driver provides support for various NICs based on the Broadcom BCM570x family of Gigabit Ethernet controller chips, including the following:

3Com 3c996-SX (1000baseSX)

3Com 3c996-T (10/100/1000baseTX)

Apple Thunderbolt Display (10/100/1000baseTX)

Apple Thunderbolt to Gigabit Ethernet Adapter (10/100/1000baseTX)

Dell PowerEdge 1750 integrated BCM5704C NIC (10/100/1000baseTX)

Dell PowerEdge 2550 integrated BCM5700 NIC (10/100/1000baseTX)

Dell PowerEdge 2650 integrated BCM5703 NIC (10/100/1000baseTX)

Dell PowerEdge R200 integrated BCM5750 NIC (10/100/1000baseTX)

Dell PowerEdge R300 integrated BCM5722 NIC (10/100/1000baseTX)

IBM x235 server integrated BCM5703x NIC (10/100/1000baseTX)

HP Compaq dc7600 integrated BCM5752 NIC (10/100/1000baseTX)

HP ProLiant NC7760 embedded Gigabit NIC (10/100/1000baseTX)

HP ProLiant NC7770 PCI-X Gigabit NIC (10/100/1000baseTX)

HP ProLiant NC7771 PCI-X Gigabit NIC (10/100/1000baseTX)

HP ProLiant NC7781 embedded PCI-X Gigabit NIC (10/100/1000baseTX)

Netgear GA302T (10/100/1000baseTX)

SysKonnect SK-9D21 (10/100/1000baseTX)

SysKonnect SK-9D41 (1000baseSX)

The bnxt(4) driver provides support for various NICs based on the Broadcom NetXtreme-C and NetXtreme-E families of Gigabit Ethernet controller chips, including the following:

Broadcom BCM57301 NetXtreme-C 10Gb Ethernet Controller

Broadcom BCM57302 NetXtreme-C 10Gb/25Gb Ethernet Controller

Broadcom BCM57304 NetXtreme-C 10Gb/25Gb/40Gb/50Gb Ethernet Controller

Broadcom BCM57304 NetXtreme-C Ethernet Virtual Function

Broadcom BCM57314 NetXtreme-C Ethernet Virtual Function

Broadcom BCM57402 NetXtreme-E 10Gb Ethernet Controller

Broadcom BCM57402 NetXtreme-E Ethernet Partition

Broadcom BCM57404 NetXtreme-E 10Gb/25Gb Ethernet Controller

Broadcom BCM57404 NetXtreme-E Ethernet Virtual Function

Broadcom BCM57404 NetXtreme-E Partition

Broadcom BCM57406 NetXtreme-E 10GBASE-T Ethernet Controller

Broadcom BCM57406 NetXtreme-E Partition

Broadcom BCM57407 NetXtreme-E 10GBase-T Ethernet Controller

Broadcom BCM57407 NetXtreme-E 25Gb Ethernet Controller

Broadcom BCM57407 NetXtreme-E Partition

Broadcom BCM57412 NetXtreme-E Partition

Broadcom BCM57414 NetXtreme-E Ethernet Virtual Function

Broadcom BCM57414 NetXtreme-E Partition

Broadcom BCM57416 NetXtreme-E Partition

Broadcom BCM57417 NetXtreme-E Ethernet Partition

Broadcom BCM57454 NetXtreme-E 10Gb/25Gb/40Gb/50Gb/100Gb Ethernet

[i386,amd64] The bxe(4) driver provides support for various NICs based on the QLogic NetXtreme II family of 10Gb Ethernet controller chips, including the following:

QLogic NetXtreme II BCM57710 10Gb

QLogic NetXtreme II BCM57711 10Gb

QLogic NetXtreme II BCM57711E 10Gb

QLogic NetXtreme II BCM57712 10Gb

QLogic NetXtreme II BCM57712- MF 10Gb

QLogic NetXtreme II BCM57800 10Gb

QLogic NetXtreme II BCM57800-MF 10Gb

QLogic NetXtreme II BCM57810 10Gb

QLogic NetXtreme II BCM57810-MF 10Gb

QLogic NetXtreme II BCM57840 10Gb / 20Gb

QLogic NetXtreme II BCM57840-MF 10Gb

The chips supported by the cas(4) driver are:

National Semiconductor DP83065 Saturn Gigabit Ethernet

Sun Cassini Gigabit Ethernet

Sun Cassini+ Gigabit Ethernet

The following add-on cards are known to work with the cas(4) driver at this time:

Sun GigaSwift Ethernet 1.0 MMF (Cassini Kuheen) (part no. 501-5524)

Sun GigaSwift Ethernet 1.0 UTP (Cassini) (part no. 501-5902)

Sun GigaSwift Ethernet UTP (GCS) (part no. 501-6719)

Sun Quad GigaSwift Ethernet UTP (QGE) (part no. 501-6522)

Sun Quad GigaSwift Ethernet PCI-X (QGE-X) (part no. 501-6738)

[i386,,amd64] The following devices are supported by the cdce(4) driver:

Prolific PL-2501 Host-to-Host Bridge Controller

Sharp Zaurus PDA

Terayon TJ-715 DOCSIS Cable Modem

[amd64, i386] Crystal Semiconductor CS89x0-based NICs (cs(4) driver)

[i386,amd64,powerpc] The cue(4) driver supports CATC USB-EL1210A based USB Ethernet adapters including:

Belkin F5U011/F5U111

CATC Netmate

CATC Netmate II

SmartBridges SmartLink

[i386,amd64] The cxgb(4) driver supports 10 Gigabit and 1 Gigabit Ethernet adapters based on the T3 and T3B chipset:

Chelsio 10GBase-CX4

Chelsio 10GBase-LR

Chelsio 10GBase-SR

The cxgbe(4) driver supports 100Gb and 25Gb Ethernet adapters based on the T6 ASIC:

Chelsio T6225-CR

Chelsio T6225-SO-CR

Chelsio T62100-LP-CR

Chelsio T62100-SO-CR

Chelsio T62100-CR

The cxgbe(4) driver supports 40Gb, 10Gb, and 1Gb Ethernet adapters based on the T5 ASIC:

Chelsio T580-CR

Chelsio T580-LP-CR

Chelsio T580-LP-SO-CR

Chelsio T560-CR

Chelsio T540-CR

Chelsio T540-LP-CR

Chelsio T522-CR

Chelsio T520-LL-CR

Chelsio T520-CR

Chelsio T520-SO

Chelsio T520-BT

Chelsio T504-BT

The cxgbe(4) driver supports 10Gb and 1Gb Ethernet adapters based on the T4 ASIC:

Chelsio T420-CR

Chelsio T422-CR

Chelsio T440-CR

Chelsio T420-BCH

Chelsio T440-BCH

Chelsio T440-CH

Chelsio T420-SO

Chelsio T420-CX

Chelsio T420-BT

Chelsio T404-BT

The cxgbev(4) driver supports Virtual Functions on 100Gb and 25Gb Ethernet adapters based on the T6 ASIC:

Chelsio T6225-CR

Chelsio T6225-SO-CR

Chelsio T62100-LP-CR

Chelsio T62100-SO-CR

Chelsio T62100-CR

The cxgbev(4) driver supports Virtual Functions on 40Gb, 10Gb and 1Gb Ethernet adapters based on the T5 ASIC:

Chelsio T580-CR

Chelsio T580-LP-CR

Chelsio T580-LP-SO-CR

Chelsio T560-CR

Chelsio T540-CR

Chelsio T540-LP-CR

Chelsio T522-CR

Chelsio T520-LL-CR

Chelsio T520-CR

Chelsio T520-SO

Chelsio T520-BT

Chelsio T504-BT

The cxgbev(4) driver supports Virtual Functions on 10Gb and 1Gb Ethernet adapters based on the T4 ASIC:

Chelsio T420-CR

Chelsio T422-CR

Chelsio T440-CR

Chelsio T420-BCH

Chelsio T440-BCH

Chelsio T440-CH

Chelsio T420-SO

Chelsio T420-CX

Chelsio T420-BT

Chelsio T404-BT

The dc(4) driver provides support for the following chipsets:

DEC/Intel 21143

ADMtek AL981 Comet, AN985 Centaur, ADM9511 Centaur II and ADM9513 Centaur II

ALi/ULi M5261 and M5263

ASIX Electronics AX88140A and AX88141

Conexant LANfinity RS7112 (miniPCI)

Davicom DM9009, DM9100, DM9102 and DM9102A

Lite-On 82c168 and 82c169 PNIC

Lite-On/Macronix 82c115 PNIC II

Macronix 98713, 98713A, 98715, 98715A, 98715AEC-C, 98725, 98727 and 98732

Xircom X3201 (cardbus only)

The following NICs are known to work with the dc(4) driver at this time:

3Com OfficeConnect 10/100B (ADMtek AN985 Centaur-P)

Abocom FE2500

Accton EN1217 (98715A)

Accton EN2242 MiniPCI

Adico AE310TX (98715A)

Alfa Inc GFC2204 (ASIX AX88140A)

Built in 10Mbps only Ethernet on Compaq Presario 7900 series desktops (21143, non-MII)

Built in Sun DMFE 10/100 Mbps Ethernet on Sun Netra X1 and Sun Fire V100 (DM9102A, MII)

Built in Ethernet on LinkSys EtherFast 10/100 Instant GigaDrive (DM9102, MII)

CNet Pro110B (ASIX AX88140A)

CNet Pro120A (98715A or 98713A) and CNet Pro120B (98715)

Compex RL100-TX (98713 or 98713A)

D-Link DFE-570TX (21143, MII, quad port)

Digital DE500-BA 10/100 (21143, non-MII)

ELECOM Laneed LD-CBL/TXA (ADMtek AN985)

Hawking CB102 CardBus

IBM EtherJet Cardbus Adapter

Intel PRO/100 Mobile Cardbus (versions that use the X3201 chipset)

Jaton XpressNet (Davicom DM9102)

Kingston KNE100TX (21143, MII)

Kingston KNE110TX (PNIC 82c169)

LinkSys LNE100TX (PNIC 82c168, 82c169)

LinkSys LNE100TX v2.0 (PNIC II 82c115)

LinkSys LNE100TX v4.0/4.1 (ADMtek AN985 Centaur-P)

Matrox FastNIC 10/100 (PNIC 82c168, 82c169)

Melco LGY-PCI-TXL

Microsoft MN-120 10/100 CardBus (ADMTek Centaur-C)

Microsoft MN-130 10/100 PCI (ADMTek Centaur-P)

NDC SOHOware SFA110A (98713A)

NDC SOHOware SFA110A Rev B4 (98715AEC-C)

NetGear FA310-TX Rev. D1, D2 or D3 (PNIC 82c169)

Netgear FA511

PlaneX FNW-3602-T (ADMtek AN985)

SMC EZ Card 10/100 1233A-TX (ADMtek AN985)

SVEC PN102-TX (98713)

Xircom Cardbus Realport

Xircom Cardbus Ethernet 10/100

Xircom Cardbus Ethernet II 10/100

[i386,amd64] Adapters supported by the de(4) driver include:

Adaptec ANA-6944/TX

Cogent EM100FX and EM440TX

Corega FastEther PCI-TX

D-Link DFE-500TX

DEC DE435, DEC DE450, and DEC DE500

ELECOM LD-PCI2T, LD-PCITS

I-O DATA LA2/T-PCI

SMC Etherpower 8432, 9332 and 9334

ZNYX ZX3xx

[i386] The ed(4) driver supports the following Ethernet NICs:

3Com 3c503 Etherlink II

AR-P500 Ethernet

Accton EN1644 (old model), EN1646 (old model), EN2203 (old model) (110pin) (flags 0xd00000)

Accton EN2212/EN2216/UE2216

Allied Telesis CentreCOM LA100-PCM_V2

Allied Telesis LA-98 (flags 0x000000) (PC-98)

Allied Telesis SIC-98, SIC-98NOTE (110pin), SIU-98 (flags 0x600000) (PC-98)

Allied Telesis SIU-98-D (flags 0x610000) (PC-98)

AmbiCom 10BaseT card (8002, 8002T, 8010 and 8610)

Bay Networks NETGEAR FA410TXC Fast Ethernet

Belkin F5D5020 PC Card Fast Ethernet

Billionton LM5LT-10B Ethernet/Modem PC Card

Billionton LNT-10TB, LNT-10TN Ethernet PC Card

Bromax iPort 10/100 Ethernet PC Card

Bromax iPort 10 Ethernet PC Card

Buffalo LPC2-CLT, LPC3-CLT, LPC3-CLX, LPC4-TX, LPC-CTX PC Card

Buffalo LPC-CF-CLT CF Card

CNet BC40 adapter

Compex Net-A adapter

Compex RL2000

Contec C-NET(98), RT-1007(98), C-NET(9N) (110pin) (flags 0xa00000) (PC-98)

Contec C-NET(98)E-A, C-NET(98)L-A, C-NET(98)P (flags 0x300000) (PC-98)

Corega Ether98-T (flags 0x000000) (PC-98)

Corega Ether PCC-T/EtherII PCC-T/FEther PCC-TXF/PCC-TXD PCC-T/Fether II TXD

Corega LAPCCTXD (TC5299J)

CyQ’ve ELA-010

DEC EtherWorks DE305

Danpex EN-6200P2

D-Link DE-298, DE-298P (flags 0x500000) (PC-98)

D-Link DE-660, DE-660+

D-Link IC-CARD/IC-CARD+ Ethernet

ELECOM LD-98P (flags 0x500000) (PC-98)

ELECOM LD-BDN, LD-NW801G (flags 0x200000) (PC-98)

ELECOM Laneed LD-CDL/TX, LD-CDF, LD-CDS, LD-10/100CD, LD-CDWA (DP83902A)

Hawking PN652TX PC Card (AX88790)

HP PC Lan+ 27247B and 27252A

IBM Creditcard Ethernet I/II

ICM AD-ET2-T, DT-ET-25, DT-ET-T5, IF-2766ET, IF-2771ET, NB-ET-T (110pin) (flags 0x500000) (PC-98)

I-O DATA LA/T-98, LA/T-98SB, LA2/T-98, ET/T-98 (flags 0x900000) (PC-98)

I-O DATA ET2/T-PCI

I-O DATA PCLATE

Kansai KLA-98C/T (flags 0x900000) (PC-98)

Kingston KNE-PC2, CIO10T, KNE-PCM/x Ethernet

KTI ET32P2 PCI

Linksys EC2T/PCMPC100/PCM100, PCMLM56

Linksys EtherFast 10/100 PC Card, Combo PCMCIA Ethernet Card (PCMPC100 V2)

Logitec LAN-98T (flags 0xb00000) (PC-98)

MACNICA Ethernet ME1 for JEIDA

MACNICA ME98 (flags 0x900000) (PC-98)

MACNICA NE2098 (flags 0x400000) (PC-98)

MELCO EGY-98 (flags 0x300000) (PC-98)

MELCO LGH-98, LGY-98, LGY-98-N (110pin), IND-SP, IND-SS (flags 0x400000) (PC-98)

MELCO LGY-PCI-TR

MELCO LPC-T/LPC2-T/LPC2-CLT/LPC2-TX/LPC3-TX/LPC3-CLX

NDC Ethernet Instant-Link

NEC PC-9801-77, PC-9801-78 (flags 0x910000) (PC-98)

NEC PC-9801-107, PC-9801-108 (flags 0x800000) (PC-98)

National Semiconductor InfoMover NE4100

NetGear FA-410TX

NetVin NV5000SC

Network Everywhere Ethernet 10BaseT PC Card

Networld 98X3 (flags 0xd00000) (PC-98)

Networld EC-98X, EP-98X (flags 0xd10000) (PC-98)

New Media LANSurfer 10+56 Ethernet/Modem

New Media LANSurfer

Novell NE1000/NE2000/NE2100

PLANEX ENW-8300-T

PLANEX EN-2298-C (flags 0x200000) (PC-98)

PLANEX EN-2298P-T, EN-2298-T (flags 0x500000) (PC-98)

PLANEX FNW-3600-T

Psion 10/100 LANGLOBAL Combine iT

RealTek 8019

RealTek 8029

Relia Combo-L/M-56k PC Card

SMC Elite 16 WD8013

SMC Elite Ultra

SMC EtherEZ98 (flags 0x000000) (PC-98)

SMC WD8003E/WD8003EBT/WD8003S/WD8003SBT/WD8003W/WD8013EBT/WD8013W and clones

SMC EZCard PC Card, 8040-TX, 8041-TX (AX88x90), 8041-TX V.2 (TC5299J)

Socket LP-E, ES-1000 Ethernet/Serial, LP-E CF, LP-FE CF

Surecom EtherPerfect EP-427

Surecom NE-34

TDK 3000/3400/5670 Fast Ethernet/Modem

TDK LAK-CD031, Grey Cell GCS2000 Ethernet Card

TDK DFL5610WS Ethernet/Modem PC Card

Telecom Device SuperSocket RE450T

Toshiba LANCT00A PC Card

VIA VT86C926

Winbond W89C940

Winbond W89C940F

C-Bus, ISA, PCI and PC Card devices are supported.

The ed(4) driver does not support the following Ethernet NICs:

Mitsubishi LAN Adapter B8895

The em(4) driver supports Gigabit Ethernet adapters based on the Intel 82540, 82541ER, 82541PI, 82542, 82543, 82544, 82545, 82546, 82546EB, 82546GB, 82547, 82571, 82572, 82573, and 82574 controller chips:

Intel PRO/1000 CT Network Connection (82547)

Intel PRO/1000 F Server Adapter (82543)

Intel PRO/1000 Gigabit Server Adapter (82542)

Intel PRO/1000 GT Desktop Adapter (82541PI)

Intel PRO/1000 MF Dual Port Server Adapter (82546)

Intel PRO/1000 MF Server Adapter (82545)

Intel PRO/1000 MF Server Adapter (LX) (82545)

Intel PRO/1000 MT Desktop Adapter (82540)

Intel PRO/1000 MT Desktop Adapter (82541)

Intel PRO/1000 MT Dual Port Server Adapter (82546)

Intel PRO/1000 MT Quad Port Server Adapter (82546EB)

Intel PRO/1000 MT Server Adapter (82545)

Intel PRO/1000 PF Dual Port Server Adapter (82571)

Intel PRO/1000 PF Quad Port Server Adapter (82571)

Intel PRO/1000 PF Server Adapter (82572)

Intel PRO/1000 PT Desktop Adapter (82572)

Intel PRO/1000 PT Dual Port Server Adapter (82571)

Intel PRO/1000 PT Quad Port Server Adapter (82571)

Intel PRO/1000 PT Server Adapter (82572)

Intel PRO/1000 T Desktop Adapter (82544)

Intel PRO/1000 T Server Adapter (82543)

Intel PRO/1000 XF Server Adapter (82544)

Intel PRO/1000 XT Server Adapter (82544)

[i386,pc98,amd64] The ep(4) driver supports Ethernet adapters based on the 3Com 3C5x9 Etherlink III Parallel Tasking chipset, including:

3Com 3C1 CF

3Com 3C509-TP, 3C509-BNC, 3C509-Combo, 3C509-TPO, 3C509-TPC ISA

3Com 3C509B-TP, 3C509B-BNC, 3C509B-Combo, 3C509B-TPO, 3C509B-TPC ISA

3Com 3C529, 3C529-TP MCA

3Com 3C562/3C563 PCMCIA

3Com 3C569B-J-TPO, 3C569B-J-COMBO CBUS

3Com 3C574, 3C574TX, 3C574-TX, 3CCFE574BT, 3CXFE574BT, 3C3FE574BT PCMCIA

3Com 3C579-TP, 3C579-BNC EISA

3Com 3C589, 3C589B, 3C589C, 3C589D, 3CXE589DT PCMCIA

3Com 3CCFEM556B, 3CCFEM556BI PCMCIA

3Com 3CXE589EC, 3CCE589EC, 3CXE589ET, 3CCE589ET PCMCIA

3Com Megahertz 3CCEM556, 3CXEM556, 3CCEM556B, 3CXEM556B, 3C3FEM556C PCMCIA

3Com OfficeConnect 3CXSH572BT, 3CCSH572BT PCMCIA

Farallon EtherWave and EtherMac PC Card (P/n 595/895 with BLUE arrow)

Agere ET1310 Gigabit Ethernet adapters (et(4) driver)

[i386,amd64] The ex(4) driver supports the following Ethernet adapters:

Intel EtherExpress Pro/10 ISA

Intel EtherExpress Pro/10+ ISA

Olicom OC2220 Ethernet PC Card

Olicom OC2232 Ethernet/Modem PC Card

Silicom Ethernet LAN PC Card

Silicom EtherSerial LAN PC Card

[i386,amd64] Controllers and cards supported by the fe(4) driver include:

Allied Telesis RE1000, RE1000Plus, ME1500 (110-pin)

CONTEC C-NET(98)P2, C-NET (9N)E (110-pin), C-NET(9N)C (ExtCard)

CONTEC C-NET(PC)C PC Card Ethernet

Eagle Tech NE200T

Eiger Labs EPX-10BT

Fujitsu FMV-J182, FMV-J182A

Fujitsu MB86960A, MB86965A

Fujitsu MBH10303, MBH10302 PC Card Ethernet

Fujitsu Towa LA501 Ethernet

HITACHI HT-4840-11 PC Card Ethernet

NextCom J Link NC5310

RATOC REX-5588, REX-9822, REX-4886, and REX-R280

RATOC REX-9880/9881/9882/9883

TDK LAC-98012, LAC-98013, LAC-98025, LAC-9N011 (110-pin)

TDK LAK-CD011, LAK-CD021, LAK-CD021A, LAK-CD021BX

Ungermann-Bass Access/PC N98C+(PC85152, PC85142), Access/NOTE N98(PC86132) (110-pin)

Adapters supported by the fxp(4) driver include:

Intel EtherExpress PRO/10

Intel InBusiness 10/100

Intel PRO/100B / EtherExpressPRO/100 B PCI Adapter

Intel PRO/100+ Management Adapter

Intel PRO/100 VE Desktop Adapter

Intel PRO/100 VM Network Connection

Intel PRO/100 M Desktop Adapter

Intel PRO/100 S Desktop, Server and Dual-Port Server Adapters

Contec C-NET(PI)-100TX (PC-98)

NEC PC-9821Ra20, Rv20, Xv13, Xv20 internal 100Base-TX (PC-98)

NEC PC-9821X-B06 (PC-98)

Many on-board network interfaces on Intel motherboards

Chips supported by the gem(4) driver include:

Apple GMAC

Sun ERI 10/100 Mbps Ethernet

Sun GEM Gigabit Ethernet

The following add-on cards are known to work with the gem(4) driver at this time:

Sun Gigabit Ethernet PCI 2.0/3.0 (GBE/P) (part no. 501-4373)

Sun Gigabit Ethernet SBus 2.0/3.0 (GBE/S) (part no. 501-4375)

The hme(4) driver supports the on-board Ethernet interfaces of many Sun UltraSPARC workstation and server models.

Cards supported by the hme(4) driver include:

Sun PCI SunSwift Adapter

Sun SBus SunSwift Adapter "( hme" and "SUNW,hme")

Sun PCI Sun100BaseT Adapter 2.0

Sun SBus Sun100BaseT 2.0

Sun PCI Quad FastEthernet Controller

Sun SBus Quad FastEthernet Controller

[i386] The e(4) driver provides supports the following 8 and 16bit ISA Ethernet cards that are based on the Intel i82586 chip:

3COM 3C507

AT&T EN100

AT&T Starlan 10

AT&T Starlan Fiber

Intel EtherExpress 16

RACAL Interlan NI5210

The igb(4) driver supports Gigabit Ethernet adapters based on the Intel 82575 and 82576 controller chips:

Intel Gigabit ET Dual Port Server Adapter (82576)

Intel Gigabit VT Quad Port Server Adapter (82575)

Intel Single, Dual and Quad Gigabit Ethernet Controller (82580)

Intel i210 and i211 Gigabit Ethernet Controller

Intel i350 and i354 Gigabit Ethernet Controller

The following devices are supported by the ipheth(4) driver:

Apple iPhone tethering (all models)

Apple iPad tethering (all models)

[i386,amd64] The ixgb(4) driver supports the following cards:

Intel PRO/10GbE LR Server Adapter

Intel PRO/10GbE SR Server Adapter

The ixgbe(4) driver supports the following cards:

Intel® 10 Gigabit XF SR/AF Dual Port Server Adapter

Intel® 10 Gigabit XF SR/LR Server Adapter

Intel® 82598EB 10 Gigabit AF Network Connection

Intel® 82598EB 10 Gigabit AT CX4 Network Connection

The ixl(4) driver supports these SFP+ Pluggable Optics:

Intel TRIPLE RATE 1G/10G/40G QSFP+ SR (bailed) E40GQSFPSR

Intel TRIPLE RATE 1G/10G/40G QSFP+ SR (bailed) E40GQSFPLR

The ixl(4) dr driver supports 10Gb and 1Gb Ethernet adapters with SR Modules:

Intel DUAL RATE 1G/10G SFP+ SR (bailed) FTLX8571D3BCV-IT

Intel DUAL RATE 1G/10G SFP+ SR (bailed) AFBR-703SDZ-IN2

The ixl(4) dr driver supports 10Gb and 1Gb Ethernet adapters with LR Modules:

Intel DUAL RATE 1G/10G SFP+ LR (bailed) FTLX1471D3BCV-IT

Intel DUAL RATE 1G/10G SFP+ LR (bailed) AFCT-701SDZ-IN2

Note that X710/XL710 Based SFP+ adapters also support all passive and active limiting direct attach cables that comply with SFF-8431 v4.1 and SFF-8472 v10.4 specifications.

The jme(4) device driver provides support for the following Ethernet controllers:

JMicron JMC250 PCI Express Gigabit Ethernet controller

JMicron JMC251 PCI Express Gigabit Ethernet with Card Read Host controller

JMicron JMC260 PCI Express Fast Ethernet controller

JMicron JMC261 PCI Express Gigabit Ethernet with Card Read Host controller

[i386,pc98,amd64,powerpc] The kue(4) driver supports Kawasaki LSI KL5KLUSB101B based USB Ethernet adapters including:

3Com 3c19250

3Com 3c460 HomeConnect Ethernet USB Adapter

ADS Technologies USB-10BT

AOX USB101

ATen UC10T

Abocom URE 450

Corega USB-T

D-Link DSB-650C

Entrega NET-USB-E45, NET-HUB-3U1E

I/O Data USB ETT

Kawasaki DU-H3E

LinkSys USB10T

Netgear EA101

Peracom USB Ethernet Adapter

Psion Gold Port USB Ethernet adapter

SMC 2102USB, 2104USB

[i386,amd64] Adapters supported by the lge(4) driver include:

SMC TigerCard 1000 (SMC9462SX)

D-Link DGE-500SX

The liquidio(4) driver supports the following cards:

LiquidIO II CN2350 210SV/225SV

LiquidIO II CN2360 210SV/225SV

The mlx4en(4) driver supports the following network adapters:

Mellanox ConnectX-2 (ETH)

Mellanox ConnectX-3 (ETH)

The mlx5en(4) driver supports 100Gb, 50Gb, 40Gb, 25Gb and 10Gb Ethernet adapters. ConnectX-4 supports:10/20/25/40/50/56/100Gb/s speeds. ConnectX-4 LX supports:10/25/40/50Gb/s speeds (and reduced power consumption) :

Mellanox MCX455A-ECAT

Mellanox MCX456A-ECAT

Mellanox MCX415A-CCAT

Mellanox MCX416A-CCAT

Mellanox MCX455A-FCAT

Mellanox MCX456A-FCAT

Mellanox MCX415A-BCAT

Mellanox MCX416A-BCAT

Mellanox MCX4131A-GCAT

Mellanox MCX4131A-BCAT

Mellanox MCX4121A-ACAT

Mellanox MCX4111A-ACAT

Mellanox MCX4121A-XCAT

Mellanox MCX4111A-XCAT

[i386,amd64] The msk(4) driver provides support for various NICs based on the Marvell/SysKonnect Yukon II based Gigabit Ethernet controller chips, including:

D-Link 550SX Gigabit Ethernet

D-Link 560SX Gigabit Ethernet

D-Link 560T Gigabit Ethernet

Marvell Yukon 88E8021CU Gigabit Ethernet

Marvell Yukon 88E8021 SX/LX Gigabit Ethernet

Marvell Yukon 88E8022CU Gigabit Ethernet

Marvell Yukon 88E8022 SX/LX Gigabit Ethernet

Marvell Yukon 88E8061CU Gigabit Ethernet

Marvell Yukon 88E8061 SX/LX Gigabit Ethernet

Marvell Yukon 88E8062CU Gigabit Ethernet

Marvell Yukon 88E8062 SX/LX Gigabit Ethernet

Marvell Yukon 88E8035 Fast Ethernet

Marvell Yukon 88E8036 Fast Ethernet

Marvell Yukon 88E8038 Fast Ethernet

Marvell Yukon 88E8039 Fast Ethernet

Marvell Yukon 88E8040 Fast Ethernet

Marvell Yukon 88E8040T Fast Ethernet

Marvell Yukon 88E8042 Fast Ethernet

Marvell Yukon 88E8048 Fast Ethernet

Marvell Yukon 88E8050 Gigabit Ethernet

Marvell Yukon 88E8052 Gigabit Ethernet

Marvell Yukon 88E8053 Gigabit Ethernet

Marvell Yukon 88E8055 Gigabit Ethernet

Marvell Yukon 88E8056 Gigabit Ethernet

Marvell Yukon 88E8057 Gigabit Ethernet

Marvell Yukon 88E8058 Gigabit Ethernet

Marvell Yukon 88E8059 Gigabit Ethernet

Marvell Yukon 88E8070 Gigabit Ethernet

Marvell Yukon 88E8071 Gigabit Ethernet

Marvell Yukon 88E8072 Gigabit Ethernet

Marvell Yukon 88E8075 Gigabit Ethernet

SysKonnect SK-9Sxx Gigabit Ethernet

SysKonnect SK-9Exx Gigabit Ethernet

[i386,amd64] The mxge(4) driver supports 10 Gigabit Ethernet adapters based on the Myricom LANai Z8E chips:

Myricom 10GBase-CX4 (10G-PCIE-8A-C, 10G-PCIE-8AL-C)

Myricom 10GBase-R (10G-PCIE-8A-R, 10G-PCIE-8AL-R)

Myricom 10G XAUI over ribbon fiber (10G-PCIE-8A-Q, 10G-PCIE-8AL-Q)

[i386] The my(4) driver provides support for various NICs based on the Myson chipset. Supported models include:

Myson MTD800 PCI Fast Ethernet chip

Myson MTD803 PCI Fast Ethernet chip

Myson MTD89X PCI Gigabit Ethernet chip

[i386,amd64] The nfe(4) driver supports the following NVIDIA MCP onboard adapters:

NVIDIA nForce MCP Networking Adapter

NVIDIA nForce MCP04 Networking Adapter

NVIDIA nForce 430 MCP12 Networking Adapter

NVIDIA nForce 430 MCP13 Networking Adapter

NVIDIA nForce MCP51 Networking Adapter

NVIDIA nForce MCP55 Networking Adapter

NVIDIA nForce MCP61 Networking Adapter

NVIDIA nForce MCP65 Networking Adapter

NVIDIA nForce MCP67 Networking Adapter

NVIDIA nForce MCP73 Networking Adapter

NVIDIA nForce MCP77 Networking Adapter

NVIDIA nForce MCP79 Networking Adapter

NVIDIA nForce2 MCP2 Networking Adapter

NVIDIA nForce2 400 MCP4 Networking Adapter

NVIDIA nForce2 400 MCP5 Networking Adapter

NVIDIA nForce3 MCP3 Networking Adapter

NVIDIA nForce3 250 MCP6 Networking Adapter

NVIDIA nForce3 MCP7 Networking Adapter

NVIDIA nForce4 CK804 MCP8 Networking Adapter

NVIDIA nForce4 CK804 MCP9 Networking Adapter

The nge(4) driver supports National Semiconductor DP83820 and DP83821 based Gigabit Ethernet adapters including:

Addtron AEG320T

Ark PC SOHO-GA2500T (32-bit PCI) and SOHO-GA2000T (64-bit PCI)

Asante FriendlyNet GigaNIX 1000TA and 1000TPC

D-Link DGE-500T

Linksys EG1032, revision 1

Netgear GA621

Netgear GA622T

SMC EZ Card 1000 (SMC9462TX)

Surecom Technology EP-320G-TX

Trendware TEG-PCITX (32-bit PCI) and TEG-PCITX2 (64-bit PCI)

[i386,amd64] The nxge(4) driver supports Neterion Xframe 10 Gigabit Ethernet adapters listed in http://www.neterion.com/how/pricing.html.

[i386,amd64] The oce(4) driver supports the following network adapters:

Emulex BladeEngine 2

Emulex BladeEngine 3

Emulex Lancer

[i386,amd64] The pcn(4) driver supports adapters and embedded controllers based on the AMD PCnet/FAST, PCnet/FAST+, PCnet/FAST III, PCnet/PRO and PCnet/Home Fast Ethernet chips:

AMD Am79C971 PCnet-FAST

AMD Am79C972 PCnet-FAST+

AMD Am79C973/Am79C975 PCnet-FAST III

AMD Am79C976 PCnet-PRO

AMD Am79C978 PCnet-Home

Allied-Telesis LA-PCI

The qlnxe(4) driver supports 25/40/100 Gigabit Ethernet & CNA Adapter based on the following chipsets:

QLogic 45000 series

QLogic 41000 series

[amd64] The qlxgb(4) driver supports 10 Gigabit Ethernet & CNA Adapter based on the following chipsets:

QLogic 3200 series

QLogic 8200 series

[amd64] The qlxgbe(4) driver supports 10 Gigabit Ethernet & CNA Adapter based on the following chipsets:

QLogic 8300 series

[amd64] The qlxge(4) driver supports 10 Gigabit Ethernet & CNA Adapter based on the following chipsets:

QLogic 8100 series

The re(4) driver supports RealTek RTL8139C+, RTL8169, RTL816xS, RTL811xS, RTL8168, RTL810xE, and RTL8111 based Fast Ethernet and Gigabit Ethernet adapters including:

Alloy Computer Products EtherGOLD 1439E 10/100 (8139C+)

Compaq Evo N1015v Integrated Ethernet (8139C+)

Corega CG-LAPCIGT Gigabit Ethernet (8169S)

D-Link DGE-528(T) Gigabit Ethernet (8169S)

Gigabyte 7N400 Pro2 Integrated Gigabit Ethernet (8110S)

LevelOne GNC-0105T (8169S)

LinkSys EG1032 (32-bit PCI)

PLANEX COMMUNICATIONS Inc. GN-1200TC (8169S)

TP-Link TG-3468 v2 Gigabit Ethernet (8168)

USRobotics USR997902 Gigabit Ethernet (8169S)

Xterasys XN-152 10/100/1000 NIC (8169)

Adapters supported by the rl(4) driver include:

Accton "Cheetah" EN1207D (MPX 5030/5038; RealTek 8139 clone)

Allied Telesyn AT2550

Allied Telesyn AT2500TX

Belkin F5D5000

BUFFALO (Melco INC.) LPC-CB-CLX (CardBus)

Compaq HNE-300

CompUSA no-name 10/100 PCI Ethernet NIC

Corega FEther CB-TXD

Corega FEtherII CB-TXD

D-Link DFE-520TX (rev. C1)

D-Link DFE-528TX

D-Link DFE-530TX+

D-Link DFE-538TX

D-Link DFE-690TXD

Edimax EP-4103DL CardBus

Encore ENL832-TX 10/100 M PCI

Farallon NetLINE 10/100 PCI

Genius GF100TXR

GigaFast Ethernet EE100-AXP

KTX-9130TX 10/100 Fast Ethernet

LevelOne FPC-0106TX

Longshine LCS-8038TX-R

NDC Communications NE100TX-E

Netronix Inc. EA-1210 NetEther 10/100

Nortel Networks 10/100BaseTX

OvisLink LEF-8129TX

OvisLink LEF-8139TX

Peppercon AG ROL-F

Planex FNW-3603-TX

Planex FNW-3800-TX

SMC EZ Card 10/100 PCI 1211-TX

SOHO (PRAGMATIC) UE-1211C

[i386,amd64] The rue(4) driver supports RealTek RTL8150 based USB Ethernet adapters including:

Buffalo (Melco Inc.) LUA-KTX

Green House GH-USB100B

LinkSys USB100M

Billionton 10/100 FastEthernet USBKR2

Adapters supported by the sf(4) driver include:

ANA-62011 64-bit single port 10/100baseTX adapter

ANA-62022 64-bit dual port 10/100baseTX adapter

ANA-62044 64-bit quad port 10/100baseTX adapter

ANA-69011 32-bit single port 10/100baseTX adapter

ANA-62020 64-bit single port 100baseFX adapter

The sfxge(4) driver supports all 10Gb Ethernet adapters based on Solarflare SFC9000 family controllers.

The sge[4] device driver provides support for the following Ethernet controllers:

SiS190 Fast Ethernet controller

SiS191 Fast/Gigabit Ethernet controller

The sis(4) driver supports Silicon Integrated Systems SiS 900 and SiS 7016 based Fast Ethernet adapters and embedded controllers, as well as Fast Ethernet adapters based on the National Semiconductor DP83815 (MacPhyter) and DP83816 chips. Supported adapters include:

@Nifty FNECHARD IFC USUP-TX

MELCO LGY-PCI-TXC

Netgear FA311-TX (DP83815)

Netgear FA312-TX (DP83815)

SiS 630, 635, and 735 motherboard chipsets

Soekris Engineering net45xx, net48xx, lan1621, and lan1641

Adapters supported by the sk(4) driver include:

3Com 3C940 single port, 1000baseT adapter

3Com 3C2000-T single port, 1000baseT adapter

Belkin F5D5005 single port, 1000baseT adapter

D-Link DGE-530T single port, 1000baseT adapter

Linksys (revision 2) single port, 1000baseT adapter

SK-9521 SK-NET GE-T single port, 1000baseT adapter

SK-9821 SK-NET GE-T single port, 1000baseT adapter

SK-9822 SK-NET GE-T dual port, 1000baseT adapter

SK-9841 SK-NET GE-LX single port, single mode fiber adapter

SK-9842 SK-NET GE-LX dual port, single mode fiber adapter

SK-9843 SK-NET GE-SX single port, multimode fiber adapter

SK-9844 SK-NET GE-SX dual port, multimode fiber adapter

SMC 9452TX single port, 1000baseT adapter

The following devices are supported by the smsc(4) driver:

SMSC LAN9500, LAN9500A, LAN9505, and LAN9505A based Ethernet adapters

SMSC LAN89530, LAN9530, and LAN9730 based Ethernet adapters

SMSC LAN951x Ethernet adapters with an integrated USB hub

[i386,amd64] The sn(4) driver supports SMC91Cxx based ISA and PCMCIA cards including:

3Com Megahertz X-Jack Ethernet PC Card XJ10BT, XJ10BC

3Com Megahertz XJEM and CCEM series: CCEM3288C, CCEM3288T, CCEM3336, CEM3336C, CCEM3336T, XJEM1144C, XJEM1144T, XJEM3288C, XJEM3288T, XJEM3336

Farallon EtherMac PC Card 595a

Motorola Mariner Ethernet/Modem PC Card

Ositech Seven of Diamonds Ethernet PC Card

Ositech Jack of Hearts Ethernet/Modem PC Card

Psion Gold Card Netglobal Ethernet PC Card

Psion Gold Card Netglobal 10/100 Fast Ethernet PC Card

Psion Gold Card Netglobal 56k+10Mb Ethernet PC Card

SMC EZEther PC Card (8020BT)

SMC EZEther PC Card (8020T)

The sn(4) driver supports the SMC 91C90, SMC 91C92, SMC 91C94, SMC 91C95, SMC 91C96, SMC91C100 and SMC 91C100FD chips from SMC.

The Farallon EtherWave and EtherMac cards came in two varieties. The ep(4) driver supports the 595 and 895 cards. These cards have a blue arrow on the front along with a 3Com logo. The Farallon 595a cards, which have a red arrow on the front, are also called EtherWave and EtherMac. They are supported by the sn(4) driver.

The snc(4) driver also includes support for the National Semiconductor NS46C46 as 64 * 16 bits Microwave Serial EEPROM.

The ste(4) driver supports Sundance Technologies ST201 based Fast Ethernet adapters and embedded controllers including:

D-Link DFE-530TXS

D-Link DFE-550TX

D-Link DFE-580TX

The stge(4) driver provides support for various NICs based on the Sundance/Tamarack TC9021 based Gigabit Ethernet controller chips, including:

Antares Microsystems Gigabit Ethernet

ASUS NX1101 Gigabit Ethernet

D-Link DL-4000 Gigabit Ethernet

IC Plus IP1000A Gigabit Ethernet

Sundance ST-2021 Gigabit Ethernet

Sundance ST-2023 Gigabit Ethernet

Sundance TC9021 Gigabit Ethernet

Tamarack TC9021 Gigabit Ethernet

[i386,pc98,amd64,sparc64] The ti(4) driver supports Gigabit Ethernet adapters based on the Alteon Tigon I and II chips. The ti(4) driver has been tested with the following adapters:

3Com 3c985-SX Gigabit Ethernet adapter (Tigon 1)

3Com 3c985B-SX Gigabit Ethernet adapter (Tigon 2)

Alteon AceNIC V Gigabit Ethernet adapter (1000baseSX)

Alteon AceNIC V Gigabit Ethernet adapter (1000baseT)

Digital EtherWORKS 1000SX PCI Gigabit adapter

Netgear GA620 Gigabit Ethernet adapter (1000baseSX)

Netgear GA620T Gigabit Ethernet adapter (1000baseT)

The following adapters should also be supported but have not yet been tested:

Asante GigaNIX1000T Gigabit Ethernet adapter

Asante PCI 1000BASE-SX Gigabit Ethernet adapter

Farallon PN9000SX Gigabit Ethernet adapter

NEC Gigabit Ethernet

Silicon Graphics PCI Gigabit Ethernet adapter

[i386,amd64] The tl(4) driver supports Texas Instruments ThunderLAN based Ethernet and Fast Ethernet adapters including a large number of Compaq PCI Ethernet adapters. Also supported are:

Olicom OC-2135/2138 10/100 TX UTP adapter

Olicom OC-2325/OC-2326 10/100 TX UTP adapter

Racore 8148 10baseT/100baseTX/100baseFX adapter

Racore 8165 10/100baseTX adapter

The tl(4) driver also supports the built-in Ethernet adapters of various Compaq Prosignia servers and Compaq Deskpro desktop machines including:

Compaq Netelligent 10

Compaq Netelligent 10 T PCI UTP/Coax

Compaq Netelligent 10/100

Compaq Netelligent 10/100 Dual-Port

Compaq Netelligent 10/100 Proliant

Compaq Netelligent 10/100 TX Embedded UTP

Compaq Netelligent 10/100 TX UTP

Compaq NetFlex 3P

Compaq NetFlex 3P Integrated

Compaq NetFlex 3P w/BNC

[amd64, i386] SMC 83c17x (EPIC)-based Ethernet NICs (tx(4) driver)

The txp(4) driver supports the following cards:

3Com 3CR990-TX-95

3Com 3CR990-TX-97

3Com 3cR990B-TXM

3Com 3CR990SVR95

3Com 3CR990SVR97

3Com 3cR990B-SRV

[i386,amd64] The udav(4) driver supports the following adapters:

Corega FEther USB-TXC

ShanTou ST268 USB NIC

The urndis(4) driver supports the functionality of many Android devices.

The vge(4) driver supports VIA Networking VT6120, VT6122, VT6130, and VT6132 based Gigabit Ethernet adapters including:

VIA Networking LAN-on-motherboard Gigabit Ethernet

ZyXEL GN650-T 64-bit PCI Gigabit Ethernet NIC (ZX1701)

ZyXEL GN670-T 32-bit PCI Gigabit Ethernet NIC (ZX1702)

The vr(4) driver supports VIA Technologies Rhine I, Rhine II, and Rhine III based Fast Ethernet adapters including:

AOpen/Acer ALN-320

D-Link DFE520-TX

D-Link DFE530-TX

Hawking Technologies PN102TX

Soekris Engineering net5501

The vte(4) device driver provides support for the following Ethernet controllers:

DM&P Vortex86 RDC R6040 Fast Ethernet controller

[i386,amd64] The vx(4) driver supports the following cards:

3Com 3c590 EtherLink III PCI

3Com 3c592 EtherLink III EISA

3Com 3c595 Fast EtherLink III PCI in 10 Mbps mode

3Com 3c597 Fast EtherLink III EISA in 10 Mbps mode

[i386,amd64] The vxge(4) driver supports Neterion X3100 10 Gigabit Ethernet adapters listed in http://www.neterion.com/.

[i386,amd64] The wb(4) driver supports Winbond W89C840F based Fast Ethernet adapters and embedded controllers including:

Trendware TE100-PCIE

[i386,amd64] The xe(4) driver supports the following cards:

Xircom CreditCard Ethernet (PS-CE2-10)

Xircom CreditCard Ethernet + Modem 28 (PS-CEM-28)

Xircom CreditCard Ethernet + Modem 33 (CEM33)

Xircom CreditCard 10/100 (CE3, CE3B)

Xircom CreditCard Ethernet 10/100 + Modem 56 (CEM56)

Xircom RealPort Ethernet 10 (RE10)

Xircom RealPort Ethernet 10/100 (RE100)

Xircom RealPort Ethernet 10/100 + Modem 56 (REM56, REM56G)

Accton Fast EtherCard-16 (EN2226)

Compaq Microcom CPQ550 Ethernet/Modem PC Card

Compaq Netelligent 10/100 PC Card (CPQ-10/100)

Intel EtherExpress Pro/100 PC Card Mobile Adapter 16 (Pro/100 M16A)

Intel EtherExpress Pro/100 LAN/Modem PC Card Adapter (Pro/100 M16B)

Other similar devices using the same hardware may also be supported.

The xl(4) driver supports the following hardware:

3Com 3c900-TPO

3Com 3c900-COMBO

3Com 3c905-TX

3Com 3c905-T4

3Com 3c900B-TPO

3Com 3c900B-TPC

3Com 3c900B-FL

3Com 3c900B-COMBO

3Com 3c905B-T4

3Com 3c905B-TX

3Com 3c905B-FX

3Com 3c905B-COMBO

3Com 3c905C-TX

3Com 3c980, 3c980B, and 3c980C server adapters

3Com 3cSOHO100-TX OfficeConnect adapters

3Com 3c450 HomeConnect adapters

3Com 3c555, 3c556 and 3c556B mini-PCI adapters

3Com 3C3SH573BT, 3C575TX, 3CCFE575BT, 3CXFE575BT, 3CCFE575CT, 3CXFE575CT, 3CCFEM656, 3CCFEM656B, and 3CCFEM656C, 3CXFEM656, 3CXFEM656B, and 3CXFEM656C CardBus adapters

3Com 3c905-TX, 3c905B-TX 3c905C-TX, 3c920B-EMB, and 3c920B-EMB-WNM embedded adapters

Both the 3C656 family of CardBus cards and the 3C556 family of MiniPCI cards have a built-in proprietary modem. Neither the xl(4) driver nor any other FreeBSD driver supports this modem.
net/aquantia-atlantic-kmod

Supports:

 * Aquantia AQtion 10Gbit Network Adapter
 * Aquantia AQtion 5Gbit Network Adapter
 * Aquantia AQtion 2.5Gbit Network Adapter



net/realtek-re-kmod

Supported devices:

* 2.5G Gigabit Ethernet
  - RTL8125 / RTL8125B(S)

* 10/100/1000M Gigabit Ethernet
  - RTL8111B / RTL8111C / RTL8111D / RTL8111E / RTL8111F / RTL8111G(S)
    RTL8111H(S) / RTL8118(A)(S) / RTL8119i / RTL8111L / RTL8111K
  - RTL8168B / RTL8168E / RTL8168H
  - RTL8111DP / RTL8111EP / RTL8111FP
  - RTL8411 / RTL8411B

* 10/100M Fast Ethernet
  - RTL8101E / RTL8102E / RTL8103E / RTL8105E / RTL8106E / RTL8107E
  - RTL8401 / RTL8402



net/intel-ixl-kmod

ixl driver supports all X710 and XL710-based 40-gigabit network connections.



net/intel-ix-kmod

The ix driver supports all 10-gigabit network connections based on
82599, 82598EB, X520, X540, and X550 series controllers. 
(there is also a driver in the base kernel for many of these)



net/intel-em-kmod

Intel gigabit network adapters.  Most of these are supported by the base kernel



MidnightBSD 2.1 kernel/module supported
The ae(4) driver supports Attansic/Atheros L2 PCIe FastEthernet controllers, and is known to support the following hardware:

ASUS EeePC 701

ASUS EeePC 900

Other hardware may or may not work with this driver.

The age(4) driver provides support for LOMs based on Attansic/Atheros L1 Gigabit Ethernet controller chips, including:

ASUS M2N8-VMX

ASUS M2V

ASUS M3A

ASUS P2-M2A590G

ASUS P5B-E

ASUS P5B-MX/WIFI-AP

ASUS P5B-VMSE

ASUS P5K

ASUS P5KC

ASUS P5KPL-C

ASUS P5KPL-VM

ASUS P5K-SE

ASUS P5K-V

ASUS P5L-MX

ASUS P5DL2-VM

ASUS P5L-VM 1394

ASUS G2S

The alc(4) device driver provides support for the following Ethernet controllers:

Atheros AR8131 PCI Express Gigabit Ethernet controller

Atheros AR8132 PCI Express Fast Ethernet controller

Atheros AR8151 v1.0 PCI Express Gigabit Ethernet controller

Atheros AR8151 v2.0 PCI Express Gigabit Ethernet controller

Atheros AR8152 v1.1 PCI Express Fast Ethernet controller

Atheros AR8152 v2.0 PCI Express Fast Ethernet controller

Atheros AR8161 PCI Express Gigabit Ethernet controller

Atheros AR8162 PCI Express Fast Ethernet controller

Atheros AR8171 PCI Express Gigabit Ethernet controller

Atheros AR8172 PCI Express Fast Ethernet controller

Killer E2200 Gigabit Ethernet controller

Killer E2400 Gigabit Ethernet controller

Killer E2500 Gigabit Ethernet controller

The ale(4) device driver provides support for the following Ethernet controllers:

Atheros AR8113 PCI Express Fast Ethernet controller

Atheros AR8114 PCI Express Fast Ethernet controller

Atheros AR8121 PCI Express Gigabit Ethernet controller

[i386,amd64] Adapters supported by the aue(4) driver include:

Abocom UFE1000, DSB650TX_NA

Accton USB320-EC, SpeedStream

ADMtek AN986, AN8511

Billionton USB100, USB100LP, USB100EL, USBE100

Corega Ether FEther USB-T, FEther USB-TX, FEther USB-TXS

D-Link DSB-650, DSB-650TX, DSB-650TX-PNA

Elecom LD-USBL/TX

Elsa Microlink USB2Ethernet

HP hn210e

I-O Data USB ETTX

Kingston KNU101TX

LinkSys USB10T adapters that contain the AN986 Pegasus chipset, USB10TA, USB10TX, USB100TX, USB100H1

MELCO LUA-TX, LUA2-TX

Netgear FA101

Planex UE-200TX

Sandberg USB to Network Link (model number 133-06)

Siemens Speedstream

SmartBridges smartNIC

SMC 2202USB

SOHOware NUB100

[i386,,amd64] The axe(4) driver supports ASIX Electronics AX88172/AX88178/AX88772/AX88772A/AX88772B/AX88760 based USB Ethernet adapters including:

AX88172:

AboCom UF200

Acer Communications EP1427X2

ASIX AX88172

ATen UC210T

Billionton SnapPort

Billionton USB2AR

Buffalo (Melco Inc.) LUA-U2-KTX

Corega USB2_TX

D-Link DUBE100

Goodway GWUSB2E

JVC MP_PRX1

LinkSys USB200M

Netgear FA120

Sitecom LN-029

System TALKS Inc. SGC-X2UL

AX88178:

ASIX AX88178

Belkin F5D5055

Logitec LAN-GTJ/U2A

Buffalo (Melco Inc.) LUA3-U2-AGT

Planex Communications GU1000T

Sitecom Europe LN-028

AX88772:

ASIX AX88772

Buffalo (Melco Inc.) LUA3-U2-ATX

D-Link DUBE100B1

Planex UE-200TX-G

Planex UE-200TX-G2

AX88772A:

ASIX AX88772A

Cisco-Linksys USB200Mv2

AX88772B:

ASIX AX88772B

Lenovo USB 2.0 Ethernet

AX88760:

ASIX AX88760

ASIX Electronics AX88178A/AX88179 USB Gigabit Ethernet adapters (axge(4) driver)

[i386,amd64] The bce(4) driver provides support for various NICs based on the QLogic NetXtreme II family of Gigabit Ethernet controllers, including the following:

QLogic NetXtreme II BCM5706 1000Base-SX

QLogic NetXtreme II BCM5706 1000Base-T

QLogic NetXtreme II BCM5708 1000Base-SX

QLogic NetXtreme II BCM5708 1000Base-T

QLogic NetXtreme II BCM5709 1000Base-SX

QLogic NetXtreme II BCM5709 1000Base-T

QLogic NetXtreme II BCM5716 1000Base-T

Dell PowerEdge 1950 integrated BCM5708 NIC

Dell PowerEdge 2950 integrated BCM5708 NIC

Dell PowerEdge R710 integrated BCM5709 NIC

HP NC370F Multifunction Gigabit Server Adapter

HP NC370T Multifunction Gigabit Server Adapter

HP NC370i Multifunction Gigabit Server Adapter

HP NC371i Multifunction Gigabit Server Adapter

HP NC373F PCIe Multifunc Giga Server Adapter

HP NC373T PCIe Multifunction Gig Server Adapter

HP NC373i Multifunction Gigabit Server Adapter

HP NC373m Multifunction Gigabit Server Adapter

HP NC374m PCIe Multifunction Adapter

HP NC380T PCIe DP Multifunc Gig Server Adapter

HP NC382T PCIe DP Multifunction Gigabit Server Adapter

HP NC382i DP Multifunction Gigabit Server Adapter

HP NC382m DP 1GbE Multifunction BL-c Adapter

[amd64, i386] Broadcom BCM4401 based Fast Ethernet adapters (bfe(4) driver)

[i386,amd64] The bge(4) driver provides support for various NICs based on the Broadcom BCM570x family of Gigabit Ethernet controller chips, including the following:

3Com 3c996-SX (1000baseSX)

3Com 3c996-T (10/100/1000baseTX)

Apple Thunderbolt Display (10/100/1000baseTX)

Apple Thunderbolt to Gigabit Ethernet Adapter (10/100/1000baseTX)

Dell PowerEdge 1750 integrated BCM5704C NIC (10/100/1000baseTX)

Dell PowerEdge 2550 integrated BCM5700 NIC (10/100/1000baseTX)

Dell PowerEdge 2650 integrated BCM5703 NIC (10/100/1000baseTX)

Dell PowerEdge R200 integrated BCM5750 NIC (10/100/1000baseTX)

Dell PowerEdge R300 integrated BCM5722 NIC (10/100/1000baseTX)

IBM x235 server integrated BCM5703x NIC (10/100/1000baseTX)

HP Compaq dc7600 integrated BCM5752 NIC (10/100/1000baseTX)

HP ProLiant NC7760 embedded Gigabit NIC (10/100/1000baseTX)

HP ProLiant NC7770 PCI-X Gigabit NIC (10/100/1000baseTX)

HP ProLiant NC7771 PCI-X Gigabit NIC (10/100/1000baseTX)

HP ProLiant NC7781 embedded PCI-X Gigabit NIC (10/100/1000baseTX)

Netgear GA302T (10/100/1000baseTX)

SysKonnect SK-9D21 (10/100/1000baseTX)

SysKonnect SK-9D41 (1000baseSX)

The bnxt(4) driver provides support for various NICs based on the Broadcom NetXtreme-C and NetXtreme-E families of Gigabit Ethernet controller chips, including the following:

Broadcom BCM57301 NetXtreme-C 10Gb Ethernet Controller

Broadcom BCM57302 NetXtreme-C 10Gb/25Gb Ethernet Controller

Broadcom BCM57304 NetXtreme-C 10Gb/25Gb/40Gb/50Gb Ethernet Controller

Broadcom BCM57304 NetXtreme-C Ethernet Virtual Function

Broadcom BCM57314 NetXtreme-C Ethernet Virtual Function

Broadcom BCM57402 NetXtreme-E 10Gb Ethernet Controller

Broadcom BCM57402 NetXtreme-E Ethernet Partition

Broadcom BCM57404 NetXtreme-E 10Gb/25Gb Ethernet Controller

Broadcom BCM57404 NetXtreme-E Ethernet Virtual Function

Broadcom BCM57404 NetXtreme-E Partition

Broadcom BCM57406 NetXtreme-E 10GBASE-T Ethernet Controller

Broadcom BCM57406 NetXtreme-E Partition

Broadcom BCM57407 NetXtreme-E 10GBase-T Ethernet Controller

Broadcom BCM57407 NetXtreme-E 25Gb Ethernet Controller

Broadcom BCM57407 NetXtreme-E Partition

Broadcom BCM57412 NetXtreme-E Partition

Broadcom BCM57414 NetXtreme-E Ethernet Virtual Function

Broadcom BCM57414 NetXtreme-E Partition

Broadcom BCM57416 NetXtreme-E Partition

Broadcom BCM57417 NetXtreme-E Ethernet Partition

Broadcom BCM57454 NetXtreme-E 10Gb/25Gb/40Gb/50Gb/100Gb Ethernet

[i386,amd64] The bxe(4) driver provides support for various NICs based on the QLogic NetXtreme II family of 10Gb Ethernet controller chips, including the following:

QLogic NetXtreme II BCM57710 10Gb

QLogic NetXtreme II BCM57711 10Gb

QLogic NetXtreme II BCM57711E 10Gb

QLogic NetXtreme II BCM57712 10Gb

QLogic NetXtreme II BCM57712- MF 10Gb

QLogic NetXtreme II BCM57800 10Gb

QLogic NetXtreme II BCM57800-MF 10Gb

QLogic NetXtreme II BCM57810 10Gb

QLogic NetXtreme II BCM57810-MF 10Gb

QLogic NetXtreme II BCM57840 10Gb / 20Gb

QLogic NetXtreme II BCM57840-MF 10Gb

The chips supported by the cas(4) driver are:

National Semiconductor DP83065 Saturn Gigabit Ethernet

Sun Cassini Gigabit Ethernet

Sun Cassini+ Gigabit Ethernet

The following add-on cards are known to work with the cas(4) driver at this time:

Sun GigaSwift Ethernet 1.0 MMF (Cassini Kuheen) (part no. 501-5524)

Sun GigaSwift Ethernet 1.0 UTP (Cassini) (part no. 501-5902)

Sun GigaSwift Ethernet UTP (GCS) (part no. 501-6719)

Sun Quad GigaSwift Ethernet UTP (QGE) (part no. 501-6522)

Sun Quad GigaSwift Ethernet PCI-X (QGE-X) (part no. 501-6738)

[i386,,amd64] The following devices are supported by the cdce(4) driver:

Prolific PL-2501 Host-to-Host Bridge Controller

Sharp Zaurus PDA

Terayon TJ-715 DOCSIS Cable Modem

[amd64, i386] Crystal Semiconductor CS89x0-based NICs (cs(4) driver)

[i386,amd64,powerpc] The cue(4) driver supports CATC USB-EL1210A based USB Ethernet adapters including:

Belkin F5U011/F5U111

CATC Netmate

CATC Netmate II

SmartBridges SmartLink

[i386,amd64] The cxgb(4) driver supports 10 Gigabit and 1 Gigabit Ethernet adapters based on the T3 and T3B chipset:

Chelsio 10GBase-CX4

Chelsio 10GBase-LR

Chelsio 10GBase-SR

The cxgbe(4) driver supports 100Gb and 25Gb Ethernet adapters based on the T6 ASIC:

Chelsio T6225-CR

Chelsio T6225-SO-CR

Chelsio T62100-LP-CR

Chelsio T62100-SO-CR

Chelsio T62100-CR

The cxgbe(4) driver supports 40Gb, 10Gb, and 1Gb Ethernet adapters based on the T5 ASIC:

Chelsio T580-CR

Chelsio T580-LP-CR

Chelsio T580-LP-SO-CR

Chelsio T560-CR

Chelsio T540-CR

Chelsio T540-LP-CR

Chelsio T522-CR

Chelsio T520-LL-CR

Chelsio T520-CR

Chelsio T520-SO

Chelsio T520-BT

Chelsio T504-BT

The cxgbe(4) driver supports 10Gb and 1Gb Ethernet adapters based on the T4 ASIC:

Chelsio T420-CR

Chelsio T422-CR

Chelsio T440-CR

Chelsio T420-BCH

Chelsio T440-BCH

Chelsio T440-CH

Chelsio T420-SO

Chelsio T420-CX

Chelsio T420-BT

Chelsio T404-BT

The cxgbev(4) driver supports Virtual Functions on 100Gb and 25Gb Ethernet adapters based on the T6 ASIC:

Chelsio T6225-CR

Chelsio T6225-SO-CR

Chelsio T62100-LP-CR

Chelsio T62100-SO-CR

Chelsio T62100-CR

The cxgbev(4) driver supports Virtual Functions on 40Gb, 10Gb and 1Gb Ethernet adapters based on the T5 ASIC:

Chelsio T580-CR

Chelsio T580-LP-CR

Chelsio T580-LP-SO-CR

Chelsio T560-CR

Chelsio T540-CR

Chelsio T540-LP-CR

Chelsio T522-CR

Chelsio T520-LL-CR

Chelsio T520-CR

Chelsio T520-SO

Chelsio T520-BT

Chelsio T504-BT

The cxgbev(4) driver supports Virtual Functions on 10Gb and 1Gb Ethernet adapters based on the T4 ASIC:

Chelsio T420-CR

Chelsio T422-CR

Chelsio T440-CR

Chelsio T420-BCH

Chelsio T440-BCH

Chelsio T440-CH

Chelsio T420-SO

Chelsio T420-CX

Chelsio T420-BT

Chelsio T404-BT

The dc(4) driver provides support for the following chipsets:

DEC/Intel 21143

ADMtek AL981 Comet, AN985 Centaur, ADM9511 Centaur II and ADM9513 Centaur II

ALi/ULi M5261 and M5263

ASIX Electronics AX88140A and AX88141

Conexant LANfinity RS7112 (miniPCI)

Davicom DM9009, DM9100, DM9102 and DM9102A

Lite-On 82c168 and 82c169 PNIC

Lite-On/Macronix 82c115 PNIC II

Macronix 98713, 98713A, 98715, 98715A, 98715AEC-C, 98725, 98727 and 98732

Xircom X3201 (cardbus only)

The following NICs are known to work with the dc(4) driver at this time:

3Com OfficeConnect 10/100B (ADMtek AN985 Centaur-P)

Abocom FE2500

Accton EN1217 (98715A)

Accton EN2242 MiniPCI

Adico AE310TX (98715A)

Alfa Inc GFC2204 (ASIX AX88140A)

Built in 10Mbps only Ethernet on Compaq Presario 7900 series desktops (21143, non-MII)

Built in Sun DMFE 10/100 Mbps Ethernet on Sun Netra X1 and Sun Fire V100 (DM9102A, MII)

Built in Ethernet on LinkSys EtherFast 10/100 Instant GigaDrive (DM9102, MII)

CNet Pro110B (ASIX AX88140A)

CNet Pro120A (98715A or 98713A) and CNet Pro120B (98715)

Compex RL100-TX (98713 or 98713A)

D-Link DFE-570TX (21143, MII, quad port)

Digital DE500-BA 10/100 (21143, non-MII)

ELECOM Laneed LD-CBL/TXA (ADMtek AN985)

Hawking CB102 CardBus

IBM EtherJet Cardbus Adapter

Intel PRO/100 Mobile Cardbus (versions that use the X3201 chipset)

Jaton XpressNet (Davicom DM9102)

Kingston KNE100TX (21143, MII)

Kingston KNE110TX (PNIC 82c169)

LinkSys LNE100TX (PNIC 82c168, 82c169)

LinkSys LNE100TX v2.0 (PNIC II 82c115)

LinkSys LNE100TX v4.0/4.1 (ADMtek AN985 Centaur-P)

Matrox FastNIC 10/100 (PNIC 82c168, 82c169)

Melco LGY-PCI-TXL

Microsoft MN-120 10/100 CardBus (ADMTek Centaur-C)

Microsoft MN-130 10/100 PCI (ADMTek Centaur-P)

NDC SOHOware SFA110A (98713A)

NDC SOHOware SFA110A Rev B4 (98715AEC-C)

NetGear FA310-TX Rev. D1, D2 or D3 (PNIC 82c169)

Netgear FA511

PlaneX FNW-3602-T (ADMtek AN985)

SMC EZ Card 10/100 1233A-TX (ADMtek AN985)

SVEC PN102-TX (98713)

Xircom Cardbus Realport

Xircom Cardbus Ethernet 10/100

Xircom Cardbus Ethernet II 10/100

[i386,amd64] Adapters supported by the de(4) driver include:

Adaptec ANA-6944/TX

Cogent EM100FX and EM440TX

Corega FastEther PCI-TX

D-Link DFE-500TX

DEC DE435, DEC DE450, and DEC DE500

ELECOM LD-PCI2T, LD-PCITS

I-O DATA LA2/T-PCI

SMC Etherpower 8432, 9332 and 9334

ZNYX ZX3xx

[i386] The ed(4) driver supports the following Ethernet NICs:

3Com 3c503 Etherlink II

AR-P500 Ethernet

Accton EN1644 (old model), EN1646 (old model), EN2203 (old model) (110pin) (flags 0xd00000)

Accton EN2212/EN2216/UE2216

Allied Telesis CentreCOM LA100-PCM_V2

Allied Telesis LA-98 (flags 0x000000) (PC-98)

Allied Telesis SIC-98, SIC-98NOTE (110pin), SIU-98 (flags 0x600000) (PC-98)

Allied Telesis SIU-98-D (flags 0x610000) (PC-98)

AmbiCom 10BaseT card (8002, 8002T, 8010 and 8610)

Bay Networks NETGEAR FA410TXC Fast Ethernet

Belkin F5D5020 PC Card Fast Ethernet

Billionton LM5LT-10B Ethernet/Modem PC Card

Billionton LNT-10TB, LNT-10TN Ethernet PC Card

Bromax iPort 10/100 Ethernet PC Card

Bromax iPort 10 Ethernet PC Card

Buffalo LPC2-CLT, LPC3-CLT, LPC3-CLX, LPC4-TX, LPC-CTX PC Card

Buffalo LPC-CF-CLT CF Card

CNet BC40 adapter

Compex Net-A adapter

Compex RL2000

Contec C-NET(98), RT-1007(98), C-NET(9N) (110pin) (flags 0xa00000) (PC-98)

Contec C-NET(98)E-A, C-NET(98)L-A, C-NET(98)P (flags 0x300000) (PC-98)

Corega Ether98-T (flags 0x000000) (PC-98)

Corega Ether PCC-T/EtherII PCC-T/FEther PCC-TXF/PCC-TXD PCC-T/Fether II TXD

Corega LAPCCTXD (TC5299J)

CyQ’ve ELA-010

DEC EtherWorks DE305

Danpex EN-6200P2

D-Link DE-298, DE-298P (flags 0x500000) (PC-98)

D-Link DE-660, DE-660+

D-Link IC-CARD/IC-CARD+ Ethernet

ELECOM LD-98P (flags 0x500000) (PC-98)

ELECOM LD-BDN, LD-NW801G (flags 0x200000) (PC-98)

ELECOM Laneed LD-CDL/TX, LD-CDF, LD-CDS, LD-10/100CD, LD-CDWA (DP83902A)

Hawking PN652TX PC Card (AX88790)

HP PC Lan+ 27247B and 27252A

IBM Creditcard Ethernet I/II

ICM AD-ET2-T, DT-ET-25, DT-ET-T5, IF-2766ET, IF-2771ET, NB-ET-T (110pin) (flags 0x500000) (PC-98)

I-O DATA LA/T-98, LA/T-98SB, LA2/T-98, ET/T-98 (flags 0x900000) (PC-98)

I-O DATA ET2/T-PCI

I-O DATA PCLATE

Kansai KLA-98C/T (flags 0x900000) (PC-98)

Kingston KNE-PC2, CIO10T, KNE-PCM/x Ethernet

KTI ET32P2 PCI

Linksys EC2T/PCMPC100/PCM100, PCMLM56

Linksys EtherFast 10/100 PC Card, Combo PCMCIA Ethernet Card (PCMPC100 V2)

Logitec LAN-98T (flags 0xb00000) (PC-98)

MACNICA Ethernet ME1 for JEIDA

MACNICA ME98 (flags 0x900000) (PC-98)

MACNICA NE2098 (flags 0x400000) (PC-98)

MELCO EGY-98 (flags 0x300000) (PC-98)

MELCO LGH-98, LGY-98, LGY-98-N (110pin), IND-SP, IND-SS (flags 0x400000) (PC-98)

MELCO LGY-PCI-TR

MELCO LPC-T/LPC2-T/LPC2-CLT/LPC2-TX/LPC3-TX/LPC3-CLX

NDC Ethernet Instant-Link

NEC PC-9801-77, PC-9801-78 (flags 0x910000) (PC-98)

NEC PC-9801-107, PC-9801-108 (flags 0x800000) (PC-98)

National Semiconductor InfoMover NE4100

NetGear FA-410TX

NetVin NV5000SC

Network Everywhere Ethernet 10BaseT PC Card

Networld 98X3 (flags 0xd00000) (PC-98)

Networld EC-98X, EP-98X (flags 0xd10000) (PC-98)

New Media LANSurfer 10+56 Ethernet/Modem

New Media LANSurfer

Novell NE1000/NE2000/NE2100

PLANEX ENW-8300-T

PLANEX EN-2298-C (flags 0x200000) (PC-98)

PLANEX EN-2298P-T, EN-2298-T (flags 0x500000) (PC-98)

PLANEX FNW-3600-T

Psion 10/100 LANGLOBAL Combine iT

RealTek 8019

RealTek 8029

Relia Combo-L/M-56k PC Card

SMC Elite 16 WD8013

SMC Elite Ultra

SMC EtherEZ98 (flags 0x000000) (PC-98)

SMC WD8003E/WD8003EBT/WD8003S/WD8003SBT/WD8003W/WD8013EBT/WD8013W and clones

SMC EZCard PC Card, 8040-TX, 8041-TX (AX88x90), 8041-TX V.2 (TC5299J)

Socket LP-E, ES-1000 Ethernet/Serial, LP-E CF, LP-FE CF

Surecom EtherPerfect EP-427

Surecom NE-34

TDK 3000/3400/5670 Fast Ethernet/Modem

TDK LAK-CD031, Grey Cell GCS2000 Ethernet Card

TDK DFL5610WS Ethernet/Modem PC Card

Telecom Device SuperSocket RE450T

Toshiba LANCT00A PC Card

VIA VT86C926

Winbond W89C940

Winbond W89C940F

C-Bus, ISA, PCI and PC Card devices are supported.

The ed(4) driver does not support the following Ethernet NICs:

Mitsubishi LAN Adapter B8895

The em(4) driver supports Gigabit Ethernet adapters based on the Intel 82540, 82541ER, 82541PI, 82542, 82543, 82544, 82545, 82546, 82546EB, 82546GB, 82547, 82571, 82572, 82573, and 82574 controller chips:

Intel PRO/1000 CT Network Connection (82547)

Intel PRO/1000 F Server Adapter (82543)

Intel PRO/1000 Gigabit Server Adapter (82542)

Intel PRO/1000 GT Desktop Adapter (82541PI)

Intel PRO/1000 MF Dual Port Server Adapter (82546)

Intel PRO/1000 MF Server Adapter (82545)

Intel PRO/1000 MF Server Adapter (LX) (82545)

Intel PRO/1000 MT Desktop Adapter (82540)

Intel PRO/1000 MT Desktop Adapter (82541)

Intel PRO/1000 MT Dual Port Server Adapter (82546)

Intel PRO/1000 MT Quad Port Server Adapter (82546EB)

Intel PRO/1000 MT Server Adapter (82545)

Intel PRO/1000 PF Dual Port Server Adapter (82571)

Intel PRO/1000 PF Quad Port Server Adapter (82571)

Intel PRO/1000 PF Server Adapter (82572)

Intel PRO/1000 PT Desktop Adapter (82572)

Intel PRO/1000 PT Dual Port Server Adapter (82571)

Intel PRO/1000 PT Quad Port Server Adapter (82571)

Intel PRO/1000 PT Server Adapter (82572)

Intel PRO/1000 T Desktop Adapter (82544)

Intel PRO/1000 T Server Adapter (82543)

Intel PRO/1000 XF Server Adapter (82544)

Intel PRO/1000 XT Server Adapter (82544)

[i386,pc98,amd64] The ep(4) driver supports Ethernet adapters based on the 3Com 3C5x9 Etherlink III Parallel Tasking chipset, including:

3Com 3C1 CF

3Com 3C509-TP, 3C509-BNC, 3C509-Combo, 3C509-TPO, 3C509-TPC ISA

3Com 3C509B-TP, 3C509B-BNC, 3C509B-Combo, 3C509B-TPO, 3C509B-TPC ISA

3Com 3C529, 3C529-TP MCA

3Com 3C562/3C563 PCMCIA

3Com 3C569B-J-TPO, 3C569B-J-COMBO CBUS

3Com 3C574, 3C574TX, 3C574-TX, 3CCFE574BT, 3CXFE574BT, 3C3FE574BT PCMCIA

3Com 3C579-TP, 3C579-BNC EISA

3Com 3C589, 3C589B, 3C589C, 3C589D, 3CXE589DT PCMCIA

3Com 3CCFEM556B, 3CCFEM556BI PCMCIA

3Com 3CXE589EC, 3CCE589EC, 3CXE589ET, 3CCE589ET PCMCIA

3Com Megahertz 3CCEM556, 3CXEM556, 3CCEM556B, 3CXEM556B, 3C3FEM556C PCMCIA

3Com OfficeConnect 3CXSH572BT, 3CCSH572BT PCMCIA

Farallon EtherWave and EtherMac PC Card (P/n 595/895 with BLUE arrow)

Agere ET1310 Gigabit Ethernet adapters (et(4) driver)

[i386,amd64] The ex(4) driver supports the following Ethernet adapters:

Intel EtherExpress Pro/10 ISA

Intel EtherExpress Pro/10+ ISA

Olicom OC2220 Ethernet PC Card

Olicom OC2232 Ethernet/Modem PC Card

Silicom Ethernet LAN PC Card

Silicom EtherSerial LAN PC Card

[i386,amd64] Controllers and cards supported by the fe(4) driver include:

Allied Telesis RE1000, RE1000Plus, ME1500 (110-pin)

CONTEC C-NET(98)P2, C-NET (9N)E (110-pin), C-NET(9N)C (ExtCard)

CONTEC C-NET(PC)C PC Card Ethernet

Eagle Tech NE200T

Eiger Labs EPX-10BT

Fujitsu FMV-J182, FMV-J182A

Fujitsu MB86960A, MB86965A

Fujitsu MBH10303, MBH10302 PC Card Ethernet

Fujitsu Towa LA501 Ethernet

HITACHI HT-4840-11 PC Card Ethernet

NextCom J Link NC5310

RATOC REX-5588, REX-9822, REX-4886, and REX-R280

RATOC REX-9880/9881/9882/9883

TDK LAC-98012, LAC-98013, LAC-98025, LAC-9N011 (110-pin)

TDK LAK-CD011, LAK-CD021, LAK-CD021A, LAK-CD021BX

Ungermann-Bass Access/PC N98C+(PC85152, PC85142), Access/NOTE N98(PC86132) (110-pin)

Adapters supported by the fxp(4) driver include:

Intel EtherExpress PRO/10

Intel InBusiness 10/100

Intel PRO/100B / EtherExpressPRO/100 B PCI Adapter

Intel PRO/100+ Management Adapter

Intel PRO/100 VE Desktop Adapter

Intel PRO/100 VM Network Connection

Intel PRO/100 M Desktop Adapter

Intel PRO/100 S Desktop, Server and Dual-Port Server Adapters

Contec C-NET(PI)-100TX (PC-98)

NEC PC-9821Ra20, Rv20, Xv13, Xv20 internal 100Base-TX (PC-98)

NEC PC-9821X-B06 (PC-98)

Many on-board network interfaces on Intel motherboards

Chips supported by the gem(4) driver include:

Apple GMAC

Sun ERI 10/100 Mbps Ethernet

Sun GEM Gigabit Ethernet

The following add-on cards are known to work with the gem(4) driver at this time:

Sun Gigabit Ethernet PCI 2.0/3.0 (GBE/P) (part no. 501-4373)

Sun Gigabit Ethernet SBus 2.0/3.0 (GBE/S) (part no. 501-4375)

The hme(4) driver supports the on-board Ethernet interfaces of many Sun UltraSPARC workstation and server models.

Cards supported by the hme(4) driver include:

Sun PCI SunSwift Adapter

Sun SBus SunSwift Adapter "( hme" and "SUNW,hme")

Sun PCI Sun100BaseT Adapter 2.0

Sun SBus Sun100BaseT 2.0

Sun PCI Quad FastEthernet Controller

Sun SBus Quad FastEthernet Controller

[i386] The e(4) driver provides supports the following 8 and 16bit ISA Ethernet cards that are based on the Intel i82586 chip:

3COM 3C507

AT&T EN100

AT&T Starlan 10

AT&T Starlan Fiber

Intel EtherExpress 16

RACAL Interlan NI5210

The igb(4) driver supports Gigabit Ethernet adapters based on the Intel 82575 and 82576 controller chips:

Intel Gigabit ET Dual Port Server Adapter (82576)

Intel Gigabit VT Quad Port Server Adapter (82575)

Intel Single, Dual and Quad Gigabit Ethernet Controller (82580)

Intel i210 and i211 Gigabit Ethernet Controller

Intel i350 and i354 Gigabit Ethernet Controller

The following devices are supported by the ipheth(4) driver:

Apple iPhone tethering (all models)

Apple iPad tethering (all models)

[i386,amd64] The ixgb(4) driver supports the following cards:

Intel PRO/10GbE LR Server Adapter

Intel PRO/10GbE SR Server Adapter

The ixgbe(4) driver supports the following cards:

Intel® 10 Gigabit XF SR/AF Dual Port Server Adapter

Intel® 10 Gigabit XF SR/LR Server Adapter

Intel® 82598EB 10 Gigabit AF Network Connection

Intel® 82598EB 10 Gigabit AT CX4 Network Connection

The ixl(4) driver supports these SFP+ Pluggable Optics:

Intel TRIPLE RATE 1G/10G/40G QSFP+ SR (bailed) E40GQSFPSR

Intel TRIPLE RATE 1G/10G/40G QSFP+ SR (bailed) E40GQSFPLR

The ixl(4) dr driver supports 10Gb and 1Gb Ethernet adapters with SR Modules:

Intel DUAL RATE 1G/10G SFP+ SR (bailed) FTLX8571D3BCV-IT

Intel DUAL RATE 1G/10G SFP+ SR (bailed) AFBR-703SDZ-IN2

The ixl(4) dr driver supports 10Gb and 1Gb Ethernet adapters with LR Modules:

Intel DUAL RATE 1G/10G SFP+ LR (bailed) FTLX1471D3BCV-IT

Intel DUAL RATE 1G/10G SFP+ LR (bailed) AFCT-701SDZ-IN2

Note that X710/XL710 Based SFP+ adapters also support all passive and active limiting direct attach cables that comply with SFF-8431 v4.1 and SFF-8472 v10.4 specifications.

The jme(4) device driver provides support for the following Ethernet controllers:

JMicron JMC250 PCI Express Gigabit Ethernet controller

JMicron JMC251 PCI Express Gigabit Ethernet with Card Read Host controller

JMicron JMC260 PCI Express Fast Ethernet controller

JMicron JMC261 PCI Express Gigabit Ethernet with Card Read Host controller

[i386,pc98,amd64,powerpc] The kue(4) driver supports Kawasaki LSI KL5KLUSB101B based USB Ethernet adapters including:

3Com 3c19250

3Com 3c460 HomeConnect Ethernet USB Adapter

ADS Technologies USB-10BT

AOX USB101

ATen UC10T

Abocom URE 450

Corega USB-T

D-Link DSB-650C

Entrega NET-USB-E45, NET-HUB-3U1E

I/O Data USB ETT

Kawasaki DU-H3E

LinkSys USB10T

Netgear EA101

Peracom USB Ethernet Adapter

Psion Gold Port USB Ethernet adapter

SMC 2102USB, 2104USB

[i386,amd64] Adapters supported by the lge(4) driver include:

SMC TigerCard 1000 (SMC9462SX)

D-Link DGE-500SX

The liquidio(4) driver supports the following cards:

LiquidIO II CN2350 210SV/225SV

LiquidIO II CN2360 210SV/225SV

The mlx4en(4) driver supports the following network adapters:

Mellanox ConnectX-2 (ETH)

Mellanox ConnectX-3 (ETH)

The mlx5en(4) driver supports 100Gb, 50Gb, 40Gb, 25Gb and 10Gb Ethernet adapters. ConnectX-4 supports:10/20/25/40/50/56/100Gb/s speeds. ConnectX-4 LX supports:10/25/40/50Gb/s speeds (and reduced power consumption) :

Mellanox MCX455A-ECAT

Mellanox MCX456A-ECAT

Mellanox MCX415A-CCAT

Mellanox MCX416A-CCAT

Mellanox MCX455A-FCAT

Mellanox MCX456A-FCAT

Mellanox MCX415A-BCAT

Mellanox MCX416A-BCAT

Mellanox MCX4131A-GCAT

Mellanox MCX4131A-BCAT

Mellanox MCX4121A-ACAT

Mellanox MCX4111A-ACAT

Mellanox MCX4121A-XCAT

Mellanox MCX4111A-XCAT

[i386,amd64] The msk(4) driver provides support for various NICs based on the Marvell/SysKonnect Yukon II based Gigabit Ethernet controller chips, including:

D-Link 550SX Gigabit Ethernet

D-Link 560SX Gigabit Ethernet

D-Link 560T Gigabit Ethernet

Marvell Yukon 88E8021CU Gigabit Ethernet

Marvell Yukon 88E8021 SX/LX Gigabit Ethernet

Marvell Yukon 88E8022CU Gigabit Ethernet

Marvell Yukon 88E8022 SX/LX Gigabit Ethernet

Marvell Yukon 88E8061CU Gigabit Ethernet

Marvell Yukon 88E8061 SX/LX Gigabit Ethernet

Marvell Yukon 88E8062CU Gigabit Ethernet

Marvell Yukon 88E8062 SX/LX Gigabit Ethernet

Marvell Yukon 88E8035 Fast Ethernet

Marvell Yukon 88E8036 Fast Ethernet

Marvell Yukon 88E8038 Fast Ethernet

Marvell Yukon 88E8039 Fast Ethernet

Marvell Yukon 88E8040 Fast Ethernet

Marvell Yukon 88E8040T Fast Ethernet

Marvell Yukon 88E8042 Fast Ethernet

Marvell Yukon 88E8048 Fast Ethernet

Marvell Yukon 88E8050 Gigabit Ethernet

Marvell Yukon 88E8052 Gigabit Ethernet

Marvell Yukon 88E8053 Gigabit Ethernet

Marvell Yukon 88E8055 Gigabit Ethernet

Marvell Yukon 88E8056 Gigabit Ethernet

Marvell Yukon 88E8057 Gigabit Ethernet

Marvell Yukon 88E8058 Gigabit Ethernet

Marvell Yukon 88E8059 Gigabit Ethernet

Marvell Yukon 88E8070 Gigabit Ethernet

Marvell Yukon 88E8071 Gigabit Ethernet

Marvell Yukon 88E8072 Gigabit Ethernet

Marvell Yukon 88E8075 Gigabit Ethernet

SysKonnect SK-9Sxx Gigabit Ethernet

SysKonnect SK-9Exx Gigabit Ethernet

[i386,amd64] The mxge(4) driver supports 10 Gigabit Ethernet adapters based on the Myricom LANai Z8E chips:

Myricom 10GBase-CX4 (10G-PCIE-8A-C, 10G-PCIE-8AL-C)

Myricom 10GBase-R (10G-PCIE-8A-R, 10G-PCIE-8AL-R)

Myricom 10G XAUI over ribbon fiber (10G-PCIE-8A-Q, 10G-PCIE-8AL-Q)

[i386] The my(4) driver provides support for various NICs based on the Myson chipset. Supported models include:

Myson MTD800 PCI Fast Ethernet chip

Myson MTD803 PCI Fast Ethernet chip

Myson MTD89X PCI Gigabit Ethernet chip

[i386,amd64] The nfe(4) driver supports the following NVIDIA MCP onboard adapters:

NVIDIA nForce MCP Networking Adapter

NVIDIA nForce MCP04 Networking Adapter

NVIDIA nForce 430 MCP12 Networking Adapter

NVIDIA nForce 430 MCP13 Networking Adapter

NVIDIA nForce MCP51 Networking Adapter

NVIDIA nForce MCP55 Networking Adapter

NVIDIA nForce MCP61 Networking Adapter

NVIDIA nForce MCP65 Networking Adapter

NVIDIA nForce MCP67 Networking Adapter

NVIDIA nForce MCP73 Networking Adapter

NVIDIA nForce MCP77 Networking Adapter

NVIDIA nForce MCP79 Networking Adapter

NVIDIA nForce2 MCP2 Networking Adapter

NVIDIA nForce2 400 MCP4 Networking Adapter

NVIDIA nForce2 400 MCP5 Networking Adapter

NVIDIA nForce3 MCP3 Networking Adapter

NVIDIA nForce3 250 MCP6 Networking Adapter

NVIDIA nForce3 MCP7 Networking Adapter

NVIDIA nForce4 CK804 MCP8 Networking Adapter

NVIDIA nForce4 CK804 MCP9 Networking Adapter

The nge(4) driver supports National Semiconductor DP83820 and DP83821 based Gigabit Ethernet adapters including:

Addtron AEG320T

Ark PC SOHO-GA2500T (32-bit PCI) and SOHO-GA2000T (64-bit PCI)

Asante FriendlyNet GigaNIX 1000TA and 1000TPC

D-Link DGE-500T

Linksys EG1032, revision 1

Netgear GA621

Netgear GA622T

SMC EZ Card 1000 (SMC9462TX)

Surecom Technology EP-320G-TX

Trendware TEG-PCITX (32-bit PCI) and TEG-PCITX2 (64-bit PCI)

[i386,amd64] The nxge(4) driver supports Neterion Xframe 10 Gigabit Ethernet adapters listed in http://www.neterion.com/how/pricing.html.

[i386,amd64] The oce(4) driver supports the following network adapters:

Emulex BladeEngine 2

Emulex BladeEngine 3

Emulex Lancer

[i386,amd64] The pcn(4) driver supports adapters and embedded controllers based on the AMD PCnet/FAST, PCnet/FAST+, PCnet/FAST III, PCnet/PRO and PCnet/Home Fast Ethernet chips:

AMD Am79C971 PCnet-FAST

AMD Am79C972 PCnet-FAST+

AMD Am79C973/Am79C975 PCnet-FAST III

AMD Am79C976 PCnet-PRO

AMD Am79C978 PCnet-Home

Allied-Telesis LA-PCI

The qlnxe(4) driver supports 25/40/100 Gigabit Ethernet & CNA Adapter based on the following chipsets:

QLogic 45000 series

QLogic 41000 series

[amd64] The qlxgb(4) driver supports 10 Gigabit Ethernet & CNA Adapter based on the following chipsets:

QLogic 3200 series

QLogic 8200 series

[amd64] The qlxgbe(4) driver supports 10 Gigabit Ethernet & CNA Adapter based on the following chipsets:

QLogic 8300 series

[amd64] The qlxge(4) driver supports 10 Gigabit Ethernet & CNA Adapter based on the following chipsets:

QLogic 8100 series

The re(4) driver supports RealTek RTL8139C+, RTL8169, RTL816xS, RTL811xS, RTL8168, RTL810xE, and RTL8111 based Fast Ethernet and Gigabit Ethernet adapters including:

Alloy Computer Products EtherGOLD 1439E 10/100 (8139C+)

Compaq Evo N1015v Integrated Ethernet (8139C+)

Corega CG-LAPCIGT Gigabit Ethernet (8169S)

D-Link DGE-528(T) Gigabit Ethernet (8169S)

Gigabyte 7N400 Pro2 Integrated Gigabit Ethernet (8110S)

LevelOne GNC-0105T (8169S)

LinkSys EG1032 (32-bit PCI)

PLANEX COMMUNICATIONS Inc. GN-1200TC (8169S)

TP-Link TG-3468 v2 Gigabit Ethernet (8168)

USRobotics USR997902 Gigabit Ethernet (8169S)

Xterasys XN-152 10/100/1000 NIC (8169)

Adapters supported by the rl(4) driver include:

Accton "Cheetah" EN1207D (MPX 5030/5038; RealTek 8139 clone)

Allied Telesyn AT2550

Allied Telesyn AT2500TX

Belkin F5D5000

BUFFALO (Melco INC.) LPC-CB-CLX (CardBus)

Compaq HNE-300

CompUSA no-name 10/100 PCI Ethernet NIC

Corega FEther CB-TXD

Corega FEtherII CB-TXD

D-Link DFE-520TX (rev. C1)

D-Link DFE-528TX

D-Link DFE-530TX+

D-Link DFE-538TX

D-Link DFE-690TXD

Edimax EP-4103DL CardBus

Encore ENL832-TX 10/100 M PCI

Farallon NetLINE 10/100 PCI

Genius GF100TXR

GigaFast Ethernet EE100-AXP

KTX-9130TX 10/100 Fast Ethernet

LevelOne FPC-0106TX

Longshine LCS-8038TX-R

NDC Communications NE100TX-E

Netronix Inc. EA-1210 NetEther 10/100

Nortel Networks 10/100BaseTX

OvisLink LEF-8129TX

OvisLink LEF-8139TX

Peppercon AG ROL-F

Planex FNW-3603-TX

Planex FNW-3800-TX

SMC EZ Card 10/100 PCI 1211-TX

SOHO (PRAGMATIC) UE-1211C

[i386,amd64] The rue(4) driver supports RealTek RTL8150 based USB Ethernet adapters including:

Buffalo (Melco Inc.) LUA-KTX

Green House GH-USB100B

LinkSys USB100M

Billionton 10/100 FastEthernet USBKR2

Adapters supported by the sf(4) driver include:

ANA-62011 64-bit single port 10/100baseTX adapter

ANA-62022 64-bit dual port 10/100baseTX adapter

ANA-62044 64-bit quad port 10/100baseTX adapter

ANA-69011 32-bit single port 10/100baseTX adapter

ANA-62020 64-bit single port 100baseFX adapter

The sfxge(4) driver supports all 10Gb Ethernet adapters based on Solarflare SFC9000 family controllers.

The sge[4] device driver provides support for the following Ethernet controllers:

SiS190 Fast Ethernet controller

SiS191 Fast/Gigabit Ethernet controller

The sis(4) driver supports Silicon Integrated Systems SiS 900 and SiS 7016 based Fast Ethernet adapters and embedded controllers, as well as Fast Ethernet adapters based on the National Semiconductor DP83815 (MacPhyter) and DP83816 chips. Supported adapters include:

@Nifty FNECHARD IFC USUP-TX

MELCO LGY-PCI-TXC

Netgear FA311-TX (DP83815)

Netgear FA312-TX (DP83815)

SiS 630, 635, and 735 motherboard chipsets

Soekris Engineering net45xx, net48xx, lan1621, and lan1641

Adapters supported by the sk(4) driver include:

3Com 3C940 single port, 1000baseT adapter

3Com 3C2000-T single port, 1000baseT adapter

Belkin F5D5005 single port, 1000baseT adapter

D-Link DGE-530T single port, 1000baseT adapter

Linksys (revision 2) single port, 1000baseT adapter

SK-9521 SK-NET GE-T single port, 1000baseT adapter

SK-9821 SK-NET GE-T single port, 1000baseT adapter

SK-9822 SK-NET GE-T dual port, 1000baseT adapter

SK-9841 SK-NET GE-LX single port, single mode fiber adapter

SK-9842 SK-NET GE-LX dual port, single mode fiber adapter

SK-9843 SK-NET GE-SX single port, multimode fiber adapter

SK-9844 SK-NET GE-SX dual port, multimode fiber adapter

SMC 9452TX single port, 1000baseT adapter

The following devices are supported by the smsc(4) driver:

SMSC LAN9500, LAN9500A, LAN9505, and LAN9505A based Ethernet adapters

SMSC LAN89530, LAN9530, and LAN9730 based Ethernet adapters

SMSC LAN951x Ethernet adapters with an integrated USB hub

[i386,amd64] The sn(4) driver supports SMC91Cxx based ISA and PCMCIA cards including:

3Com Megahertz X-Jack Ethernet PC Card XJ10BT, XJ10BC

3Com Megahertz XJEM and CCEM series: CCEM3288C, CCEM3288T, CCEM3336, CEM3336C, CCEM3336T, XJEM1144C, XJEM1144T, XJEM3288C, XJEM3288T, XJEM3336

Farallon EtherMac PC Card 595a

Motorola Mariner Ethernet/Modem PC Card

Ositech Seven of Diamonds Ethernet PC Card

Ositech Jack of Hearts Ethernet/Modem PC Card

Psion Gold Card Netglobal Ethernet PC Card

Psion Gold Card Netglobal 10/100 Fast Ethernet PC Card

Psion Gold Card Netglobal 56k+10Mb Ethernet PC Card

SMC EZEther PC Card (8020BT)

SMC EZEther PC Card (8020T)

The sn(4) driver supports the SMC 91C90, SMC 91C92, SMC 91C94, SMC 91C95, SMC 91C96, SMC91C100 and SMC 91C100FD chips from SMC.

The Farallon EtherWave and EtherMac cards came in two varieties. The ep(4) driver supports the 595 and 895 cards. These cards have a blue arrow on the front along with a 3Com logo. The Farallon 595a cards, which have a red arrow on the front, are also called EtherWave and EtherMac. They are supported by the sn(4) driver.

The snc(4) driver also includes support for the National Semiconductor NS46C46 as 64 * 16 bits Microwave Serial EEPROM.

The ste(4) driver supports Sundance Technologies ST201 based Fast Ethernet adapters and embedded controllers including:

D-Link DFE-530TXS

D-Link DFE-550TX

D-Link DFE-580TX

The stge(4) driver provides support for various NICs based on the Sundance/Tamarack TC9021 based Gigabit Ethernet controller chips, including:

Antares Microsystems Gigabit Ethernet

ASUS NX1101 Gigabit Ethernet

D-Link DL-4000 Gigabit Ethernet

IC Plus IP1000A Gigabit Ethernet

Sundance ST-2021 Gigabit Ethernet

Sundance ST-2023 Gigabit Ethernet

Sundance TC9021 Gigabit Ethernet

Tamarack TC9021 Gigabit Ethernet

[i386,pc98,amd64,sparc64] The ti(4) driver supports Gigabit Ethernet adapters based on the Alteon Tigon I and II chips. The ti(4) driver has been tested with the following adapters:

3Com 3c985-SX Gigabit Ethernet adapter (Tigon 1)

3Com 3c985B-SX Gigabit Ethernet adapter (Tigon 2)

Alteon AceNIC V Gigabit Ethernet adapter (1000baseSX)

Alteon AceNIC V Gigabit Ethernet adapter (1000baseT)

Digital EtherWORKS 1000SX PCI Gigabit adapter

Netgear GA620 Gigabit Ethernet adapter (1000baseSX)

Netgear GA620T Gigabit Ethernet adapter (1000baseT)

The following adapters should also be supported but have not yet been tested:

Asante GigaNIX1000T Gigabit Ethernet adapter

Asante PCI 1000BASE-SX Gigabit Ethernet adapter

Farallon PN9000SX Gigabit Ethernet adapter

NEC Gigabit Ethernet

Silicon Graphics PCI Gigabit Ethernet adapter

[i386,amd64] The tl(4) driver supports Texas Instruments ThunderLAN based Ethernet and Fast Ethernet adapters including a large number of Compaq PCI Ethernet adapters. Also supported are:

Olicom OC-2135/2138 10/100 TX UTP adapter

Olicom OC-2325/OC-2326 10/100 TX UTP adapter

Racore 8148 10baseT/100baseTX/100baseFX adapter

Racore 8165 10/100baseTX adapter

The tl(4) driver also supports the built-in Ethernet adapters of various Compaq Prosignia servers and Compaq Deskpro desktop machines including:

Compaq Netelligent 10

Compaq Netelligent 10 T PCI UTP/Coax

Compaq Netelligent 10/100

Compaq Netelligent 10/100 Dual-Port

Compaq Netelligent 10/100 Proliant

Compaq Netelligent 10/100 TX Embedded UTP

Compaq Netelligent 10/100 TX UTP

Compaq NetFlex 3P

Compaq NetFlex 3P Integrated

Compaq NetFlex 3P w/BNC

[amd64, i386] SMC 83c17x (EPIC)-based Ethernet NICs (tx(4) driver)

The txp(4) driver supports the following cards:

3Com 3CR990-TX-95

3Com 3CR990-TX-97

3Com 3cR990B-TXM

3Com 3CR990SVR95

3Com 3CR990SVR97

3Com 3cR990B-SRV

[i386,amd64] The udav(4) driver supports the following adapters:

Corega FEther USB-TXC

ShanTou ST268 USB NIC

The urndis(4) driver supports the functionality of many Android devices.

The vge(4) driver supports VIA Networking VT6120, VT6122, VT6130, and VT6132 based Gigabit Ethernet adapters including:

VIA Networking LAN-on-motherboard Gigabit Ethernet

ZyXEL GN650-T 64-bit PCI Gigabit Ethernet NIC (ZX1701)

ZyXEL GN670-T 32-bit PCI Gigabit Ethernet NIC (ZX1702)

The vr(4) driver supports VIA Technologies Rhine I, Rhine II, and Rhine III based Fast Ethernet adapters including:

AOpen/Acer ALN-320

D-Link DFE520-TX

D-Link DFE530-TX

Hawking Technologies PN102TX

Soekris Engineering net5501

The vte(4) device driver provides support for the following Ethernet controllers:

DM&P Vortex86 RDC R6040 Fast Ethernet controller

[i386,amd64] The vx(4) driver supports the following cards:

3Com 3c590 EtherLink III PCI

3Com 3c592 EtherLink III EISA

3Com 3c595 Fast EtherLink III PCI in 10 Mbps mode

3Com 3c597 Fast EtherLink III EISA in 10 Mbps mode

[i386,amd64] The vxge(4) driver supports Neterion X3100 10 Gigabit Ethernet adapters listed in http://www.neterion.com/.

[i386,amd64] The wb(4) driver supports Winbond W89C840F based Fast Ethernet adapters and embedded controllers including:

Trendware TE100-PCIE

[i386,amd64] The xe(4) driver supports the following cards:

Xircom CreditCard Ethernet (PS-CE2-10)

Xircom CreditCard Ethernet + Modem 28 (PS-CEM-28)

Xircom CreditCard Ethernet + Modem 33 (CEM33)

Xircom CreditCard 10/100 (CE3, CE3B)

Xircom CreditCard Ethernet 10/100 + Modem 56 (CEM56)

Xircom RealPort Ethernet 10 (RE10)

Xircom RealPort Ethernet 10/100 (RE100)

Xircom RealPort Ethernet 10/100 + Modem 56 (REM56, REM56G)

Accton Fast EtherCard-16 (EN2226)

Compaq Microcom CPQ550 Ethernet/Modem PC Card

Compaq Netelligent 10/100 PC Card (CPQ-10/100)

Intel EtherExpress Pro/100 PC Card Mobile Adapter 16 (Pro/100 M16A)

Intel EtherExpress Pro/100 LAN/Modem PC Card Adapter (Pro/100 M16B)

Other similar devices using the same hardware may also be supported.

The xl(4) driver supports the following hardware:

3Com 3c900-TPO

3Com 3c900-COMBO

3Com 3c905-TX

3Com 3c905-T4

3Com 3c900B-TPO

3Com 3c900B-TPC

3Com 3c900B-FL

3Com 3c900B-COMBO

3Com 3c905B-T4

3Com 3c905B-TX

3Com 3c905B-FX

3Com 3c905B-COMBO

3Com 3c905C-TX

3Com 3c980, 3c980B, and 3c980C server adapters

3Com 3cSOHO100-TX OfficeConnect adapters

3Com 3c450 HomeConnect adapters

3Com 3c555, 3c556 and 3c556B mini-PCI adapters

3Com 3C3SH573BT, 3C575TX, 3CCFE575BT, 3CXFE575BT, 3CCFE575CT, 3CXFE575CT, 3CCFEM656, 3CCFEM656B, and 3CCFEM656C, 3CXFEM656, 3CXFEM656B, and 3CXFEM656C CardBus adapters

3Com 3c905-TX, 3c905B-TX 3c905C-TX, 3c920B-EMB, and 3c920B-EMB-WNM embedded adapters

Both the 3C656 family of CardBus cards and the 3C556 family of MiniPCI cards have a built-in proprietary modem. Neither the xl(4) driver nor any other FreeBSD driver supports this modem.
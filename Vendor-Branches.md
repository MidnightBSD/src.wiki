Initial import of MidnightBSD into git had some issues with vendor branches. All vendor-crypto and some vendor branches didn't come in quite right. 

Many got imported as vendor/name/dist

This page keeps track of what is in a vendor branch, what's been switched back to vendor branches in git, etc. 

For instructions on managing vendor branches in git, look at the git page


software | vendor branch | current version | migrated | first os release in use | needs updating | comments
-- | -- | -- | -- | -- | -- | --
atf | vendor/atf/dist | 0.22 + fixes | Y | 4.0 | N |
bc | vendor/bc | 7.0.3 | Y | 4.0 | Y | 
bearssl | vendor/bearssl | 20230220 | Y | 4.0 | N | 
bmake | vendor/NetBSD/bmake | 20220208 | Y| 4.0 | Y |
capsicum-test | vendor/google/capsicum-test | eab7a83b05becf64439b4b256b3d756b353fbbbb | Y | 4.0 | N |
dialog | vendor/dialog/dist | 1.3 2021 | Y| 4.0 | N | also known as libdialog
expat | vendor/expat/dist | 2.6.0 | Y | 3.0 | Y | updated to 2.6 in 3.2 current
file | vendor/file/dist | 2.43 | Y | 3.1 | N
jemalloc | vendor/jemalloc/dist | 5.2.1 | Y | 4 current | N | 
kyua | vendor/kyua | | Y | 4.0 | N
less | vendor/less/dist | 551 | Y | 3.1, 3.0 | Y
ldns | vendor/ldns/dist | | N | |
libarchive | vendor/libarchive/dist | 3.7.2 | Y | 3.2 | N
libcbor | vendor/libcbor | 0.11.0 | Y | 4.0 | N |
libevent| vendor/libevent | 2.1.12 | Y | 3.2 | N |  
libfido2 | vendor/libfido2 | 1.14.0 | Y | 4.0 | N
libxo | vendor/Juniper/libxo | 1.6.0 | Y | | N
llvm | vendor/llvm/dist | 13.0.0 in current | Y | 3.0 | Y
lutok | vendor/lutok | 0.4 | Y | 4.0 |
mDNSResponder | vendor/apple/mDNSResponder | 1096.40.7 | Y | 3.1 | Y
mandoc | vendor/mandoc/dist | 1.14.3 | N | | Y |
mport | vendor/mport | 2.6.4 | Y | 3.0 | N
ncurses | vendor/ncurses/dist | 6.2 | Y | 3.0 | Y
nvi |vendor/nvi | 2.2.1 | Y | 3.2 current |N|
openssl | vendor/openssl | 1.1.1u | Y | 3.0 | Y | 1.1.1t in 3.0
openssh | vendor/openssh | 9.7p1 | Y | 2.2 stable | Y | 3.0 on 8.8p1, 3.2 on 9.3p1, current on 9.7p1
openbsm | vendor/openbsm/dist | 1.2 alpha5 | Y | 3.0 | N
perl | vendor/perl/dist | 5.36.1 | Y | ? | Y | 
sendmail| vendor/sendmail/dist | 8.18.1 | Y | 3.1 | N |
subversion | vendor/subversion | 1.14.1 | Y | 3.0 | N
sqlite3 | vendor/sqlite3/dist | 3.44.0 | Y | 3.1 | N | 3.40.1 in stable/3.1, 3.44 in master
terminus-font | vendor/terminus | 4.49.1 | Y | 4.0 | |
tzdata | vendor/tzdata/dist | 2023c | Y | 3.0 | Y
tzcode | vendor/tzcode/dist | 2024b | Y | 3.1 | Y | this is based on freebsd vendor branch up through 12.x, not tzcode upstream prior to 4 current
unbound | vendor/unbound/dist | 1.19.3 | Y | 3.1 | Y
unifdef | vendor/unifdef | | Y | 4.0 |
wireguard-tools | vendor/wireguard-tools | v1.0.20210914 | Y | 4.0 |
xz | vendor/xz/dist | 5.46 | Y | 3.1 | Y | DO NOT update to 5.6.0/5.6.1
zstd | vendor/zstd | 1.5.2 | Y | 3.2 | Y | imported to sys/contrib/zstd





# Virtual Machine Infrastructure for HQ

## Host
### Hardware
Processor: Intel Core i5-3340M CPU @ 2.70GHz x 4
Memory: 8GB DDR3
Graphics: Intel Ivybridge Mobile (Intel Corporation 3rd Gen Core processor Graphics Controller (rev 09) (prog-if 00 [VGA controller]))
Storage: Samsung SSD SM84 256GB
-PCI Devices-
RAID bus controller: Intel Corporation 82801 Mobile SATA Controller [RAID mode] (rev 04) 
Ethernet controller: Intel Corporation 82579LM Gigabit Network Connection (rev 04)
Network controller: Intel Corporation Centrino Advanced-N 6205 [Taylor Peak] (rev 34)

### Software
OS: Arch Linux Kernel 4+
Architecture: 64-bit 
Hypervisor: QEMU-KVM
##Virtual Machine

###VM1
Purpose: Router DHCP / DNS / Access Point
OS: Debian 8
**Software:** 
hostapd
dnsmasq
iptables
dhcpcd
wireless-tools
firmware-iwlwifi
wpasupplicant
iw


###VM2
Purpose: Asterisk
OS: CentOS 7

###VM3
Purpose: Database
OS: 


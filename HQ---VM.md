# Virtual Machine Infrastructure for HQ

## Host

### Hardware

Processor: Intel Core i5-3340M CPU @ 2.70GHz x 4 - VT-X & VT-D  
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

`/etc/pacman.conf`
<pre>
#
# /etc/pacman.conf
#
# See the pacman.conf(5) manpage for option and repository directives

#
# GENERAL OPTIONS
#
[options]
# The following paths are commented out with their default values listed.
# If you wish to use different paths, uncomment and update the paths.
#RootDir     = /
#DBPath      = /var/lib/pacman/
#CacheDir    = /var/cache/pacman/pkg/
#LogFile     = /var/log/pacman.log
#GPGDir      = /etc/pacman.d/gnupg/
HoldPkg     = pacman glibc
#XferCommand = /usr/bin/curl -C - -f %u > %o
#XferCommand = /usr/bin/wget --passive-ftp -c -O %o %u
#CleanMethod = KeepInstalled
#UseDelta    = 0.7
Architecture = auto

# Pacman won't upgrade packages listed in IgnorePkg and members of IgnoreGroup
#IgnorePkg   =
#IgnoreGroup =

#NoUpgrade   =
#NoExtract   =

# Misc options
#UseSyslog

TotalDownload
CheckSpace
#VerbosePkgLists
<b>
Color
ILoveCandy
</b>

# By default, pacman accepts packages signed by keys that its local keyring
# trusts (see pacman-key and its man page), as well as unsigned packages.
SigLevel    = Required DatabaseOptional
LocalFileSigLevel = Optional
#RemoteFileSigLevel = Required

# NOTE: You must run `pacman-key --init` before first using pacman; the local
# keyring can then be populated with the keys of all official Arch Linux
# packagers with `pacman-key --populate archlinux`.

#
# REPOSITORIES
#   - can be defined here or included from another file
#   - pacman will search repositories in the order defined here
#   - local/custom mirrors can be added here or in separate files
#   - repositories listed first will take precedence when packages
#     have identical names, regardless of version number
#   - URLs will have $repo replaced by the name of the current repo
#   - URLs will have $arch replaced by the name of the architecture
#
# Repository entries are of the format:
#       [repo-name]
#       Server = ServerName
#       Include = IncludePath
#
# The header [repo-name] is crucial - it must be present and
# uncommented to enable the repo.
#

# The testing repositories are disabled by default. To enable, uncomment the
# repo name header and Include lines. You can add preferred servers immediately
# after the header, and they will be used before the default mirrors.

#[testing]
#Include = /etc/pacman.d/mirrorlist

[core]
Include = /etc/pacman.d/mirrorlist

[extra]
Include = /etc/pacman.d/mirrorlist

#[community-testing]
#Include = /etc/pacman.d/mirrorlist

[community]
Include = /etc/pacman.d/mirrorlist
<b>
[archlinuxfr]
SigLevel = Never
Server = http://repo.archlinux.fr/$arch
</b>
# If you want to run 32 bit applications on your x86_64 system,
# enable the multilib repositories as required here.

#[multilib-testing]
#Include = /etc/pacman.d/mirrorlist

#[multilib]
#Include = /etc/pacman.d/mirrorlist

# An example of a custom package repository.  See the pacman manpage for
# tips on creating your own repositories.
#[custom]
#SigLevel = Optional TrustAll
#Server = file:///home/custompkgs
</pre>

`pacman -Syyu`

`pacman -S sudo`
`EDITOR=nano visudo`
`useradd -m -G wheel -s /bin/bash someusername`
`gpasswd -a someusername kvm

`pacman -S openssh`

<pre>
# /etc/ssh/sshd_config

systemctl start sshd.service


#### Network

<pre>
# /etc/resolv.conf  
nameserver 10.0.0.1
</pre>

`pacman -S iproute2`
ip link add link eno1 name eno1.100 type vlan id 100
ip link add link eno1 name eno1.200 type vlan id 200

lspci
lsmod | grep 8021q
modprobe 8021q
modinfo 8021q
systool -v -m 8021q

`iw list | less`

`nano /etc/systemd/network

`egrep '(vmx|svm)' /proc/cpuinfo`
`egrep --color=auto 'vmx|svm|0xc0f' /proc/cpuinfo`

##Virtual Machine

`pacman -S setconf`
`pacman -S libaio`
`pacman -S device-mapper`
`yaourt -S multipath-tools-git`
`zgrep CONFIG_KVM /proc/config.gz`

`zgrep CONFIG_VIRTIO /proc/config.gz`

`lsmod | grep kvm`
`lsmod | grep virtio`

`modprobe -r kvm_intel`
`modprob kvm_intel nested=1`

`/etc/modprobe.d/modprobe.conf`
`options kvm_intel nested=1`
`systool -m kvm_intel -v | grep nested`


`groupadd libvirt`
`gpasswd -a user libvirt`
`pacman -S libvirt qemu`
`systemctl enable libvirtd`
`systemctl start libvirtd`
`/etc/libvirt/libvirtd.conf`
`hugepages something`
<pre>
# Master libvirt daemon configuration file
#
# For further information consult http://libvirt.org/format.html
#
# NOTE: the tests/daemon-conf regression test script requires
# that each "PARAMETER = VALUE" line in this file have the parameter
# name just after a leading "#".

#################################################################
#
# Network connectivity controls
#

# Flag listening for secure TLS connections on the public TCP/IP port.
# NB, must pass the --listen flag to the libvirtd process for this to
# have any effect.
#
# It is necessary to setup a CA and issue server certificates before
# using this capability.
#
# This is enabled by default, uncomment this to disable it
listen_tls = 0
unix_sock_group = "libvirt"
unix_sock_ro_perms = "0777"
unix_sock_rw_perms = "0770"
unix_sock_dir = "/var/run/libvirt"
auth_unix_ro = "none"
auth_unix_rw = "none"

# Listen for unencrypted TCP connections on the public TCP/IP port.
# NB, must pass the --listen flag to the libvirtd process for this to
# have any effect.
#
# Using the TCP socket requires SASL authentication by default. Only
# SASL mechanisms which support data encryption are allowed. This is
# DIGEST_MD5 and GSSAPI (Kerberos5)
#
# This is disabled by default, uncomment this to enable it.
listen_tcp = 1
# Override the port for accepting secure TLS connections
# This can be a port number, or service name
#
#tls_port = "16514"

# Override the port for accepting insecure TCP connections
# This can be a port number, or service name
#
#tcp_port = "16509"


# Override the default configuration which binds to all network
# interfaces. This can be a numeric IPv4/6 address, or hostname
#
# If the libvirtd service is started in parallel with network
# startup (e.g. with systemd), binding to addresses other than
# the wildcards (0.0.0.0/::) might not be available yet.
#
listen_addr = "0.0.0.0"
...
# Change the authentication scheme for TCP sockets.
#
# If you don't enable SASL, then all TCP traffic is cleartext.
# Don't do this outside of a dev/test scenario. For real world
# use, always enable SASL and use the GSSAPI or DIGEST-MD5
# mechanism in /etc/sasl2/libvirt.conf
auth_tcp = "none"

# Change the authentication scheme for TLS sockets.
#
# TLS sockets already have encryption provided by the TLS
# layer, and limited authentication is done by certificates
#
# It is possible to make use of any SASL authentication
# mechanism as well, by using 'sasl' for this option
#auth_tls = "none"
...
</pre>

`nano /etc/conf.d/libvirtd`
`LIBVIRTD_ARGS="-p /var/run/libvirtd.pid --listen"`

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

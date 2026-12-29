# CCNA Security & Network Configuration Labs

![Network topology screenshot](screenshots/network-topology.png)

> Replace the image above with a screenshot or GIF of your Cisco Packet
> Tracer topology. Create a `screenshots` folder in the repository and
> add the image there.

A collection of Cisco IOS configuration notes for practicing OSPF
authentication, NTP, Syslog, SSH, Zone-Based Firewall (ZBF), and
site-to-site IPsec VPN.

## Quick start

1.  Open the corresponding network topology in **Cisco Packet Tracer**
    (or your supported Cisco lab environment).
2.  Open each router's CLI and enter privileged EXEC mode:

``` text
enable
configure terminal
```

3.  Apply the configuration for the relevant lab below. Replace
    interface names and IP addresses if your topology differs.
4.  Save and verify:

``` text
end
copy running-config startup-config
```

## Lab P1 --- OSPF MD5 Authentication, NTP, and Syslog

### Step 1: Configure OSPF on all routers

``` cisco
router ospf 1
 network 192.168.1.0 0.0.0.255 area 1
```

> Adjust the network statement and OSPF area to match each router's
> connected networks and the lab topology.

### Step 2: Configure OSPF MD5 authentication

On all routers:

``` cisco
router ospf 1
 area 0 authentication message-digest
!
interface Serial0/1/0
 ip ospf message-digest-key 1 md5 MD5pa55
```

> The OSPF area configured under the router process must match the area
> used by the relevant interfaces. Configure the message-digest key on
> every OSPF interface in that area, using matching key IDs and
> passwords on both ends.

### Step 3: Configure NTP on all routers

``` cisco
ntp server 192.168.1.5
ntp update-calendar
ntp authenticate
ntp trusted-key 1
ntp authentication-key 1 md5 NTPpa55
```

Verify:

``` cisco
show clock
show ntp status
```

### Step 4: Configure Syslog on all routers

``` cisco
logging host 192.168.1.6
```

Verify:

``` cisco
show logging
```

## Lab P5 --- Loopback, RIP, SSH, and Zone-Based Firewall

### Step 1: Configure Loopback 1 on R2

``` cisco
interface loopback 1
 ip address 192.168.2.1 255.255.255.0
 exit
```

### Step 2: Advertise the loopback network using RIP

Configure RIP on the appropriate router(s) to advertise:

``` text
192.168.2.0
```

Example (adjust the RIP process and version to match the topology):

``` cisco
router rip
 version 2
 network 192.168.2.0
```

### Step 3: Configure SSH on all routers

``` cisco
ip domain-name ccnasecurity.com
username Admin1 privilege 15 secret cisco1
line vty 0 4
 login local
 transport input ssh
 exit
crypto key generate rsa
```

When prompted for the modulus size, enter:

``` text
1024
```

Verify:

``` cisco
show ip ssh
```

### Step 4: Configure the enable password on R2

``` cisco
enable password level 15 cisco2
```

### Step 5: Test SSH from PC-A

From the PC command prompt, connect to the router:

``` text
ssh -l Admin2 10.1.1.2
```

Use the username and password configured for the target router. The
notes above configure `Admin1`, while this test uses `Admin2`; make sure
the username exists on the router before testing.

### Step 6: Enable the securityk9 technology package on R3

Check the current license:

``` cisco
show version
```

If the security technology package is not enabled:

``` cisco
license boot module c1900 technology-package securityk9
copy running-config startup-config
reload
```

After the router reloads, verify:

``` cisco
show version
```

### Step 7: Configure the Zone-Based Firewall on R3

Create the security zones:

``` cisco
zone security IN-ZONE
 exit
zone security OUT-ZONE
 exit
```

Create an ACL matching the inside network:

``` cisco
access-list 101 permit ip 192.168.3.0 0.0.0.255 any
```

Create the class map:

``` cisco
class-map type inspect match-all IN-NET-CLASS-MAP
 match access-group 101
 exit
```

Create the policy map:

``` cisco
policy-map type inspect IN-2-OUT-PMAP
 class type inspect IN-NET-CLASS-MAP
  inspect
 exit
exit
```

Create the zone pair and apply the policy:

``` cisco
zone-pair security IN-2-OUT-ZPAIR source IN-ZONE destination OUT-ZONE
 service-policy type inspect IN-2-OUT-PMAP
 exit
```

Assign interfaces to zones:

``` cisco
interface GigabitEthernet0/0
 zone-member security IN-ZONE
 exit
interface Serial0/1/1
 zone-member security OUT-ZONE
 exit
```

### P5 verification and tests

-   Ping from PC-C to PC-A: expected to succeed when routing and
    firewall policy are correct.
-   From PC-C, test SSH:

``` text
ssh -l Admin2 10.1.1.2
```

or:

``` text
ssh -l Admin2 10.2.2.2
```

-   Open the web service from PC-C:

``` text
http://192.168.1.3
```

-   Check Zone-Based Firewall sessions:

``` cisco
show policy-map type inspect zone-pair sessions
```

## Lab P9 --- Site-to-Site IPsec VPN Between R1 and R3

Complete the following configuration on **R1 and R3**. The peer IP, ACL
source/destination networks, and outgoing serial interface must be
reversed or adjusted on the opposite router.

### Step 1: Enable the securityk9 technology package

Check the current license:

``` cisco
show version
```

If securityk9 is not enabled:

``` cisco
license boot module c1900 technology-package securityk9
copy running-config startup-config
reload
```

After reload, verify with `show version`.

### Step 2: Create the interesting-traffic ACL

On R1:

``` cisco
access-list 110 permit ip 192.168.1.0 0.0.0.255 192.168.3.0 0.0.0.255
```

On R3, reverse the source and destination networks:

``` cisco
access-list 110 permit ip 192.168.3.0 0.0.0.255 192.168.1.0 0.0.0.255
```

### Step 3: Configure ISAKMP policy and pre-shared key

Configure on both routers:

``` cisco
crypto isakmp policy 10
 encryption aes 256
 authentication pre-share
 group 5
 exit
```

On R1, set R3's peer address:

``` cisco
crypto isakmp key vpnpa55 address 10.2.2.2
```

On R3, set R1's peer address:

``` cisco
crypto isakmp key vpnpa55 address 10.1.1.2
```

### Step 4: Configure the IPsec transform set and crypto map

Configure on both routers:

``` cisco
crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac
crypto map VPN-MAP 10 ipsec-isakmp
 description VPN connection to the remote router
 set transform-set VPN-SET
```

On R1:

``` cisco
crypto map VPN-MAP 10 ipsec-isakmp
 set peer 10.2.2.2
 match address 110
```

On R3:

``` cisco
crypto map VPN-MAP 10 ipsec-isakmp
 set peer 10.1.1.2
 match address 110
```

### Step 5: Apply the crypto map to the WAN interface

On R1:

``` cisco
interface Serial0/1/0
 crypto map VPN-MAP
```

On R3:

``` cisco
interface Serial0/1/1
 crypto map VPN-MAP
```

### P9 verification

Generate traffic between the LANs that match ACL 110, then check the
IPsec security associations:

``` cisco
show crypto ipsec sa
```

The VPN should negotiate when matching traffic is sent and the peer
settings, pre-shared keys, policies, and interfaces are correct.

## Important lab notes

-   These are practice configurations. Confirm the topology, interface
    numbering, router models, IOS version, and IP addressing before
    applying commands.
-   The P1 notes use OSPF area 1 for the network statement but configure
    authentication under area 0. Make these area numbers consistent with
    the actual topology.
-   P5's SSH test uses `Admin2`, but the sample local user is `Admin1`.
    Create the intended username on the router or update the SSH
    command.
-   P5's RIP network statement is a reminder from the original notes;
    verify RIP behavior and network statements for the IOS version and
    topology in use.
-   Keep passwords and pre-shared keys used in real deployments strong
    and private. The credentials shown here are lab examples only.
-   On some IOS versions, the exact security package activation and RSA
    key-generation prompts may differ.

## Useful verification commands

``` cisco
show ip route
show ip ospf neighbor
show ip ospf interface
show clock
show ntp status
show logging
show ip ssh
show policy-map type inspect zone-pair sessions
show crypto isakmp sa
show crypto ipsec sa
show running-config
```

# Setup of openvpn on RHEL7

This specific setup is intended for use to allow the client machine
to function as if it had a second NIC on a private network.

* The VPN server will do __no__ routing.  And no default gateway will be pushed.
* Authentication by CA certificate and (VPN server local) account credentials.

This guide assumes a __small__ number of clients.

```sh
yum install openvpn
yum install git pyOpenSSL
```

## Creation of CA certificates

Authentication of hosts is accomplished with server and client certificates.

Note that openvpn allows only __one__ concurrent connection with each client certificate.

Use of the certificate manipulation scripts in this (sslstuff) repo is optional.

Create a CA and a server certificate.

```sh
git clone https://github.com/mdavidsaver/sslstuff
cd sslstuff
./createca.py --expire 365 theca "CN=Example CA"
./createcert.py --server theca vpnserver "CN=vpnhostname"
```

Now create at least one client cert.

```sh
./createcert.py --client theca user1 "CN=username1"
```

Note that issuing client keys in this manner is not ideal,
but is far more convenient than the full certificate request
process.

## Server network configuration

The guide assume the VPN is to be bridged with one of the VPN server's physical NICs.

It is here assumed that the physical NIC is `eno2`.
We will configure a bridge `br0` to include `tap0` and `eno2`.

We assume the private subnet uses IPs in the range 192.168.0.1/24.
Further, that IP between 192.168.0.30 through 192.168.0.40 are reserved for VPN client(s).

First create the tap0 virtual interface.  Create `/etc/sysconfig/network-scripts/ifcfg-tap0` with:

```sh
DEVICE=tap0
ONBOOT=yes
BOOTPROTO=none
TYPE=Tap
BRIDGE=br0
```

Test with `ifup tap0`.

Now create/edit `/etc/sysconfig/network-scripts/ifcfg-eno2`
so that it includes at least the following:

```sh
TYPE=Ethernet
NAME=eno2
DEVICE=eno2
ONBOOT=yes
HOTPLUG=no
BRIDGE=br0
# leave any existing UUID=
# move any existing IPADDR=
#  and similar to ifcfg-br0
```

Now create the `br0` bridge interface with `/etc/sysconfig/network-scripts/ifcfg-br0`.

```
DEVICE=br0
TYPE=Bridge

IPADDR=192.168.0.1
NETMASK=255.255.255.0

ONBOOT=yes
BOOTPROTO=none
NM_CONTROLLED=no
DELAY=0
```

Bring it up with `ifup br0`.

If all goes well, then all three interfaces will show `UP`, with only `br0` having an IPv4 address.

## Server openvpn configuration

Place `theca.pem`, `vpnserver.key`, and `vpnserver.pem` in `/etc/openvpn/`

```
openssl dhparam -out /etc/openvpn/dh2048.pem 2048
```

Copy the following as `/etc/openvpn/server.conf`.
Note that `server` is arbitrary.  `/etc/openvpn/<somename>.conf` must match `openvpn@<somename>.service` used below with `systemctl`.

```
dev tap0

float

# referencing files in /etc/openvpn/
dh dh2048.pem
ca vpn.pem
cert server.pem
key server.key

proto tcp-server

mode server
tls-server

# This directive side-steps any DHCP server on the private subnet
ifconfig-pool 192.168.0.30 192.168.0.40 255.255.255.0

keepalive 10 60

cipher AES-256-CBC

# '"openvpn' on the following line serves only to reference `/etc/pam.d/openvpn`
plugin /usr/lib64/openvpn/plugins/openvpn-plugin-auth-pam.so "openvpn login USERNAME password PASSWORD"
```

Note that by default openvpn only does basic certificate validation.
eg. only that all certs are issues by the given CA(s).
Further verification to eg. prevent clients from impersonating the server is not shown.

Now create `/etc/pam.d/openvpn` (which should __not__ exist) with:

```
auth       include      system-auth
account    include      system-auth
password   include      system-auth
session    include      system-auth
```

This chooses some wasteful defaults.  eg. starting an (unusable) `systemd` instance for the VPN client.
Any discussion of PAM configuration is beyond the scope of this guide!

## Service start

```
systemctl start openvpn@server.service
```

If all goes well the `status` will show that the daemon is running.

```
systemctl status openvpn@server.service
```

To enable automatic start on boot:

```
systemctl enable openvpn@server.service
```

## Client configuration

Clients will need the following, 

```
dev tap0

proto tcp-client
remote 128.3.48.221

client
auth-user-pass
nobind
float
persist-key
resolv-retry 300
persist-tun

ca theca.pem
cert user1.pem
key user1.key
remote-cert-tls server

cipher AES-256-CBC
```
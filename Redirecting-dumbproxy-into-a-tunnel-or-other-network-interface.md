There is a quite common need for a proxy to have its outgoing connection redirected somewhere else via some tunnel or other network interface without affecting all other connections from the system.
For example you might want to forward connections via your proxy into some VPN connection, but you don't want this VPN connection to affect all your system traffic.
For such cases I suggest use of [Linux VRF](https://docs.kernel.org/networking/vrf.html) feature to create multiple forwarding domains.

Let's say we have upstream wireguard VPN connection defined by `proton.conf` configuration file like this:

```
[Interface]
PrivateKey = xxxxxxxxxxxxxxx
Address = 10.2.0.2/32
DNS = 10.2.0.1

[Peer]
# NL-FREE#381133
PublicKey = xxxxxxxxxx
AllowedIPs = 0.0.0.0/0
Endpoint = xxx.xxx.xxx.xx:xxxxx
```

Let's modify it in a way to attach it to a separate forwarding domain. First, we need to define separate name routing table for it. Add following line to `/etc/iproute2/rt_tables`:

```
1000	proton
```

Next, let's make connection scripts to create and setup VRF for wireguard interface:

```
[Interface]
PrivateKey = xxxxxxxxxxxxxxx
Address = 10.2.0.2/32
DNS = 1.1.1.1
Table = proton
PreUp = ip link add dev %i-vrf type vrf table proton
PreUp = ip link set dev %i-vrf up
PostUp =  ip link set dev %i master %i-vrf
PostUp = ip -4 route add default dev proton vrf %i-vrf
PostDown = ip link del dev %i-vrf

[Peer]
# NL-FREE#381133
PublicKey = xxxxxxxxxx
AllowedIPs = 0.0.0.0/0
Endpoint = xxx.xxx.xxx.xx:xxxxx
```

Scripts do the following:
1. Create a VRF domain.
2. Activate it.
3. Enslave wireguard interface to VRF domain.
4. Re-populate default route to VRF route table (local routes of enslaved interface are getting migrated to VRF table, other routes vanish).

Now we can start VPN connection with `wg-quick up proton` or `systemctl start wg-quick@proton`. It should bring up all interfaces, but won't affect actual routing. We can check that both default VRF and `proton-vrf` are usable.

Request with usual direct connection:

```
user@hp:~> curl -4 ifconfig.co
89.251.30.210
```

Using VRF domain with wireguard VPN hooked into it:

```
user@hp:~> curl -4 --interface proton-vrf ifconfig.co
169.150.218.57
```
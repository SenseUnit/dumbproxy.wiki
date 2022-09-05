# dumbproxy quick deployment guide

This guide explains deployment of secure (HTTP-over-TLS) proxy on any mainstream Linux server. Make sure no errors reported on each step before proceeding to next one.

## Step 1. Install VPS

Latest Debian version (current one is 11) or latest LTS version of Ubuntu (current one is 22.04) is recommended.

## Step 2. Install dependencies

### Debian/Ubuntu

```
apt update && apt install -y curl apache2-utils
```

### Fedora/Rocky Linux

```
dnf -y install curl httpd-tools
```

### CentOS

```
yum install -y curl httpd-tools
```

###	openSUSE

```
zypper in -y curl apache2-utils
```

## Step 3. Bind domain name to server IP address

Domain is needed for smooth TLS operation. You can either get (buy) some domain and attach it to IP address of your VPS, or use wildcard DNS service [nip.io](https://nip.io/). In later case, nip.io allows you to do that binding by mapping any IP Address to a hostname using the following formats:

Without a name:

* 10.0.0.1.nip.io maps to 10.0.0.1
* 192-168-1-250.nip.io maps to 192.168.1.250
* 0a000803.nip.io maps to 10.0.8.3

With a name:

* app.10.8.0.1.nip.io maps to 10.8.0.1
* app-116-203-255-68.nip.io maps to 116.203.255.68
* app-c0a801fc.nip.io maps to 192.168.1.252
* customer1.app.10.0.0.1.nip.io maps to 10.0.0.1
* customer2-app-127-0-0-1.nip.io maps to 127.0.0.1
* customer3-app-7f000101.nip.io maps to 127.0.1.1

**So, for example, for VPS with address `198.51.100.11` we can use domain name `someword-198-51-100-11.nip.io` outright.**

## Step 4. Install dumbproxy

Run command:

```bash
curl -Lo /usr/local/bin/dumbproxy 'https://github.com/Snawoot/dumbproxy/releases/download/v1.5.0/dumbproxy.linux-amd64' && chmod +x /usr/local/bin/dumbproxy
```

Check if installation was successful. Command `dumbproxy -version` should output `v1.5.0`.

## Step 5. Configure dumbproxy

Create password file. Run following command, replacing `USERNAME` and `PASSWORD` with actual desired values:

```
touch /etc/dumbproxy.htpasswd && htpasswd -bBC 4 /etc/dumbproxy.htpasswd USERNAME PASSWORD
```

Configure dumbproxy. Create file `/etc/default/dumbproxy` with following content:

```
OPTIONS=-auth basicfile://?path=/etc/dumbproxy.htpasswd -autocert -bind-address :443
```

Place following content info file `/etc/systemd/system/dumbproxy.service`:

```
[Unit]
Description=Dumb Proxy
Documentation=https://github.com/Snawoot/dumbproxy/
After=network.target network-online.target
Requires=network-online.target

[Service]
EnvironmentFile=/etc/default/dumbproxy
User=root
Group=root
ExecStart=/usr/local/bin/dumbproxy $OPTIONS
TimeoutStopSec=5s
PrivateTmp=true
ProtectSystem=full
LimitNOFILE=20000

[Install]
WantedBy=default.target
```

Finally, apply systemd configuration:

```
systemctl daemon-reload
```

## Step 6. Run dumbproxy

Enable autostart:

```
systemctl enable dumbproxy
```

Start service:

```
systemctl start dumbproxy
```

You can test if proxy is operational using this command:

```
curl -x https://USERNAME:PASSWORD@DOMAIN http://ifconfig.co
```

It should output server's IP address.

Done. You may proceed to [[setting up your clients|Setup HTTPS proxy clients]] to use your proxy.

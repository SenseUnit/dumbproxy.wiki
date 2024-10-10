> [!WARNING]
> **Work on this article is in progress.**

This guide explains deployment of secure (HTTP-over-TLS) proxy server on any mainstream Linux distro. In the configuration presented below both client and server authenticate each other using self-signed certificates. Such configuration does not require domain name to be attached to the server and doesn't depend on any external certificate authority.

> [!NOTE]
> It is also possible to make server authenticate itself using globally trusted certificates from well-known authorities (e.g. Let's Encrypt) as usual for public HTTPS sites. In that case such certificate and key go in place of server certificate and clients are not required to use self-signed CA cert to verify peer. Clients, however, are still required to present certificate from self-signed CA to authenticate against server.

For sake of example we assume server has IP address `203.0.113.99`.

## Step 1. Establish your own certificate authority and generate certificates

It is possible to use any utility of your choice to generate certificates. In this guide we will use [mkcert](https://github.com/FiloSottile/mkcert) tool.

> [!TIP]
> You can use any machine to generate certificates. It doesn't have to be the server or client machine. In general it's better to keep only required certificates and keys on each machine.

Run following commands to generate certificates:

```bash
export CAROOT=.
mkcert 203.0.113.99 # server certificate
mkcert -client client1 # client certificate
```

Following files will appear in your working directory:

| Filename | Used by client | Used by server | Description |
| :--- | :---: | :---: | :--- |
| 203.0.113.99-key.pem | **NO** | **YES** | server private key |
203.0.113.99.pem | **NO** | **YES** | server end-entity certificate |
client1-client-key.pem | **YES** | **NO** | client private key |
client1-client.pem | **YES** | **NO** | client end-entity certificate |
rootCA-key.pem | **NO** | **NO** | certificate authority private key |
rootCA.pem | **YES** | **YES** | certificate authority root certificate |

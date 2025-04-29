# Preparation workshop

## Overview

To get access to the HPC cluster of DieterichLab you need these:

* WireGuard: A VPN tunnel to access the internal network of DieterichLab
* SSH: A secure terminal connection to the servers
* TLS: Dieterich Lab's CA certificate to access the internal web applications

The contact person for this is Harald Wilhelmi <it@dieterichlab.org>, the system administrator for the Dieterichlab computer cluster.

## Setting up wireGuard

Consult the ["road warrior" setup](Our_VPN_WireGuard.pdf). Normally, the **General Hints** and one of **GUI Setup (Windows, Mac-OS)** or **Command Line (Linux)** sections should be sufficient.

## TLS

The Dieterich Lab web services use an internal certificate authority (CA). Consult the [installation instructions](TLS_our_own_X509_certificates.pdf).
Here is the certificate:

* https://raw.githubusercontent.com/dieterich-lab/bioinformatics-lectures/main/DieterichLab_CA.crt


## Testing

### Just try it

When connecting for the first time to `cluster.internal`, you will have to accept the host key of the target system:

```
The authenticity of host 'cluster.internal (10.250.100.110)' can't be established.
ECDSA key fingerprint is SHA256:laxPaiuBytyrm26o5sMzI6XsnGRdA3YXXXrYknILAHk.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
```

Direct your browser to one of the internal services:

* https://jupyter.internal
* https://r.internal

The login screen of JupyterHub or RStudio should open without errors or warnings.


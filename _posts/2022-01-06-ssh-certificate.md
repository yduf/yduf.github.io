---
title: SSH & Certificate
tags: ssh web security
toc: true
---
> when generating a new client keypair, I only have to copy the public key to my certificate signing machine (one copy) rather than every host I plan to log into (many copies). This more than makes up for the minor certificate configuration necessary on new clients. - [HN](https://news.ycombinator.com/item?id=29819138)

# Certificate

<div class="encart blue" markdown="1">
self signing CA + custom Authority for localhost on a specific server
</div>

## Generate your own Certificate Authority

You create your own trusted certificate authority, then use it to sign a separate certificate for localhost. Firefox trusts the CA, and therefore trusts the server certificate it signed.

```bash
mkdir -p ~/home-lab/certs
cd ~/home-lab/certs

# Create the CA private key
openssl genrsa -out home-lab-ca.key 4096
chmod 600 home-lab-ca.key     # This is the most sensitive file. Keep it private and preferably make a secure backup.
```

Generate CA certificate

```bash
openssl req -x509 -new -nodes \
  -key home-lab-ca.key \
  -sha256 \
  -days 3650 \
  -out homelab-ca.crt \
  -subj "/CN=My Home Lab Local CA" \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,keyCertSign,cRLSign" \
  -addext "subjectKeyIdentifier=hash"
```

<div class="encart green" markdown="1">
You now have:
- home-lab-ca.key: **private** CA key.
- homelab-ca.crt: **public CA certificate**.
- 
The CA certificate is the one you will import into Firefox. (setting / Advanced / Import)
</div>


## Generate Code Server certificate

create a separate private key for Code Server

```bash
openssl genrsa -out codeserver.key 2048
chmod 600 codeserver.key
```

Create a certificate signing request
```bash
openssl req -new \
  -key codeserver.key \
  -out codeserver.csr \
  -subj "/CN=localhost"
```

Create an extension file:
```bash
cat > codeserver.ext <<EOF
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth
subjectAltName=DNS:localhost,IP:127.0.0.1
subjectKeyIdentifier=hash
authorityKeyIdentifier=keyid,issuer
EOF
```

Sign the Code Server certificate using your CA:
```bash
openssl x509 -req \
  -in codeserver.csr \
  -CA homelab-ca.crt \
  -CAkey home-lab-ca.key \
  -CAcreateserial \
  -out codeserver.crt \
  -days 825 \
  -sha256 \
  -extfile codeserver.ext
```

You now have two separate certificate pairs:

| File                | Purpose                              |
| ------------------- | ------------------------------------ |
| `home-lab-ca.key`   | Private CA key                       |
| `homelab-ca.crt`    | **CA certificate imported into Firefox** |
| `codeserver.key`    | Code Server private key              |
| `codeserver.crt`    | **Code Server HTTPS certificate**        |

<div class="encart red" markdown="1">
**Important:** Code Server uses codeserver.crt and codeserver.key, not the CA certificate and key.

Once the server certificate has been signed, you can move the CA private key to secure offline storage. Code Server does not need it at runtime.
</div>

### [CodeServer Setup ⮺]({% post_url 2026-10-31-Code-Server %})

~/.config/code-server/config.yaml

```yaml
cert: /etc/ssl/certs/code-server.crt
cert-key: /etc/ssl/private/code-server.key
```

With permission
```bash
sudo chown root:root /etc/ssl/certs/code-server.crt
sudo chmod 644 /etc/ssl/certs/code-server.crt

sudo chown root:yves /etc/ssl/private/code-server.key
sudo chmod 640 /etc/ssl/private/code-server.key
```

Check access
```bash
sudo -u yves test -r /etc/ssl/certs/code-server.crt && echo "Certificate OK"

sudo -u yves test -r /etc/ssl/private/code-server.key && echo "Private key OK"
```

And then restart codeserver
```bash
sudo systemctl restart code-server@yves
```


# see also
- [	Parallel Reconstruction of Lawful TLS Wiretapping](https://news.ycombinator.com/item?id=48339943) -  TLS CA issuance & validation
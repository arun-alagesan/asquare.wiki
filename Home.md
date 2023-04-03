Welcome to the asquare wiki!

[https://alexanderzeitler.com/articles/Fixing-Chrome-missing_subjectAltName-selfsigned-cert-openssl/](https://alexanderzeitler.com/articles/Fixing-Chrome-missing_subjectAltName-selfsigned-cert-openssl/)

[https://phoenixnap.com/kb/docker-nginx-reverse-proxy](https://phoenixnap.com/kb/docker-nginx-reverse-proxy)

# Update the SSL certificate

now it is using a self-signed certificate, if you deploy to another domain, need to re-generate the ssl certificate, here are the commands for reference: In `/etc/ssl/openssl.cnf` add the following line to the bottom:

```
[ v3_ca ]
basicConstraints = critical,CA:TRUE
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid:always,issuer:always
```

```
openssl genrsa 2048 > server.key
```

```
openssl req -new -x509 -nodes -sha1 -days 3650 -extensions v3_ca -key server.key > server.crt
```
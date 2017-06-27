Đây là một bài hướng dẫn ngắn gọn về việc tạo Signing certificate để sử dụng trong việc tạo ra OpenId token.

# Tạo self-signed certificate
* Download & install `openssl`: [https://www.openssl.org](https://www.openssl.org)
* Create new certificate:
```
openssl genrsa -des3 -passout pass:x -out cert.pass.key 2048
openssl rsa -passin pass:x -in cert.pass.key -out cert.key
rm cert.pass.key
openssl req -new -key cert.key -out cert.csr
openssl x509 -req -sha256 -days 365 -in cert.csr -signkey cert.key -out cert.crt
openssl pkcs12 -export -out cert.pfx -inkey cert.key -in cert.crt -certfile cert.crt
```

# Add signing certificate into OpenId Connect

* `DgmConfigurationKeys.CertificateLocation`: location of .pfx location
* `DgmConfigurationKeys.CertificatePassword`: password for .pfx file

```
try
{
    var certficateLocation = Configuration.GetValue<string>(DgmConfigurationKeys.CertificateLocation);
    var certficatePassword = Configuration.GetValue<string>(DgmConfigurationKeys.CertificatePassword);
    var cert = new X509Certificate2(certficateLocation, certficatePassword);
    options.AddSigningCertificate(cert);
}
catch
{
    if (_env.IsDevelopment())
    {
        options.AddEphemeralSigningKey();
    }
    else
    {
        throw new DgmException("Error when trying to locate certificate for OpenId connect");
    }
}
```
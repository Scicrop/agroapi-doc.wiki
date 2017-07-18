Generate a 1024-bit RSA private key
```sh
$ openssl genrsa -out <private_key_filename>.pem 1024
```
Convert private Key to PKCS#8 format
```sh
$ openssl pkcs8 -topk8 -inform PEM -outform DER -in <private_key_filename>.pem -out <private_key_filename>.der -nocrypt
```
Output public key portion in DER format
```sh
$ openssl rsa -in <private_key_filename>.pem -pubout -outform DER -out <private_key_filename>.der
```
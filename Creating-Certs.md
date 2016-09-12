
1) Create private key  
    openssl genrsa -out MyPrivateKey.key 2048

2) From private key, self-sign cert  
    openssl req -out CSR.csr -key privateKey.key -new (answer all questions with values appropriate for client machine)  

3) Create PFX file from self - signed cert  
openssl pkcs12 -export -in MyCertificate.cer -inkey MyPrivateKey.key -out MyPFXFile.pfx  

Download portecle For GUI for stesp 4,5,6  

4) Create Keystore with PFX file imported and ojb project cert  

5) Create truststore with ojb project cert in it  

6) Update ojb project keystore to include new minted cert  

https://www.sslshopper.com/article-most-common-openssl-commands.html   covers the steps for creating a key, a csr, a cert, converting to PFX, etc  

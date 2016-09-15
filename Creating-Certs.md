
1) Create private key  
    openssl genrsa -out MyPrivateKey.key 2048

2) From private key, self-sign cert  
    openssl req -key MyPrivateKey.key -new -x509 -days 3650 -out Connector.cer (answer all questions with values appropriate for client machine)  

3) Create PFX file from self - signed cert  
openssl pkcs12 -export -in Connector.cer -inkey MyPrivateKey.key -out MyPFXFile.pfx  

Download portecle For GUI for stesp 4,5,6  

4) Create Keystore with PFX file imported and the broker's certificate (or the certificate of the service you are calling). 

5) Create truststore with the broker's certificate (or the certificate of the service you are calling). 

6) Update the keystore / truststore of the service you are calling with the certificate you just created.

It is important to ensure that the private key is secured and never leaves the server it was created on.

https://www.sslshopper.com/article-most-common-openssl-commands.html   covers the steps for creating a key, a csr, a cert, converting to PFX, etc  

-----------------------------------------------------------------

  or just run this command:  

keytool -genkey -keyalg RSA -alias selfsigned -keystore keystore.jks -storepass password -validity 360 -keysize 2048  

https://www.sslshopper.com/article-how-to-create-a-self-signed-certificate-using-java-keytool.html

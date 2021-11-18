1. In the pom.xml,  add the needed tendencies 
 <!-- google authenticator QR code -->
    <dependency>
       <groupId>com.warrenstrange</groupId>
       <artifactId>googleauth</artifactId>
       <version>1.5.0</version>
    </dependency>
    <dependency>
        <groupId>com.google.zxing</groupId>
        <artifactId>core</artifactId>
        <version>3.4.1</version>
    </dependency>
    <dependency>
        <groupId>com.google.zxing</groupId>
        <artifactId>javase</artifactId>
        <version>3.4.1</version>
    </dependency>
2. Add a model class to represent the TOTP user  
   `org.ojbc.util.model.TotpUser`

3. Add a java class CredentialRepository implements ICredentialRepository.  This class should have a method to register the TOTP user with the userName( in the RAPUP app, it's user's email in the SAML token), secret key etc and a method to look up the TOTP user by the userName.  
   `org.ojbc.web.portal.totp.CredentialRepository`
 
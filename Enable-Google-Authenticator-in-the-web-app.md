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

4. In the AccessDeniedHandler, add the logic to handle which page to present when user login.  If the user has not registered, show the QR code page,  otherwise show the google authenticator code input page. The class in the portal app is `org.ojbc.web.portal.security.OsbiAccessDeniedHandler`
  
				if (credentialRepository.getUser(userEmail) != null) {
					request.getRequestDispatcher("/code/inputForm").forward(request, response);
				}
				else {  //Show the QR code for user to register
					request.getRequestDispatcher("/code/qrCode/" + userEmail)
						.forward(request, response);
				}

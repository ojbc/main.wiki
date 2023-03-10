# DB changes
1. A new table TOTP_USER is added to the rapback_datastore db. [Add a new table TOTP_USER.](https://github.com/ojbc/main/commit/e312c34074183868b80acb7bfaea2d430cbfcbb8),[Change VALIDATION_CODE's type to Integer.](https://github.com/ojbc/main/commit/e9cf181c115b2217e13204c6165f531647c9716d)
# AuditRestUtility changes. 
Rest services are added to the AuditRestUtility to create/validate against/query/delete the TOTP_USER table entries. 
[Add TOTP user rest services.](https://github.com/ojbc/main/commit/3c4c7eea382a7c0fbf8a4260e487394eda636de2), [Fix the saveTotpUser method.](https://github.com/ojbc/main/commit/47eea1a874c401944971b5d7bbf961fd2503dcb5)
# Portal Changes 
1. Add the dependencies needed for QR code display and code generator.  The last update of these dependency is in 2020.  We need to keep an eye on it. 
 >        <!-- google authenticator QR code -->
>         <dependency>
>             <groupId>com.warrenstrange</groupId>
>             <artifactId>googleauth</artifactId>
>             <version>1.5.0</version>
>         </dependency>
>         <dependency>
>             <groupId>com.google.zxing</groupId>
>             <artifactId>core</artifactId>
>             <version>3.4.1</version>
>         </dependency>
>         <dependency>
>             <groupId>com.google.zxing</groupId>
>             <artifactId>javase</artifactId>
>             <version>3.4.1</version>
>         </dependency>
2. Add the TOTP services that have the required methods 
* public Integer saveTotpUser(TotpUser totpUser);
* public TotpUser getTotpUserByUserName(String userName);
> The above 2 are required.  The following 2 are used to manage the TOTP users in the portal App. 
* public Integer deleteTotpUserByUserName(String userName);
* public List<TotpUser> getAllTotpUsers();

**Add a new package in the portal to handle the TOTP requests from the GUID and calling the rest service to Create/Validate/Query/Delete TOTP users**. https://github.com/ojbc/main/tree/0c086153698662ad6db593f6f7893194479cd55d/web/ojb-web-portal/src/main/java/org/ojbc/web/portal/totp.  Please not that most of these beans are created on condition.  ` @ConditionalOnProperty(name = "otpServiceBean", havingValue = "totpServiceMemoryImpl")`
  1. The implementations can be find in [TotpUserService](https://github.com/ojbc/main/blob/0c086153698662ad6db593f6f7893194479cd55d/web/ojb-web-portal/src/main/java/org/ojbc/web/portal/totp/TotpUserRestService.java)
  2. The [TotpUserController](https://github.com/ojbc/main/blob/0c086153698662ad6db593f6f7893194479cd55d/web/ojb-web-portal/src/main/java/org/ojbc/web/portal/totp/TotpUserController.java) contains the methods to show TOTP user lists and to delete the TOTP user from the TOTP user list. 
  3. The [CustomGoogleAuthenticatorConfig](https://github.com/ojbc/main/blob/0c086153698662ad6db593f6f7893194479cd55d/web/ojb-web-portal/src/main/java/org/ojbc/web/portal/totp/CustomGoogleAuthenticatorConfig.java) and the [CredentialRepository](https://github.com/ojbc/main/blob/0c086153698662ad6db593f6f7893194479cd55d/web/ojb-web-portal/src/main/java/org/ojbc/web/portal/totp/CredentialRepository.java) are the basic implementation and custom configurations for the gAuth functionalities.  
  4. The [CodeController](https://github.com/ojbc/main/blob/0c086153698662ad6db593f6f7893194479cd55d/web/ojb-web-portal/src/main/java/org/ojbc/web/portal/totp/CodeController.java) interacts with the GUI to 
>      1. show the QR code to user to scan to register for the first time.  
>      2. Take the code user entered and validate the code against the registered username and secret key to decide whether to grant the access.  
  5. The [TotpUserRestService](https://github.com/ojbc/main/blob/0c086153698662ad6db593f6f7893194479cd55d/web/ojb-web-portal/src/main/java/org/ojbc/web/portal/totp/TotpUserRestService.java) to interact with the backend DAO implementation.

**The TOTP pages are under this folder**
https://github.com/ojbc/main/tree/0c086153698662ad6db593f6f7893194479cd55d/web/ojb-web-portal/src/main/resources/templates/otp
And the files are 
1. https://github.com/ojbc/main/blob/0c086153698662ad6db593f6f7893194479cd55d/web/ojb-web-portal/src/main/resources/templates/otp/qrCode.html
2. https://github.com/ojbc/main/blob/0c086153698662ad6db593f6f7893194479cd55d/web/ojb-web-portal/src/main/resources/templates/otp/totpInputForm.html
3. https://github.com/ojbc/main/blob/0c086153698662ad6db593f6f7893194479cd55d/web/ojb-web-portal/src/main/resources/templates/otp/totpUsers.html

**Modify the logic in** https://github.com/ojbc/main/blob/0c086153698662ad6db593f6f7893194479cd55d/web/ojb-web-portal/src/main/java/org/ojbc/web/security/OJBCAccessDeniedHandler.java#L90
So that when the bean `credentialRepository` is not null,  we will either show user the TOTP QR code or show the input form for the TOTP code. 

**Lastly, add method to the restService to call the TOTP rest service**
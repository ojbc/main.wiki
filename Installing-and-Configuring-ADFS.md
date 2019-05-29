## Overview
ADFS is a Microsoft Identity Provider, that implements SAML 2.0.  ADFS is proprietary in that it only interfaces with Active Directory, and no other credential repository.  

When allowing users to authenticate on the internet, that means ADFS must be exposed on the internet.  In this scenario, it is a best-practice to keep ADFS behind the firewall and deploy an "ADFS proxy" in the DMZ.  The ADFS proxy securely communicates with the ADFS server for purposes of authenticating users.  

## ADFS 3.0 Installation

There are many great articles and blogs on the web that explain how to install ADFS 3.0 so this article will not go into great detail about how to conduct the initial installation.  For example, here is a good three-part series that explains how to installed ADFS 3.0: 

https://blogs.technet.microsoft.com/rmilne/2014/04/28/how-to-install-adfs-2012-r2-for-office-365/ 

The first two steps are normally applicable to our projects. Step three focuses on integrating with Microsoft Office 365, which we may do at some point, but haven't yet.

##ADFS 3.0 Configuration

Once ADFS is installed, it is then time to configure ADFS to serve as a trusted identity provider.  These instructions assume you are in the ADFS snap-in.  To get there, go to the Server Manager (while on the ADFS server), click Tools and then choose ADFS Management.  

### Adding Attributes

When ADFS creates SAML assertion for a user, it can include “attributes” about the user. It is important that attributes are named consistently (i.e. GFIPM_ so relying parties know how to interpret the information.  This section explains how to establish the attribute name.  
1. Right-click “Claim Descriptions” under “Service” and select “Add Claim Description”
1. Give it a display name such “GFIPM Given Name” and the claim type should be something like `gfipm:2.0:user:GivenName`, or whatever the applicable GFIPM attribute name is. 
1. Follow the previous two steps again to add additional attributes. You will map these in a later step.  


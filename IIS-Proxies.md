1.	Install IIS
2.	Choose “HTTP Redirection” when asked to pick “role services”
3.	Download “Application Request Routing” from https://www.iis.net/downloads/microsoft/application-request-routing and click “install this extension”, run the exe
4.	Open IIIS
5. 	Click on root server name in left pane, select Application Request Routing Cache, then Server Proxy Settings, then click “enable proxy”
6. 	Right-click “Default Website” and add a virtual directory for each directory to be proxied (idp, ocpu, saiku, etc).
7. 	Select virtual directory, then URL rewrite
8.	Add Rule(s)…
9.	Select “reverse proxy”
10. 	Enter internal url (localhost:8080/idp) without http or https prefix
11. 	Select “Rewrite the domain names…” and keep default entry in “from”
12. 	In “to” enter the public dns name like jhda-idp.pima.gov (not http prefix)
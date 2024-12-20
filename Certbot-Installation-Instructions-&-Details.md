# Certbot Installation Instructions & Details

This Wiki is used to install CertBot certificates onto a Linux Ubuntu server. These certificates are used for certificate verification for public facing sites such as the NIBRS drill down dashboard as well as the Maine OJBC Portal. This Wiki will also outline the scripts used for various NIBRS AWS servers of which these were more most recently implemented, having the file paths for these scripts present.

## 1. Install snapd if not already installed.

You can test to see if snapd is already installed by running the following command:

```
snap --version
```

Otherwise, install it using these commands:
```
sudo apt update
sudo apt install snapd
```

## 2. Install certbot

```
sudo snap install --classic certbot
```

## 3. Prepare certbot command

```
sudo ln -s /snap/bin/certbot /usr/bin/certbot
```

## 4. Run the standalone certbot installation

```
sudo certbot certonly --standalone
```

**Note:** This command is run on port 80 so any services using that port must be temporarily stopped.

This command will also prompt you to input the domain name of the website where the certificate will be pointed to as well as an email address that will receive notifications on potential upcoming certificate expirations.

## 5. Test the automatic renewal of the certbot cert

This command is used to test if the automatic renewal process of the live certificates is functioning properly.

```
sudo certbot renew --dry-run
```

**Note:** a renewal timer is already set in place upon installation of the certbot certificates but can be modified in the file _/etc/systemd/system/snap.certbot.renew.timer_. The default value for this is to run 30 days before the expiration date. Additionally, this command is also run on port 80 so similarly to step 4 any services using that port must be temporarily stopped.

## 6. Create script to move certificates to active certificate directory from certbot directory.

The default directory for the certificates to be installed to is _/etc/letsencrypt/live/{DOMAIN_NAME}_. If a proxy service is already configured to point to a different directory for certificates these certificates must be moved to that directory. Additionally, upon the new certificates being moved the proxy service or any other service using them must be restarted after they are moved.

For these examples, they are currently stored in _/etc/cron.monthly_, meaning they will trigger on the first of every month.

Here are a few examples for scripts we have currently deployed:

NIBRS:

```
#!/bin/sh

cp /etc/letsencrypt/live/nibrs.search.org/cert.pem /opt/certs/letsencrypt/cert.pem
cp /etc/letsencrypt/live/nibrs.search.org/chain.pem /opt/certs/letsencrypt/chain.pem
cp /etc/letsencrypt/live/nibrs.search.org/fullchain.pem /opt/certs/letsencrypt/fullchain.pem
cp /etc/letsencrypt/live/nibrs.search.org/privkey.pem /opt/certs/letsencrypt/privkey.pem

docker restart nibrs-httpd-proxy
```

HI NIBRS:

```
#!/bin/sh

cp /etc/letsencrypt/live/hawaii.nibrs.search.org/fullchain.pem /opt/ojbc/certs/letsencrypt/fullchain.pem
cp /etc/letsencrypt/live/hawaii.nibrs.search.org/privkey.pem /opt/ojbc/certs/letsencrypt/privkey.pem
cp /etc/letsencrypt/live/hawaii.nibrs.search.org/cert.pem /opt/ojbc/certs/letsencrypt/cert.pem
cp /etc/letsencrypt/live/hawaii.nibrs.search.org/chain.pem /opt/ojbc/certs/letsencrypt/chain.pem

docker restart hawaii-nibrs-httpd-proxy
```

ATS:

```
#!/bin/sh

cp /etc/letsencrypt/live/ats.search.org/cert.pem /opt/certs/letsencrypt/cert.pem
cp /etc/letsencrypt/live/ats.search.org/chain.pem /opt/certs/letsencrypt/chain.pem
cp /etc/letsencrypt/live/ats.search.org/fullchain.pem /opt/certs/letsencrypt/fullchain.pem
cp /etc/letsencrypt/live/ats.search.org/privkey.pem /opt/certs/letsencrypt/privkey.pem

docker restart ats-httpd-proxy
```
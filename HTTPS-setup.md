# HTTPS setup guide
## Setup
### Ensure domain name is set up properly
Ensure that nginx is configured with your domain name. `/etc/nginx/sites-available/your-site` should have `server_name` set up with your domain name like so:
```nginx
server {
    # other stuff
    server_name mydomain.com;
    # more stuff
}
```


### Install certbot
```bash
sudo add-apt-repository ppa:certbot/certbot
sudo apt-get update
sudo apt-get install python-certbot-nginx
```

### Obtain certificate
```bash
sudo certbot --nginx -d mydomain.com
```
When prompted, you should choose to redirect all HTTP traffic to HTTPS. This will modify `/etc/nginx/sites-available/your-site` to redirect all incoming requests on port 80 (HTTP port) to port 443 (HTTPS port). Your server needs to be able to handle HTTPS traffic for this to work. 

## Renewals
### Renew certificate
```bash
certbot renew
```
### Automatic renewals with cron
Add a crontab entry for certbot renew. To open the crontab, run the following command:
```bash
crontab -e
```
If this is your first time editing the crontab, you'll be prompted for your favorite editor. Choose nano if you're not familiar with vim. Then, add the following entry to the file:
```
5 * * * * crontab renew
```
This will run `crontab renew` every hour at 05 minutes. Don't worry about spamming letsencrypt though, as it won't actually go through with the renewal process unless your domain is due for renewal. If you're unsure if the cron job is working, you can check the letsencrypt logfile in `/var/log/letsencrypt/letsencrypt.log` as certbot renew logs its output there during renewal.
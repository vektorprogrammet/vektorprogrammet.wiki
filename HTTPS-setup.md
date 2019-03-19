# HTTPS setup guide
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

## What now?
Want automatic renewals? Yes you do. Check out 
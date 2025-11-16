# Necessary Prereqs:

## Create GC Instance
 - N1 
 - Shared core -> F1-micro
 - allow http & https traffic
 - add ssh key(s)

## Installations 

```bash 
sudo apt install nodejs npm git nginx
sudo npm install pm2 -g
```

## Start nginx

```bash
sudo systemctl start nginx
sudo systemctl enable nginx
```

## Clone repo
```bash
cd /var/www # common location for hosting web apps
sudo git clone <your-repo-url>.git
```

## install stuff
```bash 
cd /var/www/<repo>
sudo npm install
```

## other notes:

- you will need to add your .env file to your server
- restart nginx and/or pm2 after config changes


# 1. Nginx Config

## Config file location

- sudo nano /etc/nginx/sites-available/reverse-proxy
```
/etc/nginx/sites-available/reverse-proxy
```

## Config content (working example)

```nginx
server {
    listen 80; 
    server_name <external ip>; 

    location / {
        proxy_pass http://127.0.0.1:3000; 
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

```

- ssl/tls is not set up yet, so port 80 must be used -> listen 80.
- use the external ip in server_name because we are using http. https would require domain name (tls certs are assigned to domain names, not ip addresses)
- port must match what is used in source code -> http://127.0.0.1:3000

## Symlink (required)

```bash
sudo ln -s /etc/nginx/sites-available/reverse-proxy /etc/nginx/sites-enabled/reverse-proxy
sudo rm /etc/nginx/sites-enabled/default # optional cleanup
```

## Validate & reload
```bash
sudo nginx -t # verifies config file
sudo systemctl reload nginx
```

---

# 2. package.json scripts

```json

  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "node app.mjs", 
    "dev": "nodemon app.mjs"
  
```
- make sure to use node for production (start script), nodemon can cause issues with pm2

---

# 3. PM2 Setup

```bash
cd /var/www/your-project
pm2 start app.mjs --name my-app
pm2 status
```

Auto‑start on reboot:

```bash
pm2 save
pm2 startup
```

---

# 4. Connectivity Checks

```bash
sudo ss -tulpn | grep :3000
curl -I http://127.0.0.1:3000
```

---

# 5. GitHub Actions (Optional)

```yaml
name: Deploy

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Deploy to server
        env:
          PRIVATE_KEY: ${{ secrets.SSH_PRIVATE_KEY }}
        run: |
          echo "$PRIVATE_KEY" > private_key.pem
          chmod 600 private_key.pem

          ssh -o StrictHostKeyChecking=no -i private_key.pem -tt user@your-server-ip <<EOF
            cd /var/www/your-project
            git pull
            npm ci
            pm2 restart my-app
            exit
          EOF
```


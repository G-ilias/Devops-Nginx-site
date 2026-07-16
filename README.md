# DevOps NGINX Site

## Overview

My project demonstrates hosting a static website on an AWS EC2 instance using NGINX, and connecting it to a custom domain (`girreilias.com`) via Cloudflare DNS.

---

## What I Built

- Deployed an EC2 instance on AWS (Amazon Linux 2023)
- Installed and configured NGINX
- Configured the security group to allow HTTP and SSH traffic
- Connected to the instance via SSH using a key pair
- Configured a Cloudflare DNS A record pointing my domain to the EC2 public IP
- Verified the site loads over both the public IP and the custom domain

---

## Technologies Used

- AWS EC2
- NGINX
- Cloudflare DNS
- Linux (Amazon Linux 2023)
- SSH

---

## Deployment Flow

Domain → DNS (Cloudflare) → EC2 Public IP → NGINX → Website

---

## Setup Walkthrough

### 1. Launched EC2 Instance

![EC2 instance running](screenshots/ec2-instance-running.png)

Shows the AWS EC2 dashboard with the instance running, its instance type (t3.micro), status checks passed, and public IPv4 address assigned.

### 2. Configured Security Group

![Security group inbound rules](screenshots/security-group-rules.png)

Inbound rules allowing:
- SSH (port 22) for remote access
- HTTP (port 80) for web traffic

### 3. Connected via SSH

![SSH connection to EC2](screenshots/ssh-connection.png)

Connected to the instance using the `.pem` key pair generated at launch. Accepted the host's SSH fingerprint on first connection.

### 4. Installed and Verified NGINX

![NGINX local verification](screenshots/nginx-curl-verification.png)

Confirms NGINX is installed, enabled, and actively running on the instance. Used `curl http://localhost` on the instance itself to confirm NGINX was serving the default page before testing externally.

### 5. Configured DNS on Cloudflare

![Cloudflare DNS records](screenshots/cloudflare-dns-records.png)

Created an A record pointing `girreilias.com` to the EC2 public IP, and a CNAME record for `www` pointing back to the root domain.

![Cloudflare domain protected](screenshots/cloudflare-domain-protected.png)

Confirmation that the domain is active and being managed through Cloudflare.

### 6. Verified the Live Site

![Browser showing NGINX welcome page](screenshots/browser-nginx-test.png)

Visiting the EC2 public IP in the browser confirms NGINX is successfully installed and serving traffic.

---

## Commands Used

### Connecting to the EC2 Instance
```
chmod 400 "Nginx-networking-key.pem"
ssh -i "Nginx-networking-key.pem" ec2-user@<ec2-public-dns>
```

### Installing and Managing NGINX
```
sudo yum update -y
sudo dnf install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl status nginx
```

### Verifying NGINX Locally
```
curl http://localhost
sudo ss -tlnp | grep :80
sudo systemctl status firewalld
```

### Pushing to GitHub
```
git init
git remote add origin git@github.com:G-ilias/Devops-Nginx-Site.git
git add .
git commit -m "first commit"
git branch -M main
git push -u origin main
```

---

## Challenges & How I Solved Them

- **SSH "Permission denied (publickey)" error** — my SSH key wasn't loaded into the agent. Fixed by running `ssh-add` on my key and confirming it was added to my GitHub/AWS account correctly.
- **EC2 public IP changed unexpectedly** — learned that EC2 assigns a new public IP every time an instance is stopped and restarted (unless an Elastic IP is attached). Solved by always re-checking the current public IP/DNS from the console before connecting.
- **Browser couldn't load the site by IP alone** — typing just the IP address without `http://` caused the browser to default to HTTPS on port 443, which wasn't configured. Solved by explicitly typing `http://<ip>`.

---

## Result

A fully functional cloud-hosted website with:
- Public accessibility via both IP and custom domain
- Proper NGINX server configuration
- DNS correctly routing traffic through Cloudflare

---





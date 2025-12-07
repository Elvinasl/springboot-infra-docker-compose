# Deployment Guide: Java Spring Boot + Postgres + Nginx (Docker Compose)

This guide documents the complete process to deploy this application to a fresh Ubuntu VPS using Docker Compose and GitHub Actions, with Cloudflare as the SSL/DNS provider.

**Prerequisites**
- VPS: Ubuntu Server (with Docker pre-installed or installed manually).
- Domain: Managed via Cloudflare.
- Docker Hub: Account for storing private images.
- Local Machine: SSH Key pair generated for deployment.

**The Strategy**
Instead of building the code on your VPS (which wastes CPU/RAM), we will:
- Build the Docker image inside GitHub Actions.
- Push the image to the GitHub Container Registry (GHCR) (it's free and private).
- SSH into your VPS to pull the new image and restart the containers.

## Part 1: VPS Setup (One-Time)
Goal: Secure the server, create a deployment user, and prepare directories.

### 1. SSH into the server as root
```
ssh root@YOUR_VPS_IP
```

Verify Docker & Enable Auto-Start Ensure Docker starts automatically if the server reboots.
```
systemctl enable --now docker
```

### 2. Create the deployer user
We avoid using root for deployment. This user will handle Docker commands.
```
# Create user
adduser deployer

# Add to docker group (allows running docker without sudo)
usermod -aG docker deployer

# Switch to the new user to test permissions
su - deployer
docker ps # Should not ask for password and show empty list
exit # Go back to root
```
### 3. Setup SSH Access for GitHub Actions
We need an SSH key pair. GitHub Actions will hold the Private Key, and the VPS will hold the Public Key.


On your Local Machine:
``` 
ssh-keygen -t ed25519 -C "NAME_OF_YOUR_VPS_KEY" -f ~/.ssh/NAME_OF_YOUR_VPS_KEY
```

Copy:
``` 
# Copy the PUBLIC key content
cat ~/.ssh/NAME_OF_YOUR_VPS_KEY.pub
```

On the VPS (as root):
``` 
# Switch to deployer
su - deployer

# Create ssh directory
mkdir -p ~/.ssh
chmod 700 ~/.ssh

# Add the public key
nano ~/.ssh/authorized_keys
# PASTE the content from your local machine here. Save and Exit (Ctrl+O, Enter, Ctrl+X).

# Secure the file
chmod 600 ~/.ssh/authorized_keys

# Exit back to root
exit
```

### 4. Setup Firewall (UFW)
We block all ports except SSH, HTTP, and HTTPS. Crucially, we block Postgres (5432) from the outside world.
``` 
ufw allow ssh
ufw allow 80
ufw allow 443
ufw enable
# Type 'y' to confirm 
```

### 5. Disable Password Authentication (Security) 
Prevent brute-force attacks by disabling password login for everyone. Only SSH keys will work.

On the VPS (as root):
```bash 
# Backup config
cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak

# Disable Password Auth
sed -i 's/#PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config
sed -i 's/PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config

# Disable Root Login via Password (optional but recommended)
sed -i 's/PermitRootLogin yes/PermitRootLogin prohibit-password/' /etc/ssh/sshd_config

# Restart SSH Service to apply changes
systemctl restart ssh
```

**Warning: Ensure your SSH key works before closing your current session!**

### 6. Prepare Project Directory & Secrets
Create the folder structure and the .env file that holds production secrets.
``` 
# Switch to deployer
su - deployer

# Create app directory
mkdir -p ~/my-app

# Create .env file
nano ~/my-app/.env 
```

Content of `.env`:
```
DB_USER=postgres
DB_PASSWORD=YourStrongPasswordHere
```

Secure the .env file:
``` 
chmod 600 ~/my-app/.env
```

## Part 2: Project Infrastructure Files
Ensure these files exist in your Git repository.
### 1. `docker-compose.prod.yml` (you can do similar with dev)

Located in project root.
Example:
```yaml
services:
  # --- The Java Application ---
  my-application-name-app:
    # REPLACE with your actual Docker Hub username/repo
    image: DOCKER_HUB_USERNAME/my-application-name-api:latest
    container_name: my-application-name-app
    restart: always
    environment:
      SPRING_PROFILES_ACTIVE: remote
      SERVER_PORT: 8080
      # Connects to 'my-application-name-postgres' service defined below
      SPRING_DATASOURCE_URL: jdbc:postgresql://my-application-name-postgres:5432/DESIRED_DATABASE_NAME_HERE
      SPRING_DATASOURCE_USERNAME: ${DB_USER}
      SPRING_DATASOURCE_PASSWORD: ${DB_PASSWORD}
      LOGGING_LEVEL_SQL: info
      LOGGING_LEVEL_ORG_SPRINGFRAMEWORK_SECURITY: info
    depends_on:
      - my-application-name-postgres
    networks:
      - my-application-name-network

  # --- Nginx Reverse Proxy ---
  nginx:
    image: nginx:alpine
    container_name: nginx-proxy
    restart: always
    ports:
      - "80:80" # Expose only port 80
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d
    depends_on:
      - my-application-name-app
    networks:
      - my-application-name-network

  # --- Database ---
  my-application-name-postgres:
    image: 'postgres:17.5-alpine'
    container_name: my-application-name-postgres
    restart: always
    environment:
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: DESIRED_DATABASE_NAME_HERE
    volumes:
      - postgres_prod_data:/var/lib/postgresql/data
    networks:
      - my-application-name-network

networks:
  my-application-name-network:
    name: my-application-name-network

volumes:
  postgres_prod_data:
```

### 2. Nginx Config
Located in `nginx/conf.d/app.conf`

```
server {
    listen 80;
    server_name api.exampledomain.com; # REPLACE with your domain

    location / {
        proxy_pass http://my-application-name-app:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### 3. GitHub Workflow
Located in `.github/workflows/deploy.yml`

```yaml
name: Deploy to Production

on:
  push:
    tags:
      - "prod*"

env:
  IMAGE_NAME: DOCKER_HUB_USERNAME/my-application-name-api:latest

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up JDK 21
        uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'temurin'

      - name: Build JAR
        run: ./gradlew -Premote bootJar -x test

      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: DOCKER_HUB_USERNAME
          password: ${{ secrets.DOCKER_WRITE }}

      - name: Build & Push Image
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ env.IMAGE_NAME }}

      - name: Copy Configs to VPS
        uses: appleboy/scp-action@master
        with:
          host: ${{ secrets.VPS_HOST }}
          username: ${{ secrets.VPS_USER }}
          key: ${{ secrets.VPS_SSH_KEY }}
          source: "docker-compose.prod.yml,nginx"
          target: "~/my-app/"

      - name: Deploy via SSH
        uses: appleboy/ssh-action@v1.0.0
        with:
          host: ${{ secrets.VPS_HOST }}
          username: ${{ secrets.VPS_USER }}
          key: ${{ secrets.VPS_SSH_KEY }}
          script: |
            mkdir -p ~/my-app
            cd ~/my-app
            # Normalize filename
            mv docker-compose.prod.yml docker-compose.yml 2>/dev/null || true
            
            # Pull & Restart
            echo "${{ secrets.DOCKER_READ_ONLY }}" | docker login -u DOCKER_HUB_USERNAME --password-stdin
            docker compose pull
            docker compose up -d --remove-orphans
            docker logout
            docker image prune -f
```

## Part 3: Configuration & Secrets
### 1. GitHub Secrets
Go to Settings > Secrets and variables > Actions and add:

`VPS_HOST` - The Public IP of your VPS.

`VPS_USER` - deployer

`VPS_SSH_KEY` - The Private Key content (from ~/.ssh/vps_deploy_key).

`DOCKER_WRITE` - Docker Hub Access Token (Read/Write).

`DOCKER_READ_ONLY` - Docker Hub Access Token (Read Only) or same as above.

### 2. Cloudflare Configuration (Important)
Since we are using Nginx on Port 80, we rely on Cloudflare for SSL.

- DNS: Create an A record pointing to your VPS IP. Ensure Proxy status is Proxied (Orange Cloud).
- SSL/TLS > Overview: Set encryption mode to Flexible.
- SSL/TLS > Edge Certificates: Enable Always Use HTTPS.

## Part 4: How to Deploy
1. Commit your changes.
2. Create a tag starting with prod:
```bash
git push && git tag prod-v1.0 && git push origin prod-v1.0
```
3. Watch the Action tab in GitHub.
4. Once finished, your API is live at https://api.exampledomain.com


# Future Security Improvements
As the project grows, consider these enhancements
- VPS or Secure tunnel to access your applications
- More robust loging system
- Backups (database and disk)
- Disable password auth

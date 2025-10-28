EML AdminTool requires a VPS with Docker and Docker Compose installed. In this tutorial, we assume you already have a VPS running a **Debian-based** operating system. If you want to install EML AdminTool on your local Mac or Windows machine, please see the end of this document.

If you want to install EML AdminTool for development purposes, you can clone the repository and run it locally.

> [!IMPORTANT]
> We don't provide support for Docker installation and Web server configuration. This guide is only a brief overview of the installation process. If you need help, please refer to the official Docker documentation or your VPS provider's documentation.

# VPS requirements

|                 | Minimum         | Recommended       |
|-----------------|-----------------|-------------------|
| CPU             | 2 cores, 2 GHz  | 4 cores, 2 GHz    |
| RAM             | 2 GB            | 4 GB              |
| Storage         | 25 GB           | 40 GB             |

> [!NOTE]
> The requirements above are based on Ubuntu 20.04 LTS. Debian can be used with lower specifications.

> [!WARNING]
> Launchers can make many requests to EML AdminTool. If your Minecraft server doesn't have a lot of players, you can use a VPS with low requirements. However, if you have a lot of players, you should use a VPS with high requirements, to avoid any performance issues or crashes.

# Docker installation

You need to install Docker Engine and Docker Compose on your VPS. The following steps will guide you through the installation process.

###### The following is taken from the official Docker documentation.

## Prerequisites

### Firewall limitations

> [!WARNING]
> Before you install Docker, make sure you consider the following security implications and firewall incompatibilities.

* If you use `ufw` or `firewalld` to manage firewall settings, be aware that when you expose container ports using Docker, these ports bypass your firewall rules. For more information, refer to [Docker and ufw](https://docs.docker.com/engine/network/packet-filtering-firewalls/#docker-and-ufw).
* Docker is only compatible with `iptables-nft` and `iptables-legacy`. Firewall rules created with `nft` are not supported on a system with Docker installed. Make sure that any firewall rulesets you use are created with `iptables` or `ip6tables`, and that you add them to the `DOCKER-USER` chain, see [Packet filtering and firewalls](https://docs.docker.com/engine/network/packet-filtering-firewalls/).

### OS requirements

To install Docker Engine, you need the 64-bit version of Debian 11 (or later) or Ubuntu 20.04 (or later).

### Uninstall old versions

Before you can install Docker Engine, you need to uninstall any conflicting packages.

Your Linux distribution may provide unofficial Docker packages, which may conflict with the official packages provided by Docker. You must uninstall these packages before you install the official version of Docker Engine.

The unofficial packages to uninstall are:
* `docker.io`
* `docker-compose`
* `docker-compose-v2`
* `docker-doc`
* `podman-docker`

Moreover, Docker Engine depends on `containerd` and `runc`. Docker Engine bundles these dependencies as one bundle: `containerd.io`. If you have installed the `containerd` or `runc` previously, uninstall them to avoid conflicts with the versions bundled with Docker Engine.

Run the following command to uninstall all conflicting packages:

```bash
for pkg in docker.io docker-doc docker-compose podman-docker containerd runc; do sudo apt-get remove $pkg; done
```

`apt-get` might report that you have none of these packages installed.

Images, containers, volumes, and networks stored in `/var/lib/docker/` aren't automatically removed when you uninstall Docker. If you want to start with a clean installation, and prefer to clean up any existing data, read [Uninstall Docker Engine](https://docs.docker.com/engine/install/debian/#uninstall-docker-engine).

## Installation

Before you install Docker Engine for the first time on a new host machine, you need to set up the Docker `apt` repository. Afterward, you can install and update Docker from the repository.

### Set up Docker's `apt` repository

Run the following commands to set up the Docker `apt` repository:

```bash
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
# for Debian or Kali
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
# for Ubuntu
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```

>[!NOTE]
> If you use a derivative distribution, such as Kali Linux, you may need to substitute the part of this command that's expected to print the version codename:
> ```bash
> (. /etc/os-release && echo "$VERSION_CODENAME")
> ```
> Replace this part with the codename of the corresponding Debian release, such as `bookworm`.

### Install the Docker packages

To install the latest version, run:

```bash
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### Verify the installation

To verify that Docker Engine is installed correctly, run the following command:

```bash
sudo docker run hello-world
```

This command downloads a test image and runs it in a container. When the container runs, it prints a confirmation message and exits.

You have now successfully installed and started Docker Engine.

# EML AdminTool installation

## Installation

To install EML AdminTool, run the following commands:

```bash
# with wget
wget -qO- https://raw.githubusercontent.com/Electron-Minecraft-Launcher/EML-AdminTool-v2/main/.github/scripts/eml-admintool@2.0.0-beta.3 | bash
# with curl
curl -sSL https://raw.githubusercontent.com/Electron-Minecraft-Launcher/EML-AdminTool-v2/main/.github/scripts/eml-admintool@2.0.0-beta.3 | bash
```

> [!NOTE]
> The script will install EML AdminTool v2.0.0-beta.3. If you want to install a different version, replace `@2.0.0-beta.3` with the desired version tag.

EML AdminTool is now available at `http://localhost:8080/` from your VPS or `http://<your-vps-ip-address>:8080/` from any computer. For the moment, we recommend using it only on your local network, as it is not set up and secured with HTTPS yet.

> [!WARNING]
> Currently, EML AdminTool is not secured: anyone who knows the URL can access it and set up the admin account. Make sure to set up EML AdminTool on a private network, or use a firewall to restrict access to it (or at least, configure EML AdminTool very quickly).

## Setup

To set up EML AdminTool, you need to use a computer with a web browser.

Open the EML AdminTool web interface by navigating to `http://<your-vps-ip-address>:3000/` in your web browser. You should be automatically redirected to the setup page.

### Step 1: Choose language

Select your preferred language from the dropdown menu. EML AdminTool supports multiple languages, and you can change it later in the settings.

![Setup page, step 1](./setup1.png)

If your language is not available, you can contribute to the translation by following [this guide](https://github.com/Electron-Minecraft-Launcher/EML-AdminTool-v2?tab=readme-ov-file#translation).

### Step 2: Generate a database password

On the second step, you need to generate a database password. This password will be used to connect EML AdminTool to its database. You don't need to remember this password, as it will be stored securely in the configuration file.

Usually, you should use the "Generate" button to create a strong password. However, in some (rare) cases, you might want to access the database directly, for example, to run queries or backups. In this case, you can enter your own password. Make sure to remember it, as you will need it later.

![Setup page, step 2](./setup2.png)

## Step 3: Create an admin account

On the third step, you need to create an admin account. This account will be used to manage EML AdminTool settings and other users. The admin account username will also be used to name your EML AdminTool instance: very often, it will be the same as your **Minecraft Server name**.

![Setup page, step 3](./setup3.png)

You can now log in to EML AdminTool using the admin account you just created.

# Web server configuration (optional)

###### This is a brief overview of how to set up a web server to access EML AdminTool from a domain name or use HTTPS. For more information, please refer to official documentations.

Currently, EML AdminTool is accessible from `http://<your-vps-ip-address>:3000/`. If you want to access it from a domain name, or if you want to use HTTPS, you need to set up a web server.

We recommend using NGINX (or Apache) as a reverse proxy to handle HTTPS and forward requests to the EML AdminTool instance.

We assume you already have bought a domain name and set up DNS records to point to your VPS IP address. Please refer to your domain registrar's documentation for more information on how to set up DNS records.

## With NGINX

### Install NGINX

To install Nginx, run the following command:

```bash
sudo apt-get install nginx
```

### Configure NGINX

Default Nginx configuration file is located at `/etc/nginx/sites-available/default`. Edit this file to configure Nginx as a reverse proxy for EML AdminTool:

```nginx
server {
  listen 80;
  server_name your-domain.com; # Replace with your domain name

  location / {
    proxy_pass http://localhost:3000;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
    proxy_set_header Host $host;
    proxy_cache_bypass $http_upgrade;
  }
}
```

To enable the configuration, create a symbolic link to the `sites-enabled` directory:

```bash
sudo ln -s /etc/nginx/sites-available/default /etc/nginx/sites-enabled/
```

### Test and restart NGINX

After you have configured NGINX, test the configuration for syntax errors:

```bash
sudo nginx -t
```

If the test is successful, restart NGINX to apply the changes:

```bash
sudo systemctl restart nginx
```

## With Apache

### Install Apache

To install Apache, run the following command:

```bash
sudo apt-get install apache2
```

### Enable required Apache modules

```bash
sudo a2enmod rewrite
sudo a2enmod proxy
sudo a2enmod proxy_http
```

### Configure Apache

Default Apache configuration file is located at `/etc/apache2/sites-available/000-default.conf`. Edit this file to configure Apache as a reverse proxy for EML AdminTool:

```apache
<VirtualHost *:80>
  ServerName your-domain.com # Replace with your domain name

  ProxyPreserveHost On
  ProxyRequests On
  ProxyPass / http://localhost:3000
  ProxyPassReverse / http://localhost:3000
</VirtualHost>
```

To enable the configuration, run the following command:

```bash
sudo a2ensite 000-default.conf
```

### Test and restart Apache

```bash
sudo apachectl configtest
```

If the test is successful, restart Apache to apply the changes:

```bash
sudo systemctl restart apache2
```

## Enable HTTPS (optional but recommended)

To enable HTTPS, you can use [Let's Encrypt](https://letsencrypt.org/) to obtain a free SSL certificate. In this section, we will show you how to install Certbot and obtain a free SSL certificate for your domain.

### Install Certbot

To install Certbot, run the following command:

```bash
# for NGINX
sudo apt-get install certbot python3-certbot-nginx
# for Apache
sudo apt-get install certbot python3-certbot-apache
```

### Obtain an SSL certificate

To obtain an SSL certificate, run the following command:

```bash
# for NGINX
sudo certbot --nginx -d your-domain.com # Replace with your domain name
# for Apache
sudo certbot --apache -d your-domain.com # Replace with your domain name
```

This command will automatically configure NGINX or Apache to use the SSL certificate and redirect HTTP traffic to HTTPS.

### Test the SSL certificate renewal

To test the SSL certificate renewal, you can run the following command:

```bash
sudo certbot renew --dry-run
```

This command will simulate the renewal process and let you know if there are any issues that need to be addressed.

---

# Install EML AdminTool on Mac or Windows

1. Install [Docker Desktop](https://www.docker.com/products/docker-desktop/).

If you are using Mac:

2. See [EML AdminTool installation](#eml-admintool-installation).

If you are using Windows:

2. Go to [Releases](https://github.com/Electron-Minecraft-Launcher/EML-AdminTool-v2/releases) and download the `docker-compose.prod.yml` asset from the latest release. You have to store it in an empty directory (e.g., `C:\Users\<YourUsername>\.eml\admintool\docker-compose.prod.yml`). Do not delete this file after installation, as it is required to run EML AdminTool.

3. Open a terminal and navigate to the directory where you saved the `docker-compose.prod.yml` file. Run the following command to start EML AdminTool:

```bash
docker-compose -f docker-compose.prod.yml up -d
```

You can access EML AdminTool by going to `http://localhost:8080` in your web browser.
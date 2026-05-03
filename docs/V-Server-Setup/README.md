# V-Server Setup

## Overview

Use this guide to set up a V-Server with secure SSH access, NGINX, and Git/GitHub integration.

The setup includes:

- Use SSH access with a local SSH key
- Disable password login after SSH key authentication works
- Configure Git on the server
- Create a dedicated SSH key for GitHub access from the server
- Install NGINX
- Serve a custom HTML page as the entry page
- Validate and test the setup

> [!IMPORTANT]
> Replace all placeholders such as `<server-user>`, `<server-ip>`, `<your-name>`, and `<your-email>` with your own data.

---

## Table of Contents

1. [Project Goal](#project-goal)
2. [Server Access](#server-access)
3. [SSH Key Generate and Authentication](#ssh-key-generate-and-authentication)
4. [Disable Password Login](#disable-password-login)
5. [Git Configuration](#git-configuration)
6. [GitHub SSH Key on the Server](#github-ssh-key-on-the-server)
7. [NGINX Installation](#nginx-installation)
8. [Custom NGINX Configuration](#custom-nginx-configuration)
9. [Testing](#testing)

---

## Project Goal

Prepare the V-Server so that:

- SSH login with a key works
- Password-based SSH login is disabled
- NGINX is installed and running
- A custom HTML page appears as the entry point
- Git is configured correctly
- GitHub access from the server works via SSH

---

## Server Access

Access the server with:

```bash
ssh <server-user>@<server-ip>
```

---

## SSH Key Generate and Authentication

1. Generate a new SSH key pair on your local computer:

```bash
ssh-keygen -t ed25519
```

2. Accept the default save path by pressing `Enter`.

Example default path:

```bash
~/.ssh/id_ed25519
```

The command creates two files:

```bash
~/.ssh/id_ed25519
~/.ssh/id_ed25519.pub
```

> [!WARNING]
> Keep `id_ed25519` private. Never share it and never upload it to GitHub.

3. Use `id_ed25519.pub` as the public key and copy it to the server.

```bash
cat ~/.ssh/id_ed25519.pub
```

4. Add the public key to the server user's `authorized_keys` file so that SSH login with a key works.

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub <server-user>@<server-ip>
```

5. If `ssh-copy-id` is not available, copy the public key manually.

Test SSH key login with:

```bash
ssh -i ~/.ssh/id_ed25519 <server-user>@<server-ip>
```

> [!NOTE]
> Generate the SSH key pair for V-Server access on your local computer, not on the server.

---

## Disable Password Login

Disable password authentication only after SSH key authentication works.

1. Edit the SSH daemon configuration file:

```text
/etc/ssh/sshd_config
```

2.Use these settings:

```conf
PubkeyAuthentication yes
PasswordAuthentication no
ChallengeResponseAuthentication no
UsePAM no
```

3. Check the configuration after editing:

```bash
sudo sshd -t
```

4. Restart the SSH service:

```bash
sudo systemctl restart ssh
```

5. Test password login explicitly:

> [!NOTE]
> Run this command from the mashine you try to login into your server.

```bash
ssh -o PubkeyAuthentication=no <server-user>@<server-ip>
```

Expected result: access denied.

> [!CAUTION]
> Keep an active SSH session open while changing SSH settings, so you can fix mistakes without locking yourself out.

---

## Git Configuration

Configure Git globally on the server so that commits and repository actions use the correct identity.

1. Use these commands:

```bash
git config --global user.name "<your-name>"
git config --global user.email "<your-email>"
```

2. Verify the configuration:

```bash
git config --global --list
```

Expected output:

```text
user.name=<your-name>
user.email=<your-email>
```

---

## GitHub SSH Key on the Server

Create a separate SSH key pair directly on the server so the server can interact with GitHub repositories.

1. Use this command:

```bash
ssh-keygen -t ed25519 -C "<your-email>"
```

2. Use a dedicated filename, for example:

```text
~/.ssh/id_ed25519_github
```

3. Display the public key:

```bash
cat ~/.ssh/id_ed25519_github.pub
```

4. Add the public key in GitHub under:

- **Settings**
- **SSH and GPG keys**
- **New SSH key**

5. Optional SSH client configuration on the server:

```conf
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_github
    IdentitiesOnly yes
```

Store this configuration in:

```text
~/.ssh/config
```

6. Set the correct permissions:

```bash
chmod 600 ~/.ssh/config
```

7. Test GitHub SSH access:

```bash
ssh -T git@github.com
```

> [!TIP]
> On the first connection, type `yes` when GitHub asks for host confirmation. This adds GitHub to `known_hosts`.

---

## NGINX Installation

1. Install NGINX on the server:

```bash
sudo apt update
sudo apt install nginx -y
```

2. Check the service status:

```bash
sudo systemctl status nginx
```

---

## Custom NGINX Configuration

1. Create a custom web root directory for the alternative HTML page:

```text
/var/www/alternatives
```

2. Store the custom start page here:

```text
/var/www/alternatives/index.html
```

3. Create a separate NGINX configuration file here:

```text
/etc/nginx/sites-enabled/alternatives
```

4. Use a dedicated `server` block that serves the custom HTML page as the entry point on **port 80**.

Example structure:

```nginx
server {
    listen 80;
    listen [::]:80;

    root /var/www/alternatives;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

### Explanation

- `listen 80;` serves the site on the standard HTTP port
- `listen [::]:80;` enables the same for IPv6
- `root /var/www/alternatives;` sets the web root directory
- `index index.html;` defines the entry page
- `try_files $uri $uri/ =404;` returns `404 Not Found` if a requested file does not exist

Open the custom HTML page directly in the browser:

```text
http://<server-ip>
```

### Validation

1. Test the NGINX configuration:

```bash
sudo nginx -t
```

2. Reload NGINX if the configuration is valid:

```bash
sudo systemctl reload nginx
```

Or restart NGINX:

```bash
sudo systemctl restart nginx
```

---

## Testing

Complete these checks before submission:

### 1. Test SSH login with key

```bash
ssh -i ~/.ssh/id_ed25519 <server-user>@<server-ip>
```

### 2. Test that password login does not work

```bash
ssh -o PubkeyAuthentication=no <server-user>@<server-ip>
```

### 3. Validate NGINX configuration

```bash
sudo nginx -t
```

### 4. Reload NGINX

```bash
sudo systemctl reload nginx
```

### 5. Test the web page in the browser

Open:

```text
http://<server-ip>
```

Expected result:

- NGINX is reachable
- The custom HTML page appears as the entry page

### 6. Test GitHub SSH access from the server

```bash
ssh -T git@github.com
```

---

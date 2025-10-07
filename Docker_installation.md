# 🐳 Install Docker Engine using the APT Repository

Before installing Docker Engine for the first time on a new host machine, you need to **set up the Docker APT repository**.  
Afterward, you can install and update Docker easily from this repository.

---

## ⚙️ Step 1: Add Docker’s official GPG key

```bash
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

---

## 🧩 Step 2: Add the Docker repository to APT sources

```bash
echo   "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu   $(. /etc/os-release && echo \"${UBUNTU_CODENAME:-$VERSION_CODENAME}\") stable" |   sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
```

---

## 🐋 Step 3: Install the Docker Packages

### 🔹 Install the latest version
```bash
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

> **Note:**  
> - The Docker service starts automatically after installation.

---

### 🧭 Verify Docker Service Status
Check if Docker is running:
```bash
sudo systemctl status docker
```

If the service is not running, start it manually:
```bash
sudo systemctl start docker
```

---

✅ **You have successfully installed Docker Engine on Ubuntu!**

---

### 📝 Notes
- These commands are for **Ubuntu**-based systems.
- Run all commands with **sudo** privileges.
- Always refer to official [Docker Documentation](https://docs.docker.com/engine/install/ubuntu/) for the latest updates.

---

**Author:** Sumit Patidar  
**Project:** Docker Installation Guide  
**Date:** October 2025  

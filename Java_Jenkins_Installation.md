# ☕ Installation of Java and Jenkins Setup

Jenkins requires Java to run, yet not all Linux distributions include Java by default.  
Additionally, not all Java versions are compatible with Jenkins.

There are multiple Java implementations you can use. **OpenJDK** is the most popular one — we will use it in this guide.

---

## ⚙️ Step 1: Install OpenJDK 21

Update the Debian APT repositories, install **OpenJDK 21**, and verify the installation.

```bash
sudo apt update
sudo apt install fontconfig openjdk-21-jre
java -version
```

Example output:

```
openjdk version "21.0.3" 2024-04-16
OpenJDK Runtime Environment (build 21.0.3+11-Debian-2)
OpenJDK 64-Bit Server VM (build 21.0.3+11-Debian-2, mixed mode, sharing)
```

> 💡 **Note:** On Debian/Ubuntu, it is strongly recommended to install Java **before Jenkins**.  
> If Jenkins is installed first and Java is added later, the Jenkins service may fail to start with:
>
> ```bash
> jenkins: failed to find a valid Java installation
> ```
>
> Installing Java first ensures the environment is fully initialized and avoids this issue.

---

## 🧩 Step 2: Install Jenkins (LTS Version)

A **Long Term Support (LTS)** release is chosen every 12 weeks from the stream of regular releases as the stable release for that period.  
It can be installed from the **debian-stable** apt repository.

Run the following commands:

```bash
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc   https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key

echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]"   https://pkg.jenkins.io/debian-stable binary/ | sudo tee   /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt update
sudo apt install jenkins
```

---

✅ **Jenkins and Java are now installed successfully!**  
You can start the Jenkins service and access it on port `8080` by default.

---

**Author:** Sumit Patidar  
**Project:** Java and Jenkins Installation Guide  
**Date:** October 2025  

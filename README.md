# 🚀 Docker Setup & Nginx Deployment on AWS EC2 (Amazon Linux)

This project demonstrates how to **install Docker on an AWS EC2 Amazon Linux instance**, deploy **Nginx containers**, expose them on multiple ports, and manage Docker images and containers. It is **beginner-friendly**, **interview-ready**, and suitable for **Cloud / DevOps freshers**.

---

## 📌 Project Overview (Interview Explanation)

In this project, I launched an **Amazon Linux EC2 instance**, installed **Docker**, pulled the official **Nginx image** from Docker Hub, and ran multiple containers mapped to different host ports (80, 1000, 2000). This demonstrates my understanding of:

* EC2 instance setup
* Linux package management
* Docker installation & service management
* Container lifecycle (run, stop, start, remove)
* Port mapping & security groups
* Accessing applications via public IP

---

## 🛠️ Technologies Used

* **AWS EC2** (t3.micro)
* **Amazon Linux**
* **Docker**
* **Nginx**
* **Linux CLI**

---

## 🔹 Step 1: Launch EC2 Instance

* **OS**: Amazon Linux
* **Instance Type**: t3.micro
* **Key Pair**: docker.pem
* **Security Group**:

  * SSH → Port 22
  * HTTP → Port 80
  * Custom TCP → Ports 1000, 2000

📸 *Screenshot Placeholder: EC2 instance running* <img width="1919" height="825" alt="Screenshot 2025-12-14 202502" src="https://github.com/user-attachments/assets/ba5387fe-fa47-4f98-b43b-18e982c200f8" />


```
[SCREENSHOT: EC2 Dashboard - Instance Running]
```

---

## 🔹 Step 2: Connect to EC2 via SSH

```bash
ssh -i docker.pem ec2-user@<PUBLIC-IP>
```

📸 *Screenshot Placeholder: SSH login success*

```
[SCREENSHOT: SSH Terminal Connected] <img width="1634" height="504" alt="Screenshot 2025-12-14 202936" src="https://github.com/user-attachments/assets/34ca0709-3270-46d4-991a-ea5e539a2099" />


```

---

## 🔹 Step 3: Install Docker

```bash
sudo yum update -y
sudo yum install docker -y
docker --version
```

Start and enable Docker service:

```bash
sudo systemctl start docker
sudo systemctl enable docker
```

📸 *Screenshot Placeholder: Docker version output*

```
[SCREENSHOT: Docker Version] <img width="1631" height="866" alt="image" src="https://github.com/user-attachments/assets/f2a1d16e-c54d-4a4e-b039-6429f3600d2b" />

```

---

## 🔹 Step 4: Verify Docker Status

```bash
docker --version
sudo systemctl status docker
```

📸 *Screenshot Placeholder: Docker service active*

```
[SCREENSHOT: Docker Service Status] <img width="1918" height="407" alt="image" src="https://github.com/user-attachments/assets/413e35b8-1777-4c00-bd09-06fe8a6c3e05" />

```

---

## 🔹 Step 5: List Docker Images

```bash
sudo docker images
```

📸 *Screenshot Placeholder: Docker images list*

```
[SCREENSHOT: Docker Images] <img width="1918" height="172" alt="image" src="https://github.com/user-attachments/assets/bbb5a33b-ee19-43df-b922-42ae620d82e2" />

```

---

## 🔹 Step 6: Docker Login

```bash
sudo docker login
```

* **Username**: vishalshinde04
* **Password**: (do NOT store passwords in README files)

📌 **Security Best Practice**: Never commit usernames/passwords to GitHub. Use Docker credential helpers or environment-based auth.

---
<img width="978" height="167" alt="image" src="https://github.com/user-attachments/assets/60bc3dc4-914e-4053-9acc-1185fd544f1f" />

## 🔹 Step 7: Pull Nginx Image

```bash
sudo docker pull nginx
```

Verify:

```bash
sudo docker images
```

📸 *Screenshot Placeholder: Nginx image pulled*

```
[SCREENSHOT: Nginx Docker Image]
```

---

## 🔹 Step 8: Run Nginx Containers on Multiple Ports

### Update Security Group – Inbound Rules

Allow:

* Port 80
* Port 1000
* Port 2000

### Run Containers

```bash
sudo docker run -d -p 80:80 nginx <img width="1713" height="493" alt="Screenshot 2025-12-14 194059" src="https://github.com/user-attachments/assets/8a71e525-e674-4f90-9ad2-ecb2f61005d8" />

sudo docker run -d -p 1000:80 nginx <img width="1710" height="527" alt="Screenshot 2025-12-14 194110" src="https://github.com/user-attachments/assets/a8504142-5164-4de5-8fbc-db5c575c41cf" />

sudo docker run -d -p 2000:80 nginx <img width="1710" height="760" alt="Screenshot 2025-12-14 194139" src="https://github.com/user-attachments/assets/3f14b9f6-cb80-4a09-98ad-d4b3ed97c354" />

```

📸 *Screenshot Placeholder: Running containers*

```
[SCREENSHOT: Docker Containers Running]
```

---

## 🔹 Step 9: List Running Containers

```bash
sudo docker container ls
```

---

## 🔹 Step 10: Access Application in Browser

Use EC2 **Public IP**:

* [http://44.213.71.254](http://44.213.71.254)
* [http://44.213.71.254:1000](http://44.213.71.254:1000)
* [http://44.213.71.254:2000](http://44.213.71.254:2000)

📸 *Screenshot Placeholder: Nginx Welcome Page*

```
[SCREENSHOT: Nginx Welcome Page on Port 80 / 1000 / 2000]
```

---

## 🔹 Step 11: Stop & Start Containers

```bash
sudo docker container stop a2b1e8ac1c59
sudo docker container start a2b1e8ac1c59
```

---

## 🔹 Step 12: Remove Containers & Images

Stop running containers first:

```bash
sudo docker container stop <container-id>
```

Remove image:

```bash
sudo docker rmi nginx
```

Force remove (if image is still in use):

```bash
sudo docker rmi nginx -f
```

📌 *Interview Note*: Docker will not remove an image if it is used by a running container unless `-f` is used.

---

## 🏁 Final Outcome

✔ Docker installed successfully on EC2
✔ Nginx running on multiple ports (80, 1000, 2000)
✔ Application accessible via public IP
✔ Strong hands-on Docker & AWS fundamentals

---

### ⭐ Author

**Vishal Shinde**
AWS Certified | Cloud & DevOps Fresher

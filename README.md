# 🐳 Dockerized React Quiz Application on AWS EC2

**Original React Quiz Application:** Created by **Learn with Sumit**
This repository focuses on the **Dockerization, containerization, and cloud deployment** of the original project. The application source code belongs to the original author, while the DevOps implementation and deployment were completed by me as part of my learning journey.

---
<img src="https://media.licdn.com/dms/image/v2/D4E22AQFtxNBlNXu0Dg/feedshare-image-high-res/B4EZqEEpNiKkAo-/0/1763152403211?e=1784160000&v=beta&t=NdL5U9JmkUd90Ww4J3jvNK8ILJbi_z1r_TBTdmgvdYI">

## 📌 About the Project

This project demonstrates how to containerize an existing React application using Docker and deploy it on an AWS EC2 instance.

Instead of building the application from scratch, the focus of this repository is learning real-world DevOps practices including:

* Dockerizing a React application
* Multi-stage Docker builds
* Production deployment using Nginx
* Deploying containers on AWS EC2
* Container networking and port mapping
* Debugging deployment issues

---

## 🚀 My Contributions

This repository showcases my DevOps implementation on top of the original React Quiz application.

### ✅ Docker

* Created Dockerfile for the React application
* Implemented multi-stage Docker builds
* Optimized production image size
* Built production-ready Docker image

### ✅ Nginx

* Configured Nginx to serve the production React build
* Exposed application through the appropriate container ports

### ✅ AWS EC2 Deployment

* Launched an EC2 instance
* Installed Docker
* Built and deployed Docker containers
* Configured networking and security groups
* Verified production deployment

### ✅ Troubleshooting

During deployment I learned how to debug:

* Docker build errors
* Port mapping issues
* Container networking
* Image rebuilds
* Production deployment problems

---

## 🛠 Tech Stack

* React.js
* Docker
* Nginx
* AWS EC2
* Linux (Ubuntu)

---

## 📂 Project Structure

```text
.
├── Dockerfile
├── package.json
├── public/
├── src/
└── README.md
```

---

# 🐳 Docker Commands

## Build Image

```bash
docker build -t react-quiz .
```

## Run Container

```bash
docker run -d -p 3000:80 react-quiz
```

---

## Run the Project Locally

Install dependencies

```bash
npm install
```

Start development server

```bash
npm start
```

Open:

```
http://localhost:3000
```

---

## Production Deployment

The application was successfully deployed using:

* Docker
* Nginx
* AWS EC2

---

## 📚 Key Learnings

Through this project I gained hands-on experience with:

* Writing production-ready Dockerfiles
* Multi-stage Docker builds
* Building optimized Docker images
* Running containers
* Port mapping
* Serving React applications with Nginx
* Deploying Docker applications on AWS EC2
* Debugging real-world deployment issues

---

## 🙏 Original Project Credit

The original React Quiz application was created by **Learn with Sumit**.

Original Repository:
https://github.com/learnwithsumit/react-quiz

Original YouTube Tutorial:
https://youtu.be/W3zMJxCUJAA

This repository is intended for educational purposes and demonstrates my Docker and AWS deployment implementation on top of the original application.

---

## 👨‍💻 DevOps Implementation

Dockerization, AWS deployment, Nginx configuration, and infrastructure setup by:

**Shashank Kanade**

GitHub: https://github.com/shashankkanade25

LinkedIn: https://www.linkedin.com/in/shashank-kanade25

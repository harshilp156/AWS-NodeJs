# 🚀 Deploying a Node.js Application on AWS EC2

A hands-on AWS project demonstrating how to deploy a Node.js application on an Ubuntu EC2 instance using GitHub, SSH, and an AWS Elastic IP address.

## 📌 Project Overview

In this project, I deployed a Node.js application on an AWS EC2 instance running Ubuntu.

I configured the EC2 instance, installed the required dependencies, cloned my GitHub repository, configured environment variables, and deployed the application using an Elastic IP address.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| npm | Package management |
| AWS EC2 | Cloud virtual server |
| Ubuntu | Operating system |
| AWS IAM | Identity and access management |
| Git & GitHub | Version control and source code hosting |
| SSH | Secure remote server access |
| Elastic IP | Static public IP address |

---

## 1. Testing the Project Locally

### Step 1: Clone the Repository

```bash
git clone https://github.com/harshilp156/AWS-NodeJs.git
cd AWS-NodeJs
```

### Step 2: Configure Environment Variables

Create a `.env` file in the project directory:

```bash
nano .env
```

Add the following configuration:

```ini
DOMAIN=""
PORT=3000
STATIC_DIR="./client"

PUBLISHABLE_KEY=""
SECRET_KEY=""
```

### Step 3: Install Dependencies and Start the Application

```bash
npm install
npm run start
```

Verify that the application is running locally:

```text
http://localhost:3000
```

---

## 2. Setting Up AWS EC2

### Step 1: Create an IAM User

- Created a new IAM user in the AWS Management Console.
- Added the user to a group named `developer`.
- Assigned the required EC2 permissions to the group.

### Step 2: Launch an EC2 Instance

Configured the following instance settings:

| Configuration | Value |
|---|---|
| Operating System | Ubuntu Server |
| Instance Type | `t3.micro` |
| Authentication | SSH Key Pair |
| Key Pair Format | `.pem` |

Created and downloaded a new SSH key pair.

### Step 3: Configure Security Group

Configured the following inbound rules:

| Type | Port | Purpose |
|---|---:|---|
| SSH | 22 | Remote server access |
| Custom TCP | 3000 | Node.js application access |

---

## 3. Connecting to EC2 Using SSH

### Step 1: Set Permissions for the PEM File

```bash
chmod 400 instance.pem
```

### Step 2: Connect to the EC2 Instance

Replace `<PUBLIC_IP_ADDRESS>` with your EC2 public IP address.

```bash
ssh -i instance.pem ubuntu@<PUBLIC_IP_ADDRESS>
```

Successfully connected to the remote Ubuntu server using SSH.

---

## 4. Configuring Ubuntu

### Step 1: Update Ubuntu Packages

```bash
sudo apt update
sudo apt upgrade -y
```

### Step 2: Install Git

```bash
sudo apt install git -y
```

### Step 3: Install Node.js and npm

Follow the installation guide:

[DigitalOcean – How to Install Node.js on Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-22-04)

### Step 4: Verify Installations

```bash
node -v
npm -v
git --version
```

---

## 5. Deploying the Node.js Application

### Step 1: Clone the GitHub Repository

```bash
git clone https://github.com/harshilp156/AWS-NodeJs.git
cd AWS-NodeJs
```

### Step 2: Configure Environment Variables

Create or edit the `.env` file:

```bash
nano .env
```

Add the required configuration:

```ini
DOMAIN="YOUR_ELASTIC_IP"
PORT=3000
STATIC_DIR="./client"

PUBLISHABLE_KEY=""
SECRET_KEY=""
```

Replace `YOUR_ELASTIC_IP` with your allocated Elastic IP address.

**Note:** Add your actual API keys and secrets locally. Never commit sensitive credentials to GitHub.

### Step 3: Allocate an Elastic IP

1. Open the AWS Management Console.
2. Navigate to **EC2 → Network & Security → Elastic IPs**.
3. Click **Allocate Elastic IP address**.
4. Select the newly allocated Elastic IP.
5. Associate it with your EC2 instance.
6. Use the Elastic IP in your application configuration.

Documentation: [AWS – Elastic IP Addresses](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html)

### Step 4: Install Dependencies

```bash
npm install
```

### Step 5: Start the Application

```bash
npm run start
```

---

## 6. Configuring the Security Group

Updated the EC2 Security Group inbound rules to allow application traffic on port `3000`.

| Type | Protocol | Port | Source |
|---|---|---:|---|
| Custom TCP | TCP | 3000 | Permitted client IPs |

For temporary public testing, you can use:

```text
0.0.0.0/0
```

**Security Note:** Avoid exposing port 3000 publicly in production. A better production configuration is to use Nginx as a reverse proxy and expose HTTP (80) and HTTPS (443).

---

## 7. Accessing the Deployed Application

Once the application is running and the Security Group is configured, access it using your Elastic IP:

```text
http://YOUR_ELASTIC_IP:3000
```

🎉 The Node.js application is now deployed and accessible through AWS EC2!

---

## 🔄 Deployment Workflow

```text
       Local Development
               |
               v
          GitHub Repo
               |
               v
          AWS EC2 Setup
               |
               v
          SSH Connection
               |
               v
       Ubuntu Configuration
               |
               v
      Install Node.js & Git
               |
               v
        Clone Repository
               |
               v
     Configure Environment
               |
               v
      Install Dependencies
               |
               v
       Start Application
               |
               v
    Configure Security Group
               |
               v
       Application Deployed!
```

---

## 🎯 What I Learned

Through this hands-on project, I gained practical experience with:

- Creating and configuring AWS EC2 instances.
- Understanding IAM users, groups, and permissions.
- Connecting to remote Linux servers using SSH.
- Managing Ubuntu packages using `apt`.
- Installing and configuring Node.js and npm.
- Cloning GitHub repositories onto cloud servers.
- Managing application environment variables.
- Allocating and associating AWS Elastic IP addresses.
- Configuring AWS Security Groups and inbound traffic.
- Deploying and accessing a Node.js application on AWS EC2.

---

## 🚀 Future Improvements

I plan to improve this deployment by implementing the following DevOps practices:

- [ ] **PM2:** Manage the Node.js application as a background process and enable automatic restarts.
- [ ] **Nginx:** Configure Nginx as a reverse proxy.
- [ ] **HTTPS:** Enable SSL/TLS certificates using Let's Encrypt.
- [ ] **CI/CD:** Automate application deployment using GitHub Actions.
- [ ] **Monitoring:** Implement application and server monitoring.
- [ ] **Security:** Improve IAM permissions and secure environment variables.

---

## 👨‍💻 Author

**Harshil Patel**

- GitHub: [@harshilp156](https://github.com/harshilp156)
- Project Repository: [AWS-NodeJs](https://github.com/harshilp156/AWS-NodeJs)

---

⭐ If you found this project helpful, consider giving the repository a star!

**Thanks for checking out my project! 🚀**

# Directus Deployment
## Step 1: Create AWS Free Tier Account & Launch EC2 Instance

## Create AWS Account
Follow the official AWS documentation to create your free tier account:
- Visit [AWS Free Tier Setup Guide](https://aws.amazon.com/free)
- Complete the account creation process
- Verify your email and payment details

## Launch EC2 Instance

### 1. Access EC2 Dashboard
Once your AWS account is ready:
- Log in to [AWS Management Console](https://console.aws.amazon.com)
- In the search bar at the top, type **EC2**
- Click on **EC2** to open the EC2 Dashboard

# Directus Deployment### 2. Launch 
Instance
- Click the **Launch Instance** button
- You'll be guided through the instance configuration

### 3. Configure Instance Details

#### Instance Name
```
vegastack-ec2
```

#### Amazon Machine Image (AMI)
- Select **Ubuntu** from the available AMIs
- Choose the latest **Ubuntu Server LTS** version

**What is AMI?**  
An AMI (Amazon Machine Image) is a pre-configured template that contains the operating system and software needed to launch your instance. Think of it as a blueprint for your virtual server.

#### Instance Type
- Keep the default: **t2.micro** or **t3.micro**

**What is Instance Type?**  
Instance type defines the hardware resources (CPU, memory, storage) allocated to your virtual machine. t2.micro/t3.micro provides 1 vCPU and 1GB RAM, sufficient for development and testing.

#### Key Pair (Login Credentials)
- Click **Create new key pair**
- Key pair name: `vegastack-key`
- Key pair type: **RSA**
- Private key file format: **.pem** (for Mac/Linux) or **.ppk** (for Windows/PuTTY)
- Click **Create key pair** - the file will download automatically
- **Save this file securely** on your local PC (you'll need it to connect to the instance)

**What is a Key Pair?**  
A key pair consists of a public key (stored on AWS) and a private key (downloaded to your computer). It's used for secure SSH authentication to connect to your remote server without using passwords.

**Important:** Keep the private key file safe - you cannot download it again, and without it, you won't be able to access your instance.
#### Security Group
- Keep the **default security group** settings

**What is Security Group?**  
A Security Group acts as a virtual firewall that controls incoming and outgoing traffic to your instance. It defines which ports are open and which IP addresses can connect to your server.

**Why it's Important:**  
Security groups protect your instance from unauthorized access. Default settings allow SSH access (port 22) so you can connect to your instance while blocking other potentially vulnerable ports.

### 4. Create Instance
- Review all settings
- Click **Launch Instance** button
- Download the key pair (.pem file) when prompted - **save it securely**

### 5. Verify Instance
- Navigate to **Instances** in EC2 Dashboard
- Wait until instance state shows **Running**
- Note down the **Public IP address**

## ⚠️ Important
**Do NOT terminate this instance** until you receive confirmation on your application review from our team.

---

**Next Step**: Connect to your instance and begin deployment setup.
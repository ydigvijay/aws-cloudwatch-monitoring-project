# AWS CloudWatch Monitoring Project

## 📌 Project Overview

This project demonstrates how to configure monitoring and alerting for an AWS EC2 instance using Amazon CloudWatch and CloudWatch Agent.

The project includes:

* Launching an EC2 Linux instance
* Connecting to the server using SSH (MobaXterm)
* Installing and configuring CloudWatch Agent
* Monitoring EC2 metrics
* Creating CPU Utilization alarms
* Configuring SNS email notifications

This project is useful for beginners learning AWS Cloud Monitoring and DevOps basics.

---

# 🚀 Services Used

| AWS Service       | Purpose                |
| ----------------- | ---------------------- |
| Amazon EC2        | Virtual Linux Server   |
| Amazon CloudWatch | Monitoring and Metrics |
| CloudWatch Agent  | Collect System Metrics |
| Amazon SNS        | Email Notifications    |

---

# 🖥️ Project Architecture

```text
EC2 Instance
      │
      │ CloudWatch Agent
      ▼
Amazon CloudWatch
      │
      │ Alarm Trigger
      ▼
Amazon SNS
      │
      ▼
Email Notification
```

---

# 📋 Prerequisites

Before starting this project:

* AWS Account
* EC2 Linux Instance
* Security Group configured
* Key Pair (.pem file)
* MobaXterm or SSH client
* Internet connection

---

# ⚙️ Step 1 — Launch EC2 Instance

1. Open AWS Console
2. Go to EC2 Dashboard
3. Launch a new Amazon Linux instance
4. Select:

   * Amazon Linux 2023
   * t2.micro (Free Tier)
5. Configure Security Group:

   * SSH (Port 22)
6. Create and download Key Pair
7. Launch instance

---

# 🔐 Step 2 — Connect to EC2 Using MobaXterm

Use SSH to connect:

```bash
ssh -i mykeypair.pem ec2-user@<public-ip>
```

---

# 📦 Step 3 — Update Linux Packages

Run:

```bash
sudo yum update -y
```

---

# ☁️ Step 4 — Install CloudWatch Agent

Install CloudWatch Agent:

```bash
sudo yum install amazon-cloudwatch-agent -y
```

Install collectd package:

```bash
sudo yum install collectd -y
```

---

# ⚙️ Step 5 — Configure CloudWatch Agent

Start configuration wizard:

```bash
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-config-wizard
```

During configuration:

* Select Linux
* Enable CPU metrics
* Enable memory monitoring
* Skip additional logs (optional)

---

# ▶️ Step 6 — Start CloudWatch Agent

Run:

```bash
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
-a fetch-config \
-m ec2 \
-c file:/opt/aws/amazon-cloudwatch-agent/bin/config.json \
-s
```

Verify service status:

```bash
sudo systemctl status amazon-cloudwatch-agent
```

Expected output:

```text
active (running)
```

---

# 📊 Step 7 — Monitor Metrics in CloudWatch

1. Open AWS CloudWatch Console
2. Go to:

   * Metrics
   * EC2
   * Per-Instance Metrics
3. Select:

   * CPUUtilization

CloudWatch displays:

* CPU Usage
* Network Usage
* Disk Metrics

---

# 🚨 Step 8 — Create CPU Utilization Alarm

Steps:

1. Open CloudWatch → Alarms
2. Create Alarm
3. Select Metric:

   * EC2 → Per-Instance Metrics → CPUUtilization
4. Configure:

   * Threshold: Greater than 70%
5. Configure SNS Notification
6. Add email address
7. Create alarm

---

# 📧 Step 9 — SNS Email Notification

When CPU usage crosses threshold:

* CloudWatch triggers alarm
* SNS sends email notification

---

# 📂 Project Folder Structure

```text
aws-cloudwatch-monitoring-project/
│
├── README.md
├── screenshots/
│   ├── ec2-instance.png
│   ├── cloudwatch-metrics.png
│   ├── cpu-alarm.png
│   ├── cloudwatch-agent-install.png
│   └── sns-email-alert.png
```

---


# 🎯 Key Learnings

* AWS EC2 management
* Linux command usage
* CloudWatch monitoring setup
* CloudWatch Agent configuration
* Alarm and alert creation
* SNS notification integration
* Basic DevOps monitoring concepts

---

# 🛠️ Troubleshooting

## Error: Unable to find a match

Solution:

```bash
sudo yum install package-name -y
```

## CloudWatch Agent Validation Failed

Install collectd:

```bash
sudo yum install collectd -y
```

---

# 📈 Future Improvements

* Add Memory Utilization alarms
* Monitor disk usage
* Create CloudWatch dashboards
* Push application logs to CloudWatch
* Automate setup using Terraform

---

# 👨‍💻 Author

**Digvijay Yadav**

BTech CSE Student | AWS & Cloud Computing Learner

---

# ⭐ Conclusion

This project demonstrates real-time EC2 monitoring using AWS CloudWatch and alerting using SNS notifications. It is a beginner-friendly cloud project useful for learning AWS monitoring and DevOps fundamentals.

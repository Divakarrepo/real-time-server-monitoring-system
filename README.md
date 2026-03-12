# AWS Server Monitoring & Alerting System

This project demonstrates a **real-time server monitoring system** built on AWS using **CloudWatch, SNS, and SQS**.  
It automatically detects **high CPU utilization on an EC2 instance** and sends alerts through a messaging pipeline.

---

## 🚀 Project Architecture

![Architecture Diagram](screenshots/architecture.png)

Flow:

EC2 Instance → CloudWatch Alarm → SNS Topic → SQS Queue → Email Alert

---

## 🧰 AWS Services Used

- Amazon EC2 – Application server
- Amazon CloudWatch – Monitoring and alarm creation
- Amazon SNS – Notification service
- Amazon SQS – Message queue for alert processing

---

## ⚙️ Project Workflow

1. Application runs on an **EC2 instance**
2. **CloudWatch** monitors EC2 CPU utilization
3. When CPU exceeds the threshold, **CloudWatch Alarm triggers**
4. Alarm sends notification to **SNS Topic**
5. SNS publishes message to **SQS Queue**
6. Queue stores the alert message and sends **email notification**

---

## 🏗️ Setup Steps

### 1️⃣ Launch EC2 Instance

Create an EC2 instance with:

- Amazon Linux
- t2.micro / t3.micro
- SSH enabled

Connect to instance:

```bash
ssh -i key.pem ec2-user@public-ip
```

---

### 2️⃣ Install Stress Tool

Used to simulate high CPU usage.

```bash
sudo yum update -y
sudo yum install stress -y
```

---

### 3️⃣ Create SNS Topic

Create a topic named:

```
server-alert-topic
```

Create an **email subscription** and confirm it.

---

### 4️⃣ Create SQS Queue

Create queue:

```
server-alert-queue
```

Subscribe this queue to the **SNS Topic**.

---

### 5️⃣ Create CloudWatch Alarm

Metric:

```
EC2 → CPUUtilization
```

Configuration:

```
Threshold: 70%
Period: 1 minute
Evaluation Period: 1
```

Action:

```
Send notification to SNS Topic
```

---

## 🧪 Testing the System

Simulate high CPU usage:

```bash
stress --cpu 4 --timeout 300
```

or

```bash
yes > /dev/null &
yes > /dev/null &
yes > /dev/null &
yes > /dev/null &
```

---

## 📩 Expected Output

When CPU crosses the threshold:

1. CloudWatch Alarm triggers
2. SNS sends notification
3. Message stored in SQS queue
4. Email alert received

Example alert:

```
ALARM: CPUUtilization exceeded threshold
Instance: i-xxxxxxxx
Region: us-west-1
```


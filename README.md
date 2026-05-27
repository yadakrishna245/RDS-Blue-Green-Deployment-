# 🔵🟢 Blue-Green Deployment Demo

**A production-ready blue-green deployment implementation on AWS with MySQL and PHP**

---

## 📋 Table of Contents

- [Overview](#overview)
- [What is Blue-Green Deployment?](#what-is-blue-green-deployment)
- [Use Cases](#use-cases)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Deployment Guide](#deployment-guide)
- [Features](#features)
- [Testing](#testing)
- [Rollback Strategy](#rollback-strategy)
- [Troubleshooting](#troubleshooting)
- [About](#about)

---

## 🎯 Overview

This project demonstrates a **complete blue-green deployment workflow** on AWS, featuring:

- **MySQL 5.7 (Blue)** → **MySQL 8.0 (Green)** database migration
- **Zero-downtime switchover** with automatic failover capability
- **PHP 7.2 web application** with user management functionality
- **RDS backup & restore** for data consistency
- **Security groups & VPC** networking best practices

**Live Demo:** `http://13.201.90.107/`

---

## 🔄 What is Blue-Green Deployment?

### Definition

Blue-green deployment is a release management strategy that reduces downtime and risk by running two identical production environments:

- **🔵 Blue Environment:** Current production (MySQL 5.7)
- **🟢 Green Environment:** New production (MySQL 8.0)

### How It Works

```
┌─────────────────────────────────────────────────────────┐
│                    USERS / TRAFFIC                       │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
        ┌────────────────────────┐
        │   Load Balancer / DNS  │
        └────────────────────────┘
                     │
        ┌────────────┴────────────┐
        ▼                         ▼
   ┌─────────┐              ┌─────────┐
   │  BLUE   │              │ GREEN   │
   │ MySQL57 │              │ MySQL80 │
   └─────────┘              └─────────┘
   (Active)                 (Standby)
```

### Deployment Flow

1. **Pre-deployment:** Green environment is idle
2. **Deployment:** Deploy new code/database to Green
3. **Testing:** Validate Green environment
4. **Switchover:** Route traffic from Blue → Green
5. **Monitoring:** Watch for issues
6. **Rollback:** If needed, switch back to Blue instantly

---

## 💡 Use Cases

### When to Use Blue-Green Deployment

| Scenario | Benefit |
|----------|---------|
| **Major Database Upgrades** | Test new version before production cutover |
| **Zero-Downtime Releases** | Switch instantly without service interruption |
| **Risk Mitigation** | Instant rollback if issues detected |
| **A/B Testing** | Run two versions simultaneously |
| **Compliance Updates** | Validate changes before going live |
| **Performance Optimization** | Compare performance before switching |

### Real-World Examples

- **E-commerce:** Upgrade database during peak season without downtime
- **SaaS Platforms:** Deploy new features with instant rollback capability
- **Financial Systems:** Migrate to new infrastructure with zero data loss
- **Healthcare Apps:** Update systems while maintaining 24/7 availability

---

## 🏗️ Architecture

### AWS Resources

```
┌─────────────────────────────────────────────────────────┐
│                    AWS Account                          │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌──────────────────────────────────────────────────┐  │
│  │              VPC (vpc-09b0676901c3aee52)         │  │
│  │                                                  │  │
│  │  ┌────────────────────────────────────────────┐ │  │
│  │  │         EC2 Instance (Web Server)          │ │  │
│  │  │  - Amazon Linux 2                          │ │  │
│  │  │  - Apache + PHP 7.2                        │ │  │
│  │  │  - IP: 13.201.90.107                       │ │  │
│  │  │  - SG: sg-09ef6d89845b48510                │ │  │
│  │  └────────────────────────────────────────────┘ │  │
│  │                      │                           │  │
│  │                      ▼                           │  │
│  │  ┌────────────────────────────────────────────┐ │  │
│  │  │    RDS MySQL (Multi-Instance Setup)        │ │  │
│  │  │                                            │ │  │
│  │  │  🔵 Blue: bluegreen-mysql57-old1          │ │  │
│  │  │     - MySQL 5.7.44-rds.20250213           │ │  │
│  │  │     - Status: Available (Standby)         │ │  │
│  │  │                                            │ │  │
│  │  │  🟢 Green: bluegreen-mysql57              │ │  │
│  │  │     - MySQL 8.0.46                        │ │  │
│  │  │     - Status: Available (Active)          │ │  │
│  │  │     - SG: sg-0ce5a083e209d4aa5            │ │  │
│  │  │                                            │ │  │
│  │  │  Database: appdb                          │ │  │
│  │  │  Backup Retention: 1 day                  │ │  │
│  │  └────────────────────────────────────────────┘ │  │
│  │                                                  │  │
│  └──────────────────────────────────────────────────┘  │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### Component Details

| Component | Details |
|-----------|---------|
| **EC2 Instance** | t3.micro, Amazon Linux 2, Public IP |
| **Web Server** | Apache 2.4 with PHP 7.2 & MySQLnd |
| **Database (Blue)** | MySQL 5.7.44, db.t3.micro, 20GB storage |
| **Database (Green)** | MySQL 8.0.46, db.t3.micro, 20GB storage |
| **VPC** | Default VPC with 2 subnets (ap-south-1a, ap-south-1b) |
| **Security Groups** | Separate for EC2 (HTTP/SSH) and RDS (MySQL 3306) |

---

## 📋 Prerequisites

### AWS Account Requirements

- AWS Account with appropriate IAM permissions
- EC2, RDS, and VPC access
- Region: `ap-south-1` (Mumbai)

### Local Requirements

- AWS CLI v2 configured with credentials
- SSH client (OpenSSH or PuTTY)
- Git for version control
- Text editor (VS Code, Sublime, etc.)

### AWS CLI Configuration

```bash
aws configure
# Enter your AWS Access Key ID
# Enter your AWS Secret Access Key
# Default region: ap-south-1
# Default output format: json
```

---

## 🚀 Deployment Guide

### Step 1: Create RDS Instances

#### Create Blue Instance (MySQL 5.7)

```bash
aws rds create-db-instance \
  --db-instance-identifier bluegreen-mysql57 \
  --db-instance-class db.t3.micro \
  --engine mysql \
  --engine-version 5.7.44-rds.20250213 \
  --master-username admin \
  --master-user-password BlueGreen2024! \
  --allocated-storage 20 \
  --db-name appdb \
  --publicly-accessible \
  --backup-retention-period 1 \
  --region ap-south-1
```

#### Wait for Availability

```bash
aws rds wait db-instance-available \
  --db-instance-identifier bluegreen-mysql57 \
  --region ap-south-1
```

### Step 2: Create EC2 Instance

```bash
aws ec2 run-instances \
  --image-id ami-00c5d5e886a26d124 \
  --instance-type t3.micro \
  --key-name krishna-kp \
  --security-group-ids sg-09ef6d89845b48510 \
  --subnet-id subnet-02df772d54a1031ab \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=bluegreen-web}]' \
  --region ap-south-1
```

### Step 3: Install Web Server

```bash
# SSH into EC2 instance
ssh -i your-key.pem ec2-user@<EC2-IP>

# Update system
sudo yum update -y

# Install Apache & PHP
sudo yum install -y httpd php php-mysqlnd mysql

# Start services
sudo systemctl start httpd
sudo systemctl enable httpd
```

### Step 4: Deploy Application

```bash
# Copy PHP application to web root
sudo cp index.php /var/www/html/
sudo chown apache:apache /var/www/html/index.php

# Restart Apache
sudo systemctl restart httpd
```

### Step 5: Create Green Instance (MySQL 8.0)

```bash
# Create backup of Blue instance
aws rds create-db-snapshot \
  --db-instance-identifier bluegreen-mysql57 \
  --db-snapshot-identifier bluegreen-snapshot-v1 \
  --region ap-south-1

# Wait for snapshot
aws rds wait db-snapshot-completed \
  --db-snapshot-identifier bluegreen-snapshot-v1 \
  --region ap-south-1

# Restore as Green instance (MySQL 8.0)
aws rds restore-db-instance-from-db-snapshot \
  --db-instance-identifier bluegreen-mysql57-green \
  --db-snapshot-identifier bluegreen-snapshot-v1 \
  --engine mysql \
  --engine-version 8.0.46 \
  --region ap-south-1
```

### Step 6: Perform Blue-Green Switchover

```bash
# Create blue/green deployment
aws rds create-blue-green-deployment \
  --blue-green-deployment-name bg-deployment-1 \
  --source bluegreen-mysql57 \
  --region ap-south-1

# Test green environment
# ... run validation tests ...

# Switchover (promote green to primary)
aws rds switchover-blue-green-deployment \
  --blue-green-deployment-identifier <deployment-id> \
  --switchover-timeout 300 \
  --region ap-south-1
```

### Step 7: Upgrade PHP (if needed)

```bash
# For MySQL 8.0 compatibility
sudo amazon-linux-extras install -y php7.2
sudo systemctl restart httpd
```

---

## ✨ Features

### Application Features

- ✅ **User Management:** Add, view, and delete users
- ✅ **Database Info Display:** Shows MySQL version, database name, RDS endpoint
- ✅ **Real-time User Count:** Displays total users in database
- ✅ **Responsive Design:** Works on desktop, tablet, and mobile
- ✅ **Error Handling:** Graceful error messages for connection issues
- ✅ **Data Persistence:** All data stored in RDS MySQL

### Deployment Features

- ✅ **Zero-Downtime Switchover:** Instant traffic routing
- ✅ **Automatic Backup:** Daily snapshots for disaster recovery
- ✅ **Version Compatibility:** Supports MySQL 5.7 and 8.0
- ✅ **Security Groups:** Network isolation and access control
- ✅ **Multi-AZ Support:** High availability across availability zones

---

## 🧪 Testing

### Pre-Switchover Testing

```bash
# Test Blue environment
curl http://<blue-endpoint>/
# Expected: MySQL 5.7.44 version displayed

# Test Green environment
curl http://<green-endpoint>/
# Expected: MySQL 8.0.46 version displayed

# Verify data consistency
mysql -h <green-endpoint> -u admin -p appdb -e "SELECT * FROM users;"
```

### Post-Switchover Testing

```bash
# Add test user
curl -X POST http://13.201.90.107/ \
  -d "action=add&name=Test User&email=test@example.com"

# Verify user appears
curl http://13.201.90.107/ | grep "Test User"

# Delete test user
curl -X POST http://13.201.90.107/ \
  -d "action=delete&id=1"
```

### Performance Testing

```bash
# Load testing with Apache Bench
ab -n 1000 -c 10 http://13.201.90.107/

# Monitor RDS metrics
aws cloudwatch get-metric-statistics \
  --namespace AWS/RDS \
  --metric-name CPUUtilization \
  --dimensions Name=DBInstanceIdentifier,Value=bluegreen-mysql57 \
  --start-time 2026-05-27T00:00:00Z \
  --end-time 2026-05-27T23:59:59Z \
  --period 300 \
  --statistics Average
```

---

## 🔄 Rollback Strategy

### Instant Rollback (< 1 minute)

If issues detected post-switchover:

```bash
# Switchback to Blue
aws rds switchover-blue-green-deployment \
  --blue-green-deployment-identifier <deployment-id> \
  --switchover-timeout 300 \
  --region ap-south-1
```

### Data Rollback (if needed)

```bash
# Restore from snapshot
aws rds restore-db-instance-from-db-snapshot \
  --db-instance-identifier bluegreen-mysql57-restore \
  --db-snapshot-identifier bluegreen-snapshot-v1 \
  --region ap-south-1
```

### Monitoring During Switchover

```bash
# Watch RDS events
aws rds describe-events \
  --source-identifier bluegreen-mysql57 \
  --source-type db-instance \
  --region ap-south-1
```

---

## 🔧 Troubleshooting

### Issue: Connection Refused

**Cause:** Security group not allowing traffic

**Solution:**
```bash
# Add MySQL port to RDS security group
aws ec2 authorize-security-group-ingress \
  --group-id sg-0ce5a083e209d4aa5 \
  --protocol tcp \
  --port 3306 \
  --cidr 0.0.0.0/0 \
  --region ap-south-1
```

### Issue: Charset Unknown Error

**Cause:** PHP version incompatible with MySQL 8.0

**Solution:**
```bash
# Upgrade PHP to 7.2+
sudo amazon-linux-extras install -y php7.2
sudo systemctl restart httpd
```

### Issue: Data Not Syncing

**Cause:** Replication lag during switchover

**Solution:**
```bash
# Check replication status
mysql -h <endpoint> -u admin -p -e "SHOW SLAVE STATUS\G"

# Wait for replication to catch up
# Monitor: Seconds_Behind_Master should be 0
```

### Issue: High CPU Usage

**Cause:** Inefficient queries or insufficient resources

**Solution:**
```bash
# Enable slow query log
aws rds modify-db-parameter-group \
  --db-parameter-group-name default.mysql8.0 \
  --parameters ParameterName=slow_query_log,ParameterValue=1 \
  --region ap-south-1

# Analyze slow queries
mysql -h <endpoint> -u admin -p -e "SELECT * FROM mysql.slow_log;"
```

---

## 📊 Monitoring & Metrics

### Key Metrics to Monitor

| Metric | Threshold | Action |
|--------|-----------|--------|
| CPU Utilization | > 80% | Scale up instance |
| Database Connections | > 80 | Optimize connection pooling |
| Replication Lag | > 5s | Investigate network |
| Storage Used | > 80% | Increase allocated storage |
| Read Latency | > 10ms | Check query performance |

### CloudWatch Dashboard

```bash
# Create custom dashboard
aws cloudwatch put-dashboard \
  --dashboard-name BlueGreenDashboard \
  --dashboard-body file://dashboard.json \
  --region ap-south-1
```

---

## 🔐 Security Best Practices

### Network Security

- ✅ Use VPC with private subnets for RDS
- ✅ Restrict security group ingress to specific IPs
- ✅ Enable encryption at rest and in transit
- ✅ Use IAM roles instead of hardcoded credentials

### Database Security

- ✅ Change default master password
- ✅ Enable automated backups
- ✅ Use parameter groups for security settings
- ✅ Enable audit logging for compliance

### Application Security

- ✅ Use prepared statements (prevent SQL injection)
- ✅ Validate all user inputs
- ✅ Use HTTPS for data in transit
- ✅ Implement rate limiting

---

## 📈 Cost Optimization

### Estimated Monthly Costs (ap-south-1)

| Resource | Type | Cost |
|----------|------|------|
| EC2 | t3.micro | ₹500 |
| RDS (Blue) | db.t3.micro | ₹1,200 |
| RDS (Green) | db.t3.micro | ₹1,200 |
| Data Transfer | 10GB | ₹800 |
| **Total** | | **₹3,700** |

### Cost Reduction Tips

- Use Reserved Instances for long-term deployments
- Enable auto-scaling for variable workloads
- Use RDS Multi-AZ only when needed
- Archive old backups to S3

---

## 📚 Additional Resources

### AWS Documentation

- [RDS Blue/Green Deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments.html)
- [EC2 User Guide](https://docs.aws.amazon.com/ec2/)
- [RDS Best Practices](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_BestPractices.html)

### Related Technologies

- **Terraform:** Infrastructure as Code for AWS
- **Docker:** Containerize applications
- **Kubernetes:** Orchestrate containers
- **GitLab CI/CD:** Automate deployments

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 👨‍💻 About

**Developed by Krishna Yada**

A comprehensive blue-green deployment demonstration showcasing production-ready AWS infrastructure patterns, database migration strategies, and zero-downtime deployment techniques.

### Project Highlights

- 🎯 Complete end-to-end blue-green deployment workflow
- 🔒 Production-grade security and best practices
- 📊 Real-time monitoring and metrics
- 🚀 Instant rollback capabilities
- 💼 Enterprise-ready architecture

### Connect

- **GitHub:** [Krishna Yada](https://github.com)
- **LinkedIn:** [Krishna Yada](https://linkedin.com)
- **Email:** yadakrishna242@gmail.com

---

## 📞 Support

For issues, questions, or suggestions:

1. Check the [Troubleshooting](#troubleshooting) section
2. Review AWS documentation
3. Open an issue on GitHub
4. Contact: yadakrishna242@gmail.com

---

## 🙏 Acknowledgments

- AWS for providing robust cloud infrastructure
- Apache & PHP communities for excellent tools
- MySQL team for reliable database engine

---

**Last Updated:** May 27, 2026  
**Version:** 1.0.0  
**Status:** Production Ready ✅

---

*Made with ❤️ by Krishna Yada*

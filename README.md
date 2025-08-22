
# WordPress Site on AWS - Step-by-Step Implementation Guide

## Project Overview
A scalable, secure WordPress solution for "Digital Boost" agency using AWS services including VPC, EC2, RDS, EFS, ALB, and Auto Scaling.

## Prerequisites
- AWS account with appropriate permissions
- Basic understanding of AWS services
- Familiarity with Linux command line
- Scripts from https://github.com/dareyio/script-2
![alt text](<Screenshot 2025-08-22 105919.png>)
---

## Step 1: VPC Setup
**Objective**: Create a Virtual Private Cloud (VPC) to isolate and secure the WordPress infrastructure.

### Steps:
1. **Create VPC**:
   - Name: `Dev VPC`
   - IPv4 CIDR block: `10.0.0.0/16`
   - Region: `eu-north-1`
![alt text](<Screenshot 2025-08-19 144050.png>)
2. **Create Subnets**:
   - Public Subnet AZ1: `10.0.0.0/24` in `eu-north-1a`
   - Private App Subnet AZ1: `10.0.2.0/24` in `eu-north-1a`
   - Private Data Subnet AZ1: `10.0.4.0/24` in `eu-north-1a`
   - Public Subnet AZ2: `10.0.1.0/24` in `eu-north-1b`
   - Private App Subnet AZ2: `10.0.3.0/24` in `eu-north-1b`
   - Private Data Subnet AZ2: `10.0.5.0/24` in `eu-north-1b`
![alt text](<Screenshot 2025-08-19 150608.png>) ![alt text](<Screenshot 2025-08-19 150619.png>) ![alt text](<Screenshot 2025-08-19 150651.png>)
3. **Create Internet Gateway**:
   - Name: `Dev IGW`
   - Attach to `Dev VPC`
![alt text](<Screenshot 2025-08-19 150916.png>)
4. **Configure Route Tables**:
   - **Public Route Table**:
     - Route: `0.0.0.0/0` → `Dev IGW`
     - Associate with public subnets
   - **Private Route Tables** (one per AZ):
     - Route: `0.0.0.0/0` → NAT Gateway (created in Step 2)
     - Associate with private subnets in respective AZ
![alt text](<Screenshot 2025-08-19 160954.png>)![alt text](<Screenshot 2025-08-19 161043.png>) ![alt text](<Screenshot 2025-08-19 161135.png>) ![alt text](<Screenshot 2025-08-19 161220.png>)
---

## Step 2: Public and Private Subnet with NAT Gateway
**Objective**: Implement secure network architecture with NAT Gateway for private subnet internet access.

### Steps:
1. **Allocate Elastic IPs** (2):
   - One for each NAT Gateway

2. **Create NAT Gateways**:
   - NAT Gateway AZ1 in `Public Subnet AZ1`
   - NAT Gateway AZ2 in `Public Subnet AZ2`
![alt text](<Screenshot 2025-08-19 152301.png>) ![alt text](<Screenshot 2025-08-19 160749.png>) ![alt text](<Screenshot 2025-08-19 152225.png>)
3. **Update Private Route Tables**:
   - For each private route table, add route: `0.0.0.0/0` → NAT Gateway in the same AZ

---

## Step 3: AWS MYSQL RDS Setup
**Objective**: Deploy managed MySQL database using Amazon RDS for WordPress data storage.

### Steps:
1. **Create DB Subnet Group**:
   - Name: `WordPress DB Subnet Group`
   - VPC: `Dev VPC`
   - Subnets: `Private Data Subnet AZ1` and `Private Data Subnet AZ2`

2. **Create Security Groups**:
   - **Database Security Group**: MySQL (3306) from Webserver Security Group
   - **SSH Security Group**: SSH (22) from your IP
   - **Webserver Security Group**: HTTP/HTTPS from ALB Security Group, SSH from SSH Security Group
   - **ALB Security Group**: HTTP/HTTPS from 0.0.0.0/0
   - **EFS Security Group**: NFS (2049) from Webserver Security Group, SSH from SSH Security Group
   ![alt text](<Screenshot 2025-08-20 132232.png>) ![alt text](<Screenshot 2025-08-20 132400.png>) ![alt text](<Screenshot 2025-08-20 132708.png>) ![alt text](<Screenshot 2025-08-20 132752.png>)

3. **Create RDS Database**:
   - Engine: MySQL
   - DB instance identifier: `wordpress-db`
   - Master username: `admin`
   - Master password: [create strong password]
   - DB instance class: `db.t2.micro`
   - Multi-AZ deployment: Yes
   - VPC: `Dev VPC`
   - DB subnet group: `WordPress DB Subnet Group`
   - Public access: No
   - Security groups: `Database Security Group`
   - Database name: `wordpress`
   ![alt text](<Screenshot 2025-08-20 131701.png>) ![alt text](<Screenshot 2025-08-20 122104.png>) ![alt text](<Screenshot 2025-08-20 122346.png>)

4. **Note the RDS endpoint** for later use
![alt text](<Screenshot 2025-08-20 141440.png>)

---

## Step 4: EFS Setup for WordPress Files
**Objective**: Utilize Amazon EFS for scalable, shared WordPress file storage.

### Steps:
1. **Create EFS File System**:
   - Name: `WordPress EFS`
   - VPC: `Dev VPC`
   - Create mount targets in:
     - `Private App Subnet AZ1`
     - `Private App Subnet AZ2`
   - Security group: `EFS Security Group`
![alt text](<Screenshot 2025-08-20 142001.png>)
2. **Note the EFS DNS name** for later use

3. **Troubleshooting Note**:
   - If you encounter "unknown filesystem type 'efs'", install EFS utilities:
     ```bash
     sudo yum install -y amazon-efs-utils
     ```
   - Ensure EFS is in the same region (us-east-1) as other resources

---

## Step 5: Application Load Balancer
**Objective**: Set up ALB to distribute traffic among instances for high availability.

### Steps:
1. **Create Target Group**:
   - Name: `WordPress Target Group`
   - Target type: Instances
   - Protocol: HTTP
   - Port: 80
   - VPC: `Dev VPC`
   - Health check path: `/index.php`
   - Health check interval: 30 seconds
   - Healthy threshold: 2
   - Unhealthy threshold: 2

2. **Create Application Load Balancer**:
   - Name: `WordPress ALB`
   - Scheme: Internet-facing
   - IP address type: IPv4
   - VPC: `Dev VPC`
   - Mappings: Both public subnets
   - Security groups: `ALB Security Group`
   - Listener: HTTP port 80 → forward to `WordPress Target Group`
![alt text](<Screenshot 2025-08-20 143256.png>) ![alt text](<Screenshot 2025-08-20 143518.png>)
3. **Note the ALB DNS name** for later use

---

## Step 6: Auto Scaling Group
**Objective**: Implement Auto Scaling to dynamically adjust instances based on traffic.

### Steps:
1. **Prepare User Data Script**:
   - Download scripts from https://github.com/dareyio/script-2
   - Modify to include:
     - RDS endpoint (from Step 3)
     - EFS DNS name (from Step 4)
     - Database credentials (from Step 3)
   - Example script:
     ```bash
     #!/bin/bash
     System Update and Web Server Setup 
     yum update -y
     sudo yum install -y httpd httpd-tools mod_ssl
     sudo systemctl enable httpd 
     sudo systemctl start httpd
     # === PHP Installation ===
     sudo amazon-linux-extras enable php7.4
     sudo yum clean metadata
     sudo yum install php php-common php-pear -y
     sudo yum install php-{cgi,curl,mbstring,gd,mysqlnd,gettext,json,xml,fpm,intl,zip,mysqli} -y
     # === Mount EFS ===
     echo "fs-02a3bdd237e4c7af7.efs.eu-north-1.amazonaws.com:/ /var/www/html nfs4 nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2 0 0" >> /etc/fstab
     mkdir -p /var/www/html
     mount -a
     # === Set Permissions ===
     sudo usermod -a -G apache ec2-user
     sudo chown -R ec2-user:apache /var/www
     sudo chmod 2775 /var/www && find /var/www -type d -exec sudo chmod 2775 {} \;
     sudo find /var/www -type f -exec sudo chmod 0664 {} \;
     chown apache:apache -R /var/www/html
     # === Download and Install WordPress ===
     wget https://wordpress.org/latest.tar.gz
     tar -xzf latest.tar.gz
     cp -r wordpress/* /var/www/html/
     # === Configure WordPress wp-config.php ===
     cp /var/www/html/wp-config-sample.php /var/www/html/wp-config.php
     sed -i "s/database_name_here/wordpress-db/" /var/www/html/wp-config.php
     sed -i "s/username_here/admin/" /var/www/html/wp-config.php
     sed -i "s/password_here/*********/" /var/www/html/wp-config.php
     sed -i "s/localhost/wordpress-db.cxg6664qgcsd.eu-north-1.rds.amazonaws.com/" /var/www/html/wp-config.php
     # === SSL Settings for Load Balancer ===
     echo "define('FORCE_SSL_ADMIN', true);" >> /var/www/html/wp-config.php
     cat <<EOT >> /var/www/html/wp-config.php
     if(isset(\$_SERVER['HTTP_X_FORWARDED_PROTO']) && \$_SERVER['HTTP_X_FORWARDED_PROTO'] === 'https') {\$_SERVER['HTTPS'] = '1'; }
     EOT
     # === Restart Apache ===
     sudo service httpd restart

     ```
**DB Password**: `**************`
<!-- Actual: gu4a3REJuwAkunECuswu -->



2. **Create Launch Template**:
   - Name: `WordPress Launch Template`
   - AMI: Amazon Linux 2
   - Instance type: t2.micro
   - Key pair: [your key pair]
   - Security groups: `Webserver Security Group`
   - IAM instance profile: Role with S3 access
   - User data: Modified script
![alt text](<Screenshot 2025-08-22 122512.png>) ![alt text](<Screenshot 2025-08-22 122525.png>) ![alt text](<Screenshot 2025-08-22 122537.png>) ![alt text](<Screenshot 2025-08-22 122556.png>)
3. **Create Auto Scaling Group**:
   - Name: `WordPress Auto Scaling Group`
   - Launch template: `WordPress Launch Template`
   - VPC: `Dev VPC`
   - Subnets: `Private App Subnet AZ1` and `Private App Subnet AZ2`
   - Health check type: ELB
   - Group size:
     - Desired: 2
     - Min: 2
     - Max: 6
   - Attach target group: `WordPress Target Group`
   - Scaling policy: Target tracking (CPU utilization 70%)
![alt text](<Screenshot 2025-08-22 123226.png>) ![alt text](<Screenshot 2025-08-22 123324.png>) ![alt text](<Screenshot 2025-08-22 122812.png>) ![alt text](<Screenshot 2025-08-22 123138.png>) ![alt text](<Screenshot 2025-08-22 123207.png>)
4. **Troubleshooting Health Checks**:
   - If instances are unhealthy:
     - Check Apache is running: `sudo systemctl start httpd`
     - Verify EFS mount: `sudo mount -t efs EFS_DNS_NAME:/ /var/www/html`
     - Check security groups: Webserver SG must allow traffic from ALB SG
     - Review cloud-init logs: `cat /var/log/cloud-init-output.log`


## Project Cleanup
To stop automatic instance creation and avoid charges:

1. **Modify Auto Scaling Group**:
   - Set desired, min, and max capacity to 0
   - Wait for instances to terminate

2. **Delete Resources** (Optional):
   - Auto Scaling Group
   - Launch Template
   - Application Load Balancer
   - RDS Database
   - EFS File System
   - VPC and related resources

---

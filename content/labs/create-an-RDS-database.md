{
   "date": "2026-12-09T20:17:48-06:00",
   "draft": true,
   "title": "Create an RDS Database"
}
## Contents

- [Lab Overview](#lab-overview)
- [Step-by-step Instructions](#step-by-step-instructions)
  - [Access the AWS Management Console](#access-the-aws-management-console)
  - [Task 1. Create a VPC](#task-1-create-a-vpc)
  - [Task 2. Create an EC2 instance](#task-2-create-an-ec2-instance)
  - [Task 3. Download Putty and Pageant](#task-3-download-putty-and-pageant)
  - [Task 4. Create Maria DB database instances](#task-4-create-maria-db-database-instances)
  - [Task 5. Connect the EC2 instance to the database](#task-5-connect-the-ec2-instance-to-the-database)
  - [Task 6. Create a 2nd Maria DB database instance](#task-6-create-a-2nd-maria-db-database-instance)
  - [Task 7. Connect the 2nd EC2 instance to the 2nd database](#task-7-connect-the-2nd-ec2-instance-to-the-2nd-database)
- [Lab Complete](#lab-complete)

## Lab Overview

Follow these steps to create an Amazon Relational Database Service (Amazon RDS) database (DB) instance that maintains data used by a web application.

Before you start the lab, it is recommended that you review the following flowchart and understand the tasks involved. The lab consists of the following steps:

1. Create a VPC
2. Create two EC2 instances
3. Download PuTTY and Pageant
4. Create two MariaDB database instances
5. Connect the EC2 instances to the databases

*[Figure: AWS VPC architecture flowchart showing VPC 172.16.0.0/16 across Availability Zone A and Availability Zone B with Public Subnets, Private Subnets, EC2 instances, RDS databases, Internet Gateway, NAT gateway, S3 bucket, and DNS Resolution — see original PDF]*

*Note: Please refer to the follow-along video in the module for guidance on creating the lab. In the video, the VPC and EC2 instances have already been created, and it begins directly with database creation. Additionally, PuTTY and Pageant are already installed in the video environment.*

*This is a comprehensive lab that integrates knowledge and skills from earlier labs. If you are ready for the challenge, it is recommended that you complete the lab using the follow-along video only, without relying on the step-by-step instructions below. This approach is designed to help you strengthen your critical thinking and troubleshooting skills.*

*If you are unable to complete the lab successfully after a few attempts, you may then refer back to this document for guidance.*

## Step-by-step Instructions

### Access the AWS Management Console

1. To start the lab session, choose **Start Lab** in the upper-right corner of the page.
    - The lab session starts.
    - A timer displays in the upper-right corner of the page and shows the time remaining in the session.

*Tip: To refresh the session length at any time, choose **Start Lab** again before the timer reaches 0:00.*

2. Before continuing, wait until the lab environment is ready. The environment is ready when the lab details appear on the right side of the page and the circle icon next to the **AWS** link in the upper-left corner turns green.
3. To return to these instructions, choose the **Readme** link in the upper-right corner.
4. To connect to the AWS Management Console, choose the **AWS** link in the upper-left corner, above the terminal window.

A new browser tab opens and connects you to the AWS Management Console.

*Tip: If a new browser tab does not open, a banner or icon is usually at the top of your browser with the message that your browser is preventing the site from opening pop-up windows. Choose the banner or icon, and then choose **Allow pop-ups**.*

*Note: You are using the console through the lab environment, so you are not incurring any actual costs. However, in the real world, when using a personal or business account to access the console, users incur charges for use of specific AWS services.*

### Task 1. Create a VPC

This task is a repeat of a previous exercise, ***Lab: Creating Your First Virtual Private Cloud (VPC)***. Please review the PDF lab instructions and watch the follow-along video if you need a refresher on how to create a VPC.

*[Image: Canvas Modules screenshot highlighting LAB #2 and Lab-Create a VPC-Step-by-step Instructions.pdf — see original PDF]*

### Task 2. Create an EC2 instance

This task is a repeat of a previous exercise, ***Lab: Creating your first EC2 Instance (Virtual Server)***. Please review the PDF lab instructions and watch the follow-along video if you need a refresher on how to create an EC2.

*[Image: Canvas Modules screenshot highlighting LAB #3 and Lab-Launching an EC2 Instance-Step-by-step Instructions.pdf — see original PDF]*

Once you create the first EC2 instance (Web Server 1), you may use the same procedure to create the second EC2 instance (Web Server 2). Please note that you will need to choose a different Availability Zone (AZ) and a different subnet. As shown in the diagram below, the two EC2 instances are in different AZs and subnets (red circle and blue circle, respectively); however, both reside in public subnets.

*Flow Chart that you will need for this lab:*

*[Figure: Flow Chart highlighting the two EC2 instances in Public Subnet 1 (172.16.1.0/24) in Availability Zone A and Public Subnet 2 (172.16.3.0/24) in Availability Zone B — see original PDF]*

### Task 3. Download Putty and Pageant

Download link from ***Lab 6: Creating a NAT Gateway for a Private Subnet***. You may review Lab 6 for a refresher.

- <https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html>

- **putty.exe (the SSH and Telnet client itself)**
    - 64-bit x86: `putty.exe` (signature)
- **pageant.exe (an SSH authentication agent for PuTTY, PSCP, PSFTP, and Plink)**
    - 64-bit x86: `pageant.exe` (signature)

Here’s what the Putty and Pageant Icons look like on the taskbar

*[Image: PuTTY and Pageant taskbar icons — see original PDF]*

### Task 4. Create Maria DB database instances

1. Choose the **Services** menu, locate the **Database** category, and then choose **RDS**.
2. Choose **Subnet Groups** from the left navigation panel, click **Create DB Subnet Group**.
3. Enter name: **Our-Database-Subnet-Group**
4. Enter description: **Our-Database-Subnet-Group**
5. For the VPC: select **lab-vpc-vpc**
6. Add subnets: select **us-east-1a and us-east-1b**
7. Subnets: select **172.16.2.0/24 and 172.16.4.0/24** notice that the DB instances reside in the Private Subnets.
8. **Create database**.
9. Choose **Databases** from the left navigation panel, click **Create**
10. In the **Choose a database creation method** section, choose **Standard**.
11. In the **Configuration** section, configure:
    - For **Engine type**, choose **MariaDB**.
    - For **Engine Version**, choose **Default**.
    - For **Templates**, choose **Free tier**.
    - **Settings:**
        - **DB Instance:** name: **MyDatabase**
        - **Username:** **admin**
        - **Credential:** **Self-managed**
        - **Master Password:** **9876543210**
        - **Confirm Password:** **9876543210**
        - **Instance Configuration:** **Burstable classes, db.t3, micro**
    - **VPC:** not the default one, choose **lab-vpc-vpc**
    - **DB Subnet Group:** **Our-Database-Subnet-Group**
    - **Public access:** **No**
    - **VPC Security Group:** **Create New**
        - New name: **Database Security Group**, delete **Default**
        - **AZ:** **us-east-1a**
12. Choose **Create database**.

Your new database displays in the list of databases. The status is *Creating*. It may take a few minutes to change the status to *Available*.

### Task 5. Connect the EC2 instance to the database

1. Choose the **Services** menu, choose **EC2**.
2. Choose **Security Group** from the left navigation panel.
3. Click “**Webserver Security Group**” with a checkmark.
    - Edit Inbound Rule.
        - Keep HTTP 0.0.0.0/0
        - Add Rule: select **HTTPS** & and select **0.0.0.0/0 (Anywhere VP4)**
        - Add Rule: select **SSH** & select **0.0.0.0/0 (Anywhere VP4)**
        - **Save rules**.
    - Edit Outbound Rules: keep the default: All Traffic 0.0.0.0/0
4. Click “**Database Security Group**” with a checkmark.
    - Edit Outbound Rule.
        - **All Traffic & Custom** and enter **172.16.0.0/16**
        - **Save rules**.
    - Edit Inbound Rules:
        - **MYSQL/Aurora & Custom** and enter **172.16.0.0/16**
        - **Save rules**.
5. Choose the **Services** menu, locate the **Database** category, and then choose **RDS**.
    - Choose **MyDatabase**
    - Check “**Connectivity & Security**”.
    - Check the “**DB EndPoint**”. Copy it to a Notepad or have the page open for later use.
6. Choose the **Services** menu, choose **EC2**. You should have 2 instances running.
7. Choose **Web Server 1**
    - Click **Connect**
    - Leave all parameters as default, and click **Connect**
8. With the pop-up window open, you should see Amazon Linux 2023:
    - Type: `sudo dnf update -y`
    - Type: `sudo dnf install mariadb105`
    - Type: `mysql -h [your DB Endpoint] -P 3306 -u -admin -p`
9. Click **Enter** key
10. Enter your password: **987654321**
11. Take a screenshot if you wish to show a successful running of the program.
12. Type: `exit`
13. Type: `exit` you may close the window.

### Task 6. Create a 2nd Maria DB database instance

1. Choose the **Services** menu, locate the **Database** category, and then choose **RDS**.
2. Choose **Databases** from the left navigation panel, click **Create**
3. In the **Choose a database creation method** section, choose **Standard**.
4. In the **Configuration** section, configure:
    - For **Engine type**, choose **MariaDB**.
    - For **Engine Version**, choose **Default**.
    - For **Templates**, choose **Free tier**.
    - **Settings:**
        - **DB Instance:** name: **MyDatabase2**
        - **Credential:** **Self-managed**
        - **Master Password:** **9876543210**
        - **Confirm Password:** **9876543210**
        - **Instance Configuration:** **Burstable classes, db.t3, micro**
    - **VPC:** not the default one, choose **lab-vpc-vpc**
    - **DB Subnet Group:** **Our-Database-Subnet-Group**
    - **Public access:** **No**
    - **VPC Security Group:** **Create New**
        - New name: **Database Security Group**, delete **Default**
        - **AZ:** **us-east-1b**
13. Choose **Create database**.

Your new database displays in the list of databases. The status is *Creating*. It may take a few minutes to change the status to *Available*.

### Task 7. Connect the 2nd EC2 instance to the 2nd database

1. Choose the **Services** menu, locate the **Database** category, and then choose **RDS**.
    - Choose **MyDatabase2**
    - Check the “**DB EndPoint**”. Copy it to a Notepad or have the page open for later use.
2. Choose the **Services** menu, choose **EC2**. You should have 2 instances running.
3. Choose **Web Server 2**
    - Click **Connect**
    - Username: delete Root and choose **ec2-user**, and click **Connect**
4. With the pop-up window open, you should see Amazon Linux 2023:
    - Type: `sudo dnf update -y`
    - Type: `sudo dnf install mariadb105`
    - Type **Y** and hit the **Enter** key
    - Type: `mysql -h [your DB Endpoint] -P 3306 -u -admin -p`
5. Click **Enter** key
6. Enter your password: **987654321**
7. Take a screenshot if you wish to show a successful running of the program.
8. Type: `exit`
9. Type: `exit` you may close the window.

## Lab Complete

Congratulations! You have completed the lab.

1. Log out of the AWS Management Console.
    - In the upper-right corner of the page, choose your user name. Your user name begins with **voclabs/user**.
    - Choose **Sign Out**.
2. Choose **End Lab** at the top of this page, and then select **Yes** to confirm that you want to end the lab.

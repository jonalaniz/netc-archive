{
   "date": "2026-12-09T20:16:58-06:00",
   "draft": false,
   "title": "Create an EC2 Instance"
}
## Contents

- [Lab Overview](#lab-overview)
- [Step-by-step Instructions](#step-by-step-instructions)
  - [Navigate to the EC2 Dashboard](#navigate-to-the-ec2-dashboard)
  - [Configure the EC2 instance](#configure-the-ec2-instance)
    - [Name and tags](#name-and-tags)
    - [Application and OS Images (Amazon Machine Image)](#application-and-os-images-amazon-machine-image)
    - [Instance type](#instance-type)
    - [Key pair (login)](#key-pair-login)
    - [Network settings](#network-settings)
    - [Configure storage](#configure-storage)
    - [Advanced details](#advanced-details)
    - [Review the instance and launch](#review-the-instance-and-launch)
  - [Access your EC2 instance](#access-your-ec2-instance)
    - [Find your Public IP](#find-your-public-ip)
    - [Update the Security Group](#update-the-security-group)
    - [Test the rule](#test-the-rule)
- [Lab Teardown](#lab-teardown)

## Lab Overview

In this lab, you will launch an Amazon Elastic Compute Cloud (Amazon EC2) instance that hosts a simple "Hello World!" website and configure a security group to allow public HTTP traffic.

## Step-by-step Instructions

Log in to your AWS Academy Learner Lab Canvas page and launch your AWS instance (see the [Learner Lab Guide](/posts/learner-lab-guide/) if you need help).

### Navigate to the EC2 Dashboard

1. From the AWS Console, navigate to the EC2 dashboard by clicking the the **Services** button on the top left > **Compute** > **EC2**.
2. On the EC2 dashboard, click **Launch instance** to open the setup page.

*Tip: You can also search for ***EC2*** in the top search bar.*

### Configure the EC2 instance

*Configure your new EC2 instance using the following settings:*

#### Name and tags
1. For **Name**, enter `Web Server 1`
2. (Optional) Add an additional Tag to your instance.

*Note: Tags are strings that you can attach to a resource for organization purposes, each tag consisting of a key-value pair. Name is tag with a **key** of `Name` and a **value** of `Web Server 1`.*

#### Application and OS Images (Amazon Machine Image)
1. Ensure **Quick Start** and **Amazon Linux** are selected.
2. Under **Amazon Machine Image (AMI)**, ensure you are using a **Free tier eligible** image. 

*Note: The type of AMI you choose determines the Operating System (OS) that will run on the EC2 instance.*

#### Instance type
1. Under **Instance Type**, ensure that a **Free tier eligible** instance is selected.

*Note: The Instance Type defines the hardware resources assigned to the instance. Resources are detailed unerneath the Instance Type name.*

#### Key pair (login)
- If creating your first instance, click **Create new key pair**.
    1. Name your key pair.
    2. Ensure RSA is selected.
    3. Select a key format:
        - `.pem` for OpenSSH compatibility (can be used on macOS, Linux, and Windows).
        - `.ppk` for PuTTY compatibility.
    4. Click **Create key pair**
    5. Your new private key will download.
- If you have an existing key, select the key from the **Key pair name** drop-down.

*Note: The key pair you select allows you to connect to this instance via SSH after it launches. Although you will not need to do that in this lab, you are still required to select an existing key pair, or create a new one when launching an instance.*

#### Network settings
1. Next to Network settings, select **Edit**.
2. Keep the default settings for **VPC - required**, **Subnet**, **Availability Zone**, and **Auto-assign public IP**.

*Note: The Network indicates the virtual private cloud (VPC) you want to launch the instance into. You can have multiple networks—for example, one for **development**, a second for **testing**, and a third for **production**.*

3. Configure a new security group:
    - Ensure **Create a new security group** is selected.
    - **Security group name:** Clear the text and enter `Web Server`
    - **Description:** Clear the text and enter `Security group for my web server`
    - Choose **Remove** to remove the default SSH inbound rule.

*Note: A **security group** acts as a virtual firewall that controls traffic for one or more instances. When you launch an instance, you associate one or more security groups with it and add rules to allow traffic to or from its associated instances. You can modify these rules at any time, and the changes are automatically applied to all associated instances.*

#### Configure storage

1. Leave as default.

*Note: The instance will launch using a default Elastic Block Store (EBS) disk volume. This acts as the root volume (also known as a **boot volume**), which hosts the Amazon Linux 2023 guest operating system specified earlier.*

#### Advanced details

*A script will be configured to run on the instance as it launches.*

1. Click the arrow to expand the **Advanced details** panel.
2. Scroll to the seciton titled **User data - optional**.
3. In the text box, copy and paste the following code:

```bash
#!/bin/bash
yum update -y
yum -y install httpd
systemctl enable httpd
systemctl start httpd
echo '<html><h1>Hello World!</h1></html>' > /var/www/html/index.html
```

*Note: This bash script will run automatically with root user permissions when the instance boots for the first time. This script does the following:*

1. Updates the server
2. Installs an Apache web server (httpd)
3. Configures the web server to automatically start on boot
4. Activates the web server
5. Creates a simple webpage

#### Review the instance and launch

1. Review the **Summary** section to ensure the correct instance settings.
2. When you are ready, click **Launch instance** to create the new EC2 instance.
3. Once the launch has completed, you should see a Success message.
4. Click the **View all instances** button on the bottom right of the page to view the instance in the **Instances** dashboard.

*Note: The new instance will first appear in a Pending state, which means it is being launched. The state will then change to Running, indicating that the instance has started booting. This process may take a few minutes.*

5. Select the **Web Server 1** instance and review the information in the **Details** tab that displays in the lower pane.
    - Find and notate the IPv4 addressed labeled **Public IPv4 address**.
6. Before continuing, ensure the following statuses are as followed:
    - **Instance state:** *Running*
    - **Status check:** *3/3 checks passed*

*Note: This process may take a few minutes. Click the refresh icon underneath the *Instances* header to see the latest status of the instance more quickly.*

### Access your EC2 instance

*When you launched your EC2 instance, a script was provided that installed a web server and created a simple webpage. You will now access the content from that web server.*

#### Find your Public IP
1. From within the *Instances* dashboard, ensure your new EC2 instance is selected.
2. Ensure the **Details** tab is selected.
3. Within the **Instance Summary** section, copy the **Public IPv4 address** value to your clipboard.

*Note: A **public** address is an address that can be reached from the internet. Each instance that receives a public IP address is also given an external DNS hostname. This can be found in the section labeled **Public DNS**. AWS resolves this hostname to the **public** IP address of the instance when communication originates from outside its VPC. When communication originates from inside the VPC, the hostname is resolved to the **private** IPv4 address.*

4. Open a new tab in your web browser, paste the public IP address you just copied, and press **Enter**.

*Note: The webpage will not load. The security group must now be updated to allow access to the page.*

#### Update the Security Group

*The security group does not wllow allow inbound traffic on port 80, which is used for HTTP web requests. In this task, you will add the required rule to the security group.*

1. Return to the **AWS** browser tab.
2. In the left sidebar, navigate to the section titled **Network & Security**, click **Security Groups**.
3. Select the **Web Server** security group, which was created during the EC2 setup process.
4. In the lower pane, select the **Inbound rules** tab.
5. Click **Edit inbound rules** > **Add rule**.
6. Configure the rule with the following:
    - **Type:** HTTP
    - **Source:** Anywhere-IPv4
    - Choose **Save rules**

The new inbound HTTP rule creates an entry for IPv4 IP (`0.0.0.0/0`) and IPv6 IP addresses (`::/0`).

#### Test the rule

1. Return to the tab that you used to try to connect to the web server.
2. Refresh the page.

The page should display the message *Hello World!*

## Lab Teardown

Congratulations! You have completed the lab. Please stop your instance as shown in the [Learner Lab Guide](/posts/learner-lab-guide/).

1. Log out of the AWS Management Console.
    - In the upper-right corner of the page, choose your user name. Your user name begins with **voclabs/user**.
    - Choose **Sign out**.
2. Choose **End Lab** at the top of this page, and then select **Yes** to confirm that you want to end the lab.

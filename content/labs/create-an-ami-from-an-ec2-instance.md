{
   "date": "2026-12-09T20:17:17-06:00",
   "draft": false,
   "title": "Create an AMI From an EC2 Instance"
}
## Contents

- [Lab Overview](#lab-overview)
- [Step-by-step Instructions](#step-by-step-instructions)
  - [Navigate to EC2 Instances in the EC2 Dashboard](#navigate-to-ec2-instances-in-the-ec2-dashboard)
  - [Create the AMI from an existing Amazon EC2 instance](#create-the-ami-from-an-existing-amazon-ec2-instance)
  - [Create a new Instance from the AMI](#create-a-new-instance-from-the-ami)
- [Lab Teardown](#lab-teardown)
- [References](#references)

## Lab Overview

In this lab, you will create an Amazon Machine Image (AMI) based on an existing EC2 instance. For more information about AMIs, see [Amazon Machine Images (AMI)](https://docs.aws.amazon.com/AWSEC2/latest/WindowsGuide/AMIs.html).

## Step-by-step Instructions

Log in to your AWS Academy Learner Lab Canvas page and launch your AWS instance (see the [Learner Lab Guide](/posts/learner-lab-guide/) if you need help).

*Note: If you have previously reset your Amazon AWS Learner Lab, you will need to recreate the EC2 instanced detailed in [Create an EC2 Instance](/posts/create-an-ec2-instance).*

### Navigate to EC2 Instances in the EC2 Dashboard

1. From the AWS Console, navigate to the EC2 dashboard by clicking the the **Services** button on the top left > **Compute** > **EC2**.
2. In the left sidebar, navigate to the the **Instances** section.
3. Click **Instances**.

*Tip: You can also search for **EC2** in the top search bar.*

### Create the AMI from an existing Amazon EC2 instance

1. Right-click the instance that you want to use as the basis for your AMI.
2. Select **Images and templates** > **Create Image**.
3. From the **Create Image** page, add a name and a description for your image.
4. Click **Create Image** button on the bottom right of the page.
5. You will be taken back to the **Instances** dashboard, with a green status message at the top stating the image is being created.

*To view your new AMI, select **AMIs** in the **Images** section of the left sidebar.*

### Create a new Instance from the AMI

1. From the **Instances** dashboard, click **Launch instance**
2. Follow the steps from the previous lab, [Create an EC2 Instance](/posts/create-an-ec2-instance) to configure the new instance, with the following changes:
  - When selecting an AMI, click **My AMIs** > Select the image you just created.
  - In the **Network settings** section, select your existing security group to skip the *Update the Security Group* section of the tutorial.
  - When adding the script in the **Advanced details** section, add the following script instead:

```bash
#!/bin/bash
yum update -y
yum -y install httpd
systemctl enable httpd
systemctl start httpd
echo '<html><h1>Hello World2!</h1></html>' > /var/www/html/index.html
```

3. Once completed, the page should display the message Hello World2!

## Lab Teardown

Congratulations! You have completed the lab. Please stop your instance as shown in the [Learner Lab Guide](/posts/learner-lab-guide/).

1. Log out of the AWS Management Console.
    - In the upper-right corner of the page, choose your user name. Your user name begins with **voclabs/user**.
    - Choose **Sign out**.
2. Choose **End Lab** at the top of this page, and then select **Yes** to confirm that you want to end the lab.

## References

How do I launch a new EC2 instance from a custom AMI?

- <https://www.youtube.com/watch?v=Kg1XRjOHqFY&t=153s>

Amazon Web Services, Inc. (2024). *Creating an AMI from an Amazon EC2 Instance*.

- <https://docs.aws.amazon.com/toolkit-for-visual-studio/latest/user-guide/tkv-create-ami-from-instance.html>

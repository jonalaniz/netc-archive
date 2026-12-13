{
   "date": "2026-12-09T15:08:11-06:00",
   "draft": false,
   "title": "Create a VPC"
}
## Contents

- [Lab Overview](#lab-overview)
- [Step-by-step Instructions](#step-by-step-instructions)
  - [Navigate to the VPC Console and Create VPC page](#navigate-to-the-vpc-console-and-create-vpc-page)
  - [Configure the VPC](#configure-the-vpc)
- [References](#references)

## Lab Overview

In this lab you will create a simple VPC. This lab is formatted as a standalone guide with optional configuration for resources such as subnets, route tables, internet gateways, and NAT gateways. Specific configuration settings for your lab, such as subnet configuration, can be found in the network diagram [here]() as well as the accomanying video [here]().

*For sample VPC configurations see [VPC examples](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-examples-intro.html).*

## Step-by-step Instructions

Log in to your AWS Academy Learner Lab Canvas page and launch your AWS instance (see the [Learner Lab Guide](/posts/learner-lab-guide/) if you need help).

### Navigate to the VPC Console and Create VPC page

1. From the AWS console, navigate to the VPC dashboard by clicking the **Services** button on the top left > **Networking & Content Delivery** > **VPC**.
2. On the VPC dashboard, click **Create VPC** to open the setup page.

### Configure the VPC

*Configure your new VPC using the following settings:*

1. For **Resources to create**, choose **VPC and more**.
2. Keep **Name tag auto-generation** selected to generate resource Name tags automatically.
3. For **IPv4 CIDR block**, enter a *required* IPv4 address range for the VPC.
    - (Optional) To support IPv6 traffic, choose **IPv6 CIDR block**, **Amazon-provided IPv6 CIDR block**.
4. Choose a **Tenancy** option to determine whether EC3 instances run on shared or dedicated hardware:
    - **Default:** Instances use the tenacity attribute specified at launch (see [Launch an instance using defined parameters](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-launch-instance-wizard.html)). *Required if using AWS Outposts.*
    - **Dedicated:** Instances always run as [Dedicated Instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/dedicated-instance.html) (single-tenant hardware).
5. For **Number of Availability Zones (AZs)**, select at least two for production environments. Expand **Customize AZs** to pick specific zones, or leave it as-is for AWS to choose automatically.
6. Select the **Number of public subnets** and **Number of private subnets**. Expand **Customize subnets CIDR blocks** to define custom IP ranges, or let AWS assign them automatically.
    - (Optional) If private subnet resources need IPv4 internet access, select the number of AZs for **NAT gateways** (one per AZ is recommended for production). Note that NAT gateways incur changes; see [Pricing for NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-pricing.html).
    - (Optional) If resources in a private subnet need access to the public internet over IPv6, for **Egress only internet gateway**, choose **Yes**.
    - (Optional) To access Amazon S3 directly from your VPC, set **VPC endpoints** to **S3 Gateway** (see [Gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html)).
    - (Optional) Under **DNS options**, both domain name resolution settings are enabled by default; clear them only if your architecture requires it.
    - (Optional) To add a tag to your VPC, expand **Additional tags**, choose **Add new tag**, and enter a tag key and a tag value.
7. Review the **Preview** pane to verify resource relationships (solid lines) and traffic routes to gateways or endpoints (dotted lines). You can view this layout anytime after creation under the **Resource map** tab (see [Visualize the resources in your VPC](https://docs.aws.amazon.com/vpc/latest/userguide/view-vpc-resource-map.html)).
8. When finished, click **Create VPC**.

## References

Amazon Web Services, Inc. (2024). *Create a VPC on AWS*.

<https://docs.aws.amazon.com/vpc/latest/userguide/create-vpc.html>

{
   "date": "2026-12-09T20:17:37-06:00",
   "draft": true,
   "title": "Create a NAT Gateway"
}
## Contents

- [Lab Overview](#lab-overview)
- [Step-by-step Instructions](#step-by-step-instructions)
  - [Lab Steps](#lab-steps)
- [Lab Complete](#lab-complete)

## Lab Overview

*[Figure: AWS VPC architecture diagram showing VPC 172.16.0.0/16, Availability Zone A, Public Subnet 1 (172.16.1.0/24) with Amazon EC2, Private Subnet 1 (172.16.2.0/24), Internet Gateway, NAT gateway, and DNS Resolution — see original PDF]*

## Step-by-step Instructions

You’ll need to download PUTTY and Pageant to complete this lab. Once downloaded, create shortcuts on your taskbar or desktop. Go to:

<https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html>

- **putty.exe (the SSH and Telnet client itself)**
    - 64-bit x86: `putty.exe` (signature)
- **pageant.exe (an SSH authentication agent for PuTTY, PSCP, PSFTP, and Plink)**
    - 64-bit x86: `pageant.exe` (signature)

Here’s what the Putty and Pageant Icons look like on the taskbar

*[Image: PuTTY and Pageant taskbar icons — see original PDF]*

### Lab Steps

1. Create VPC (*firstname-VPC*) 172.16.0.0/16
2. Create Public Subnet (*Public*) 172.16.1.0/24
3. Create IGW (*firstname-IGW*) (remember to attach to VPC)
4. Create Public Route Table (*PublicRT*) (Add subnet association for 172.16.1.0 and add route to 0.0.0.0/0 using the *firstname-IGW*)
5. Create Security Group (*firstname-SG*) NOTE: We’re going to use this SG for both EC2s in public and private subnets. (The security group will allow all (0.0.0.0/0) outbound and inbound access.)
6. Create EC2 in Public Subnet (*linux1*) (create a key pair with your name) (Make sure EC2 is in your VPC, and the public subnet 172.16.1.0/24)
7. Access EC2 from Putty via its public IP. Copy the public IP, go to PUTTY, paste in public IP, and attach key name (downloaded in your downloads folder).
8. Test connectivity to the Internet through the Internet Gateway to Google.com. (wget and ping commands). For example: `wget www.google.com` (copy the IP) and then `ping ipaddress` (you can do a CTRL+C to cancel the echo requests) (When done exit PUTTY by keying in “exit”) **Create a Screenshot showing successful echo-reply from Google or Facebook webserver.**
9. Create Private Subnet (*Private*) 172.16.2.0/24
10. Create NAT Gateway in Public Subnet (*firstname-NAT*) (wait till available). Assign EIP to the NAT gateway.
11. Create Private Route Table (*PrivateRT*) (Add subnet association for 172.16.2.0 and add route to 0.0.0.0/0 using the *firstname-NAT*)
12. Create EC2 in Private Subnet (*linux2*) (use existing keypair with your name) (Make sure EC2 is in your VPC, and the private subnet 172.16.2.0/24)
13. After Instance Checks passed, copy the private IP of linux2 and paste it to a notepad or word doc

    (i.e.172.16.2.86)

14. Go to public instance and copy the public key and PUTTY in again, this time use Pageant (add the key) then go to PUTTY and copy public IP, attach key, with forwarding enabled in PUTTY
15. Once logged into linux1 (public), we will need to SSH into linux2 (private). Here’s the command: `ssh -l ec2-user privateIPaddress` (Repeat step 8 to test internet connectivity through the NAT Gateway). **Create a screenshot showing successful echo-reply from the Google or Facebook webserver.**

## Lab Complete

*Delete the NAT Gateway and then Release the Elastic IP (EIP) address, end the lab and click RESET to wipe everything clean*

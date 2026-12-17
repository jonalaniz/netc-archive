+++
date = '2026-12-14T00:51:07-06:00'
draft = false
title = 'I Lost My Key-Pair, Now What?'
+++

## Contents

- [Overview](#overview)
- [Create a new key pair](#create-a-new-key-pair)
- [Extract the public key](#extract-the-public-key)
- [Add the public key to your EC2 instance](#add-the-public-key-to-your-ec2-instance)
- [Test the connection](#test-the-connection)

## Overview

Accidentally lost your key pair and can't access your EC2 instance? You came to the right place. As long as you can connect through **EC2 Instance Connect** in the AWS Console, you can generate a new key pair and replace the old public key on your instance.
## Create a new key-pair

1. Navigate to the **EC2 dashboard**.
2. In the left sidebar, under **Network & Security**, click **Key pairs**.
3. Click **Create key pair**
4. Name your key pair, select `.pem` as the key file format, and click **Create key pair** to download it.
5. Save the `.pem` somewhere safe!

## Extract the public key

Now that the key pair has been generated, you need to extract the public key from the `.pem` file so it can be added to the EC2 instance. Open your preferred terminal application and run the following commands:

1. Restrict the file permissions on the private key (replacing `/path/to/key.pem` with the actual path to your file):

```bash
chmod 600 /path/to/key.pem
```

2. Add the new key to your SSH agent:

```bash
ssh-add /path/to/key.pem
```

3. Extract the public key

```bash
ssh-keygen -y -f /path/to/key.pem
```

4. Select and copy the entire key, it should start with `ssh-rsa`.

## Add the public key to your EC2 instance

1. Return to the in the EC2 Dashboard and click **Instances** in the left sidebar.
2. Select the EC2 instance you need to update.
3. Click the **Connect** button in the top toolbar to open the*Connect to Linux instance* page.
4. Click **Connect** to open the AWS Terminal.
5. Run the command below to open the authorized_keys file in the vim text editor:

```bash
vim /home/ec2-user/.ssh/authorized_keys
```

You should now see the previous public key starting with `ssh-rsa`. Use the following steps to replace it.

1. In the terminal, make sure you are in vim command mode (press Esc), then type dd to delete the existing line.
2. Press i to enter insert mode, right-click inside the terminal, and select Paste to insert your new public key.
3. Press Esc, type :wq, and press Enter to save and quit.
4. Close the browser terminal tab.

*Note: You will need to repeat this section for any EC2 instances that need their keys replaced.*

## Test the connection

You should now be able to connect to the EC2 instance from your computer using the following:

```bash
ssh ec2-user@<public-ip-address>
```

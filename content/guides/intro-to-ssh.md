+++
date = '2026-12-13T19:23:13-06:00'
draft = true
title = 'Intro to SSH'
+++

## Contents

## Overview

Secure Shell (SSH) is a protocol for securely accessing and administering devices over a network. It allows you to interact with the remote host through a terminal, much like if you were connected directly.

In this guide, we will go over the basics of establishing an SSH connection including key-based authentication using `.pem` files with OpenSSH, and `.ppk` files with PuTTY/Pageant.

## Using SSH

Most modern operating systems support OpenSSH, allowing you to establish SSH connections without installing additional software.

### OpenSSH (Linux, macOS, and Windows)

OpenSSH works similarly across operating systems. The primary difference is which terminal application you use to access it.

#### Open a Terminal

- Windows (Windows Terminal)
    - Open the Start Menu and search for **Windows Terminal**.
    - Ensure your terminal is running PowerShell.
        - If the tab displays **Command Prompt**, click the dropdown arrow next to the new tab button and select **PowerShell**.
    - Your prompt should begin with PS, followed by your current directory.
    
- macOS (Terminal)
    - Open Launchpad or press `Command+Space` to launch Spotlight.
    - Search for **Terminal** and press Enter.
    
- Linux 
    - Open your preferred terminal application. Depending on your distribution and desktop environment, this may be GNOME Terminal, Konsole, or another terminal emulator.
    
#### Use SSH

The basic syntax for using SSH is as follows:

```
ssh user@address
```

#### Adding your key-pair



```
chmod 600 /path/to/your/key
ssh-add /path/to/your/key
```

### PuTTY (Windows)

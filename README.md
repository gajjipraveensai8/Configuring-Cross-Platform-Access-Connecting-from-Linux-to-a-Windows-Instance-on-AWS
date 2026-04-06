# Configuring Cross-Platform Access: Connecting from Linux to a Windows Instance on AWS

##  Project Overview
This project demonstrates how to launch a Windows virtual machine in AWS using Amazon EC2 and access it from a Linux system using Remote Desktop Protocol (RDP).

## Objective
To configure cross-platform access by connecting a Linux machine to a Windows EC2 instance.

## Technologies Used
- AWS EC2
- Windows Server
- Linux OS
- Remote Desktop Protocol (RDP)

## Steps Performed

1. Logged into AWS Management Console
2. Launched a Windows EC2 instance
3. Selected instance type (t2.micro - free tier)
4. Created a key pair (.pem file)
5. Configured security group to allow RDP (Port 3389)
6. Launched the instance and waited for status checks
7. Retrieved administrator password using key pair
8. Connected to instance using RDP from Linux
9. Verified connection using PowerShell commands
## Output

- Successfully connected from Linux to Windows VM
- Windows desktop accessed via RDP
##  Video
[Watch on YouTube](https://youtu.be/AtK1E-xbl50?si=Os65BsaS2rIu7kqx)

## Learning Outcome
- Understanding AWS EC2 instance creation
- Configuring security groups
- Cross-platform connectivity
- Remote Desktop Protocol usage
##  Author
Gajji Praveen Sai

# Basic-linux-server-setup
https://roadmap.sh/projects/ssh-remote-server-setup

1. Server Setup

Created an EC2 instance on Amazon Web Services (AWS).

Selected Ubuntu 22.04 as the operating system.

Used an existing AWS key pair to initially access the server.

2. Created Two SSH Key Pairs Locally

On my local machine, I generated two SSH key pairs:

ssh-keygen -t ed25519 -f ~/.ssh/arch_key1
ssh-keygen -t ed25519 -f ~/.ssh/arch_key2


This created:

arch_key1 and arch_key1.pub

arch_key2 and arch_key2.pub

3. Added Public Keys to Server

Logged into the EC2 instance and added both public keys to:

/home/ubuntu/.ssh/authorized_keys


Ensured proper permissions:

chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
chown -R ubuntu:ubuntu ~/.ssh

4. Verified SSH Access Using Both Keys

Successfully connected using:

ssh -i ~/.ssh/arch_key1 ubuntu@server-ip
ssh -i ~/.ssh/arch_key2 ubuntu@server-ip

5. Configured SSH Aliases

Created ~/.ssh/config file on local machine:

Host arch-ec2-key1
    HostName server-ip
    User ubuntu
    IdentityFile ~/.ssh/arch_key1
    IdentitiesOnly yes

Host arch-ec2-key2
    HostName server-ip
    User ubuntu
    IdentityFile ~/.ssh/arch_key2
    IdentitiesOnly yes


Verified connection using:

ssh arch-ec2-key1
ssh arch-ec2-key2

6. (Optional) Installed Fail2ban

On the server:
sudo apt update
sudo apt install fail2ban -y
sudo systemctl enable fail2ban

sudo apt update
sudo apt install fail2ban -y
sudo systemctl enable fail2ban

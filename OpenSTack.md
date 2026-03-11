Implementation of OpenStack with user and private network creation

Minimum Requirements

Ubuntu 18.04 Installation

User with sudo privileges

4 GB RAM

2 vCPUs

Hard disk capacity of 10 GB

Internet connection

Step 1 : Update and Upgrade the System
Command
sudo apt update
sudo apt upgrade

Reboot the system

sudo reboot
Step 2 : Create Stack User and Assign Sudo Privileges
Command
sudo adduser -s /bin/bash -d /opt/stack -m stack

Assign sudo privileges

echo "stack ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/stack

Switch to stack user

su - stack
Step 3 : Install Git and Download DevStack
Command
sudo apt install git -y

Clone DevStack repository

git clone https://git.openstack.org/openstack-dev/devstack
Step 4 : Create DevStack Configuration File

Navigate to devstack directory

cd devstack

Create configuration file

vim local.conf

Add the following content

[[local|localrc]]

ADMIN_PASSWORD=StrongAdminSecret
DATABASE_PASSWORD=$ADMIN_PASSWORD
RABBIT_PASSWORD=$ADMIN_PASSWORD
SERVICE_PASSWORD=$ADMIN_PASSWORD

HOST_IP=10.208.0.10
Step 5 : Install OpenStack using DevStack

Run the installation script

./stack.sh

Following services will be installed

Horizon – OpenStack Dashboard

Nova – Compute Service

Glance – Image Service

Neutron – Network Service

Keystone – Identity Service

Cinder – Block Storage Service

Placement – Placement API

Step 6 : Access OpenStack Dashboard

Open browser and enter

https://server-ip/dashboard

Login using credentials

Username : admin
Password : StrongAdminSecret
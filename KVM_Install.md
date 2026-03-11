Installation and Configuration of virtualization using KVM

Step 1 : Check CPU Virtualization Support
Command
sudo grep -c "svm\|vmx" /proc/cpuinfo
Step 2 : Install KVM and Required Packages
Command
sudo apt-get install qemu-kvm libvirt-bin bridge-utils virt-manager
Step 3 : Add User
Command
sudo adduser rait
Step 4 : Add User to libvirt Group
Command
sudo adduser rait libvirt
Step 5 : Open Virtual Machine Manager
Command
virt-manager
Step 6 : Create a New Virtual Machine
Step 7 : Install Windows Operating System on Virtual Machine
Step 8 : Installation of Windows on Virtual Machine
Step 9 : Installation of Windows 7 on Virtual Machine
Step 10 : Initialization of Windows on Virtual Machine
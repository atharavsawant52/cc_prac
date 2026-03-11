Using AWS Flow Framework develop application that includes a simple workflow. Workflow calls an activity to print Hello World to the console.

Step 1 : Open Terminal and Update the System
Command
sudo apt-get update && sudo apt-get upgrade
Step 2 : Download awscliv2.zip file
Command
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
Step 3 : Download awscliv2.sig file
Command
curl -o awscliv2.sig https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip.sig
Step 4 : Unzip awscliv2.zip file
Command
unzip awscliv2.zip
Step 5 : Install AWS CLI
Command
sudo ./aws/install
Step 6 : Install AWS SAM CLI
Command
pip3 install aws-sam-cli
Step 7 : Initialize SAM CLI
Command
sam init

Select Option 1 : AWS Quick Start Templates

Step 8 : Select Template
Hello World Example
Step 9 : Select Runtime

Type N if asked to use most popular runtime.

Check Python version:

python --version

Select the option according to Python version.

Example:

Option 19 – Python 3.11
Step 10 : Select Package Type
Zip
Step 11 : Choose Yes for remaining options

Enter project name

Example

sam-app-test
Step 12 : Go to Project Folder
Command
cd sam-app-test

Invoke HelloWorldFunction

sam local invoke "HelloWorldFunction"

Output should show

StatusCode: 200

If Docker error occurs install Docker

sudo snap install docker
Step 13 : Start Local API
Command
sam local start-api

Open the generated URL in browser.
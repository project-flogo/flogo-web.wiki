# Deploy to AWS

This document describe how to deploy flogo web to AWS

## Step 1: Choose an Amazon Machine Image (AMI)
![](https://cloud.githubusercontent.com/assets/7562719/15240017/983eb7f8-189b-11e6-8ae0-62dd3af227be.png)
Selecte: **Ubuntu Server 14.04 LTS**
![](https://cloud.githubusercontent.com/assets/7562719/15240027/9fba820a-189b-11e6-86aa-58bec15a92ed.png)

## Step 2: Choose an Instance Type
![](https://cloud.githubusercontent.com/assets/7562719/15240029/a6881d0e-189b-11e6-81f8-945e71ce34fe.png)
Select: **c4.xlarge**

## Step 3: Configure Instance Details
![](https://cloud.githubusercontent.com/assets/7562719/15240031/abba4dce-189b-11e6-9647-6f547d1d9baa.png)
Use the default settings

## Step 4: Add Storage
![](https://cloud.githubusercontent.com/assets/7562719/15240035/b1067726-189b-11e6-9da3-0db33aab82f0.png)
Use the default settings

## Step 5: Tag Instance
![](https://cloud.githubusercontent.com/assets/7562719/15240035/b1067726-189b-11e6-9da3-0db33aab82f0.png)
You can give "Name", "flogo-server"

## Step 6: Configure Security Group
![](https://cloud.githubusercontent.com/assets/7562719/15240247/202cbde4-189d-11e6-9e34-70d7f4a14506.png)
Select "flogo-server". Don't suggest you create new one

## Step 7: Review Instance Launch
![](https://cloud.githubusercontent.com/assets/7562719/15240290/7d7efd5e-189d-11e6-887f-9bea74123787.png)
Review then click **Launch**

Select Key pair 
![](https://cloud.githubusercontent.com/assets/7562719/15240312/a258556c-189d-11e6-9a01-ec6ccef9b1da.png)
Don't suggest you create new key pair. Please select "Choose an existing key pair", then select "flogo-server-admin"

You can find it on [https://github.com/TIBCOSoftware/flogo-web/tree/develop/aws-deploy/certificate](https://github.com/TIBCOSoftware/flogo-web/tree/develop/aws-deploy/certificate)

## Step 8: Connect server
![image](https://cloud.githubusercontent.com/assets/7562719/15240436/78c17bba-189e-11e6-8060-f93c8bdf3fc3.png)

```
cd [flogo-web-path]/aws-deploy/certificate
sudo ssh -i "flogo-server-admin.pem" ubuntu@[url]
```

1. flogo-web-path: where you put your flogo-web code
2. Update the url to the aws instance you want to connect

## Step 9: Install GIT
When you are connected to the instance with ssh install GIT with these commands.

```
sudo apt-get update
sudo apt-get -y install git
```

### Step 10: Download repo

First cache git credentials

```
git config --global credential.helper 'cache --timeout=36000'
```

Then clone the repo. If you want to clone the develop branch use the --branch flag

```
git clone https://github.com/TIBCOSoftware/flogo-web.git   --branch develop
```

### Step 11: Install required software

Go to the folder **flogo-web/aws-deploy/install/**
Run the file **install.sh**

When the process is done, exit from ssh terminal and log again to refresh environment variables.

### Step 12: Install Flogo Web

Go to the folder **flogo-web**
Execute **aws.sh** file, it should start the Flogo web server, the engine and the services used by the application.

### Step 13: Configure port 80
In order to access to the app with the 80 port we need to execute this command which will  redirect all the traffic from the 80 port to 3010 port.

```
sudo iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-ports 3010
```


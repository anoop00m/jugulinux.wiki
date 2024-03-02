This article explains how to add an EC2 instance to an AutoScalingGroup and explains how AutoScalingGroup automatically creates new instance when the running instance is down/terminated by any cause

* Step 1 : Create an EC2 instance "App-server"
* Step 2 : Create AMI of the instance "App-server-image"
* Step 3 : Create launch configuration "App-lc"
* Step 4 : Create AutoScalingGroup "App-asg'
* Step 5 : Attach instance "shopping-app" to AutoScalingGroup "App-asg'
* Step 6 : Terminate instance from EC2 console
* Step 7 : Understanding how AutoScalingGroup creates the same instance with the AMI provided

[Step 1 : Create an EC2 instance "App-server"](https://github.com/anoop00m/jugulinux/wiki/How-to-add-an-EC2-instance-to-an-AutoScalingGroup)

)**1. Create a Security group : SG is instance level firewall to allow only selected ports to enter into the instance**

EC2 console >> Security Group under "Network/Security" >> Click on Create Security Group

![image](https://github.com/anoop00m/jugulinux/assets/108973116/47771241-0a5d-482d-953b-1ec0a8369bd0)

Enter Security Group name

Enter description

Select the VPC

Under Inbound Rule > Click Add rule Type : HTTP, Source : Anywhere IPv4 (Other options automatically fills up)

Add another rule Type : HTTPS, Source : Anywhere IPv4 (Other options automatically fills up)

![image](https://github.com/anoop00m/jugulinux/assets/108973116/82c9215d-8524-4ed5-8f1b-dd7be4dff056)
![image](https://github.com/anoop00m/jugulinux/assets/108973116/c81a28bb-944b-4c93-b7c9-b419af3fff96)

Under Outbound Rule > All the traffic which goes out of the instance to anywhere (0.0.0.0/0) are allowed

Click on Create Security Group

[2. Create an EC2 instance "WebApp-server"](How-to-add-an-EC2-instance-to-an-AutoScalingGroup#2-create-an-ec2-instance-app-server)

Click on Launch Instance on the EC2 console panel

![image](https://github.com/anoop00m/jugulinux/assets/108973116/f7515939-3231-40b8-a404-fb3d165855d7)

**Enter the Instance name**


Select the AMI as Amazon Linux

![image](https://github.com/anoop00m/jugulinux/assets/108973116/07648e21-d33a-44a7-b487-a3cff1809d69)


Instance Type

t2.micro - which comes under free tier

Key Pair

Select if you have already Or Create New key Pair

Note : Make sure you have the private key in hand

![image](https://github.com/anoop00m/jugulinux/assets/108973116/8f46a119-272a-4ffa-90c9-6569de804d3a)


**Network Settings**

If you keep default, AWS would create the instance in any of the subnet under the default vpc

If you want the instance to be created in a specific AZ, please click on "Edit" in the "Network Settings"

![image](https://github.com/anoop00m/jugulinux/assets/108973116/1eea5fee-b92d-4381-aede-73a9af6a4b2a)

If the instance is to be created in the subnet ap-south-1a, Choose the same

![image](https://github.com/anoop00m/jugulinux/assets/108973116/4cb20097-c38d-4523-b1ee-be6bd8efdc81)

Auto Assign Public IP - Auto enabled

This option would allocate a public IP automatically during the instance creation

![image](https://github.com/anoop00m/jugulinux/assets/108973116/e4380ae4-38da-4c4f-be61-7b2a9379ac48)

**Firewall (security groups)**

Enable checkbox "Select existing security group" as we have already created a security group

Choose the security group from the drop down

![image](https://github.com/anoop00m/jugulinux/assets/108973116/fc39f064-f1a8-46a8-be48-ca000b373f53)


**Configure Storage**

By default, 8GB root volume (instance store) is created

![image](https://github.com/anoop00m/jugulinux/assets/108973116/78008807-1cb8-4e20-a728-474d9c3aa796)

Click on Launch Instance

![image](https://github.com/anoop00m/jugulinux/assets/108973116/9928bf24-39d0-42f9-acdb-ed28472eb467)

The instance "WebApp-server" would be created and in running status


[Step 3 : Create launch configuration "App-lc"](https://github.com/anoop00m/jugulinux/wiki/How-to-add-an-EC2-instance-to-an-AutoScalingGroup#2-create-an-ec2-instance-app-server)





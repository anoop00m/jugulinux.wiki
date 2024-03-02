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

[2. Create an EC2 instance "App-server"](How-to-add-an-EC2-instance-to-an-AutoScalingGroup#2-create-an-ec2-instance-app-server)






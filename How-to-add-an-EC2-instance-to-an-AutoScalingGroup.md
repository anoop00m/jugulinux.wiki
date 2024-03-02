This article explains how to add an EC2 instance to an AutoScalingGroup and explains how AutoScalingGroup automatically creates new instance when the running instance is down/terminated by any cause

* Step 1 : Create an EC2 instance "WebApp-server"
* Step 2 : Create AMI of the instance "WebApp-server-image"
* Step 3 : Create launch configuration "WebApp-lc"
* Step 4 : Create AutoScalingGroup "WebApp-asg'
* Step 5 : Attach instance "shopping-app" to AutoScalingGroup "WebApp-asg'
* Step 6 : Terminate instance from EC2 console
* Step 7 : Understanding how AutoScalingGroup creates the same instance with the AMI provided

[Step 1 : Create an EC2 instance "WebApp-server"](https://github.com/anoop00m/jugulinux/wiki/How-to-add-an-EC2-instance-to-an-AutoScalingGroup)

**1. Create a Security group : SG is instance level firewall to allow only selected ports to enter into the instance**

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


[Step 3 : Create launch configuration "WebApp-lc"](https://github.com/anoop00m/jugulinux/wiki/How-to-add-an-EC2-instance-to-an-AutoScalingGroup#2-create-an-ec2-instance-app-server)

Go to the EC2 console >> Instances

Select the Instance of which you want to create the Image

Click on Actions >> Image and Templates >> Create Image

![image](https://github.com/anoop00m/jugulinux/assets/108973116/90d22971-1fb0-44a3-bd65-d7291d5dbd17)

Enter the Image name "WebApp-server-image"

Enter the description "WebApp-server-image"

No reboot "Enable" - Keep it disabled as it (recommended) If you do not want to instance to rebooted while taking the image, enable the checkbox

![image](https://github.com/anoop00m/jugulinux/assets/108973116/70a3a34f-4b8e-45ce-9127-0f5a9baef365)

Leave the default Tag option

Click "Create Image"

![image](https://github.com/anoop00m/jugulinux/assets/108973116/141dfe7f-9ce5-47e1-8ccb-48c356310623)

AMI's can be seen from the Images >> AMIs option in the EC2 console

![image](https://github.com/anoop00m/jugulinux/assets/108973116/a6872004-5d22-44c2-8f4c-d033ced902c6)


[Step 3: Create launch configuration "WebApp-lc"](https://github.com/anoop00m/jugulinux/wiki/How-to-add-an-EC2-instance-to-an-AutoScalingGroup#step-3-create-launch-configuration-app-lc)

Creation of AutoScalingGroup requires a launch configuration as it contains the template of the EC2 instance specification which the AutoScalingGroup is going to create

Launch Configuration is immutable, hence it is not modifiable

To create launch configuration,

Click on launch template option under Instances

![image](https://github.com/anoop00m/jugulinux/assets/108973116/e53a7aab-3fda-425f-9dda-f7c47797cdfa)

Enter the Launch template name as "Webapp-lc"

Template version description name as "Webapp-lc"

Select the AMI that we created in the name of "App-server-image"

Select the Instance Type as t2.micro

![image](https://github.com/anoop00m/jugulinux/assets/108973116/a224f150-fb18-4f6d-abb6-4baf9718b5aa)
![image](https://github.com/anoop00m/jugulinux/assets/108973116/233a9171-65f1-4d87-8ac7-d25fd94b8b00)

In the Network settings 

Subnet - ap-south-1a
Firewall (security groups) - Select existing security group 
Common security groups - Freedom

![image](https://github.com/anoop00m/jugulinux/assets/108973116/fe446396-cbb7-4f21-9ee3-47ee41306c14)

**Storage (volumes) **

Volume of the AMI which is attached in the Launch configuration is implicitly attached so that every instance that are created by the AutoScalingGroup would have the same data

![image](https://github.com/anoop00m/jugulinux/assets/108973116/30c33266-76fb-4426-b474-4131066b94a4)


Click "Create launch configuration"

Launch configuration is created successfully

![image](https://github.com/anoop00m/jugulinux/assets/108973116/9dfd7361-2440-4107-bf84-11ceee95222c)


**Step 4 : Create AutoScalingGroup "WebApp-asg'**

Navigate to EC2 console >> Auto Scaling >> Auto Scaling Groups >> Create Auto Scaling Group

![image](https://github.com/anoop00m/jugulinux/assets/108973116/fd6a37f4-df93-404e-9ac8-cf28da6716bd)

Enter Auto Scaling group name as "WebApp-asg"

![image](https://github.com/anoop00m/jugulinux/assets/108973116/d9ac60e2-28fb-48b2-8070-32041aa508d5)


Click on "Launch template"

Under Launch template, Select "Web-App-lc"

![image](https://github.com/anoop00m/jugulinux/assets/108973116/055deedb-6ed4-441b-8c56-c72edde954d7)

Click on Next

Choose instance launch options

Select Default VPC
Availability Zones and subnets >> Select the AZs in which instances can be created by the AutoScalingGroup

![image](https://github.com/anoop00m/jugulinux/assets/108973116/a295b9c1-d8af-419d-a9b7-b5b8f21696f3)

Load Balancing

![image](https://github.com/anoop00m/jugulinux/assets/108973116/0eec1e2a-1997-41c0-956d-b931953afa40)


Health checks

EC2 health checks - Always Enabled

Health check grace period - 120Sec - The instance that is created during the instance creation and initialization would be delayed for EC2 health check

![image](https://github.com/anoop00m/jugulinux/assets/108973116/fe7a0fcd-8a6b-4832-aaac-4362f4aefc38)


Group size 

Configure group size and scaling policies - optional

Desired capacity - 0 Minimum capacity - 0 Maximum capacity - 1

![image](https://github.com/anoop00m/jugulinux/assets/108973116/2fc3124f-5e07-4826-b2bf-46ff615842ff)

Add Tags - Tags has to be added so that instances that are created by AutoScalingGroup

![image](https://github.com/anoop00m/jugulinux/assets/108973116/d49a2b3c-2be2-47af-806a-3711f30b33ae)

Under Review page, click "Create auto scaling group"

![image](https://github.com/anoop00m/jugulinux/assets/108973116/d2b8c5fe-6181-4c36-af1a-62557cd3d5b5)


**Step 5 : Attach instance "Web-App-server" to AutoScalingGroup "Web-App-asg'**

To attach an existing instance to the AutoScalingGroup, Navigate to EC2 console

Select the instance to be added >> Actions >> Instance settings >> Attach to AutoScalingGroup

![image](https://github.com/anoop00m/jugulinux/assets/108973116/b88e4d26-1d24-48ed-85a0-d93b88f40f52)

AutoScaling Group >> Select the "Web-App-asg" from the drop down

![image](https://github.com/anoop00m/jugulinux/assets/108973116/a50c30d7-c1c4-404e-ac39-66999bb4aeb2)


Navigate to EC2 console >> AutoScaling Groups >> Click on the "Web-App-asg"

Under Activity History, you can see the activity of EC2 instance that is attached to AutoScalingGroup

![image](https://github.com/anoop00m/jugulinux/assets/108973116/33d431aa-a5fd-438a-931d-a542ee8467c1)


Under "Instance Management", you can see the instance that is attached to AutoScalingGroup

![image](https://github.com/anoop00m/jugulinux/assets/108973116/e7a00d17-e9f5-47b3-8e44-9727fedbdea4)


**Step 6 : Terminate instance from EC2 console**


Now, creating a disaster by terminating the instance that we attached to the AutoScalingGroup. AutoScalingGroup would create a new instance from the AMI mentioned in the launch configuration.

Navigate to EC2 console >> Instances >> Select the instance >> Instance state >> Terminate Instance

![image](https://github.com/anoop00m/jugulinux/assets/108973116/225f6589-0cce-4908-bae3-d16fb878c075)

Click on Terminate on the confirmation page

![image](https://github.com/anoop00m/jugulinux/assets/108973116/68e49830-cdba-4164-8e02-0527522c575b)


**Step 7 : Understanding how AutoScalingGroup creates the same instance with the AMI provided**

Instance is getting terminated and a new instance is getting created by the AutoScalingGroup.

![image](https://github.com/anoop00m/jugulinux/assets/108973116/10f7322d-ec8b-44ee-9f2a-5bfe20ca5d65)

Now refreshing the activity section of AutoScalingGroup, we can see 2 new activities are logged, one is about previous instance termination and one is about new instance creation.

![image](https://github.com/anoop00m/jugulinux/assets/108973116/80d5b61f-5aca-4d44-8e18-016c5d63e129)


Hope this blog find you helpful. Thank you !
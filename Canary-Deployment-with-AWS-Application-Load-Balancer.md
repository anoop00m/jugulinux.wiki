In this section, we will learn how to deploy new releases/updates of your application without affecting the performance ensuring high availability and reliability. We will leverage the features of Application Load balancer to implement canary deployment.


# What is Canary deployment ?

Canary deployment is a technique used to mitigate risks when rolling out new versions of an application by gradually shifting traffic from the old version to the new one. This document outlines how to implement canary deployment using AWS Application Load Balancer (ALB) to ensure zero downtime during the deployment process.

#### 1. Deploying the new version of your software to a subset of your infrastructure, to which no users are routed

![image](https://github.com/anoop00m/jugulinux/assets/108973116/a5ec9e9a-552a-47dc-84c3-f73b2518d0ed)

#### 2. Routing a small percentage of users to New version while routing max users to current version

![image](https://github.com/anoop00m/jugulinux/assets/108973116/2a23ead1-3512-4bd0-be6c-ee01e41bed34)

#### 3. Decommission the old infrastructure when all the users are routed to the new version

![image](https://github.com/anoop00m/jugulinux/assets/108973116/a98945cd-79a9-42b7-ae26-696eaa986b6e)


Lets see how we can implement this method.

`Deploying App Version 1`

* Create Launch configuration (app-version1-lc)
* Create Auto Scaling Group (app-version1-asg)
* Create Target group (app-version1-tg)
* Attach Auto Scaling Group (app-version1-asg) to Target Group (app-version1-tg)
* Create Application Load balancer (app-alb)
* Forwarding traffic to target group (app-version1-tg) using ALB rules

`Deploying App Version 2`

Rolling out App's New version. Application with new features has to be deployed in another target groups

* Create Launch configuration (app-version2-lc)
* Create Auto Scaling Group (app-version2-asg)
* Create Target group (app-version2-tg)
* Attach Auto Scaling Group (app-version2-asg) to Target Group (app-version2-tg)
* Forwarding % of traffic to new target group (app-version2-tg) using ALB rules

`Enabling group level stickiness`

**Glossary**

_**Application Load balancer**_ is used to route the requests to a specific target group(servers) based on the rules defined in it

_**Target group**_ is a group of servers/instances which process and serves the request back to Application Load balancer

_**Auto scaling group**_ is used to automatically provision new instances so as to handle the peak requests. To what limit Auto scaling group could create new instances is defined in min, max and desired capacity. By using scaling policies of Auto scaling group, we can set to provision new instances based on resource utilization metrics (dynamic scaling policies).ASG is attached to target group so that the new instances created by Auto scaling group would be attached to the corresponding target group. And so, application load balancer would start to send requests to the new instance which is recently attached to the target group by the Auto scaling group

_**Launch configuration**_ is a template contains the configuration and specification of an instance which Auto scaling group use to provision new instances

Let's first look at the deployment of version1 of the App under an Application Load balancer


# Step 1 : Create Launch configuration (app-version1-lc)

**EC2 >> Auto Scaling groups >> Create Auto Scaling group >> switch to launch configuration >> Create a new launch configuration**

![image](https://github.com/anoop00m/jugulinux/assets/108973116/86b5d6b9-36fe-40c3-8157-963bbe694797)

![image](https://github.com/anoop00m/jugulinux/assets/108973116/c080d945-25a5-45a3-bc46-0a5a449b42a7)

Launch configuration Name : app-version1-lc

AMI : ami-0xxxxxxx (You can get Amazon Linux ID from EC2 Instance Launch Panel)

Instance type : t2.micro

![image](https://github.com/anoop00m/jugulinux/assets/108973116/e8d5ccbd-91f3-4b33-8b1b-8747776a07f5)

![image](https://github.com/anoop00m/jugulinux/assets/108973116/4fd94332-d13f-4025-b258-18e4143fed71)

Advanced configuration >> Advanced details >> Userdata : Enter the set of commands that has to be executed automatically after the instance is provisioned

![image](https://github.com/anoop00m/jugulinux/assets/108973116/b19a6650-3e29-429c-8192-7e4b9a2d065c)

![image](https://github.com/anoop00m/jugulinux/assets/108973116/5a315649-a26f-433f-9dbd-657c040a938f)

![image](https://github.com/anoop00m/jugulinux/assets/108973116/9f0472e0-d72b-4e3e-a258-90580253b523)

**Storage(volumes) :** By default, 8GB Root volume is attached for t2.micro class

![image](https://github.com/anoop00m/jugulinux/assets/108973116/bbd1ff11-c6f1-41ba-bee9-3259054a7a46)


**Security groups** : Select from existing security groups. If you don't have any existing security groups, you can create a new one using "create a new security group"

![image](https://github.com/anoop00m/jugulinux/assets/108973116/0eff7929-35f0-4da4-ab9a-dd2881b37de9)


**Key pair** >> choose an existing key pair

Existing key pair >> Select the keypair which you have already created and having the private key of the same in your local

Enable "I acknowledge that I have access to the selected private key file (devops.pem), and that without this file, I won't be able to log into my instance."

Click on **Create launch configuration**

![image](https://github.com/anoop00m/jugulinux/assets/108973116/7b8fc317-c20d-459a-8d02-4c4ba045882d)

![image](https://github.com/anoop00m/jugulinux/assets/108973116/51651386-3a2f-45e0-95e5-c16dc3d54601)

Note : Launch configuration is deprecated now, hence AWS suggest to use Launch template instead.


# Step 2 : Create Auto Scaling Group (app-version1-asg)
  
To create AutoScalingGroup,

In the EC2 console, click on **EC2 >> Auto Scaling groups >> Create Auto Scaling group**

**Name :** app-version1-asg

Click on **Switch to Launch configuration**

Select the **launch configuration** in the drop down as "app-version1-lc" >> click Next

![image](https://github.com/anoop00m/jugulinux/assets/108973116/8dd28bbd-5b0d-4f97-833c-ad3408995fe3)

Select the **default VPC**

**Availability Zones and subnets :** Select the subnets in which ASG can create the instances

![image](https://github.com/anoop00m/jugulinux/assets/108973116/d2a58923-c334-4c33-a276-a393844559fd)


Configure advanced options

**Load balancing** >> No load balancer

**Health check grace period** - 120 Sec

Click **next**

![image](https://github.com/anoop00m/jugulinux/assets/108973116/60a2ed8b-86ca-4c2d-8811-1192e70fea71)

Configure group size and scaling policies

**Min, Max, Desired capacity - 2 **

**Scaling policies**

Dynamic scaling policy - dynamically resize your Auto Scaling group to meet changes in demand

As of now, choosing **None** to use static scaling policy

![image](https://github.com/anoop00m/jugulinux/assets/108973116/6a90ef97-6304-455f-8a61-aa3ea524ab18)

![image](https://github.com/anoop00m/jugulinux/assets/108973116/e1d52146-4d9b-4136-aeee-6441f433f704)

Add notifications

Click next

![image](https://github.com/anoop00m/jugulinux/assets/108973116/068aa957-f6cf-4580-885e-a74883039896)


Add tags

Enter the name and value as tags to add to the new instances that the AutoScalingGroup creates so that we can understand the instances which are created by the AutoScalingGroup

**Key : Name, Value : version1**

![image](https://github.com/anoop00m/jugulinux/assets/108973116/8406910d-284c-4cd6-9bc5-fa6f4f321c03)

Review

In this page, we can review the Auto scaling group configuration and if any section need to be modified, click on edit option on the same section to make changes

Click on **Create Auto Scaling Group**

![image](https://github.com/anoop00m/jugulinux/assets/108973116/a744b236-3f06-46c6-8ac6-143ff1736dd4)


![image](https://github.com/anoop00m/jugulinux/assets/108973116/2bc8825e-369b-4aa4-8117-2f5a8ee4af81)


The **AutoScalingGroup** is created.

**Details** section explains the capacity details of AutoScalingGroup

**Instance management** section shows the instances that are managed by the AutoScalingGroup


# Step 3 : Create Target group (app-version1-tg)

A Target group tells a load balancer where to direct traffic to : EC2 instances, fixed IP addresses; or AWS Lambda functions, amongst others.

EC2 management console >> Click on Target Group under Load Balancing >> Click on **Create Target Group**

Choose a target type : **Instances**

![image](https://github.com/anoop00m/jugulinux/assets/108973116/96d4b6c3-0b33-47cd-b06e-930a5dcf8234)

![image](https://github.com/anoop00m/jugulinux/assets/108973116/27001522-b154-4b11-b1d7-01e5b7f45d4f)

**Target group name :** app-version1-tg

**Protocol :** HTTP **Port** : By default, a load balancer routes requests to its targets using the protocol and port number that you specified when you created the target group. Instance Port : 80

![image](https://github.com/anoop00m/jugulinux/assets/108973116/503c6279-9c5d-4119-926f-45da92643653)


Health checks : The associated load balancer periodically sends requests, per the settings provided, to the registered targets to test their status

**Health check protocol** : HTTP **Health check path** : /index.php




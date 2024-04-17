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


![image](https://github.com/anoop00m/jugulinux/assets/108973116/d20bfc20-823d-4833-bde4-4ba7dbb7c523)


Advanced health check settings

**Healthy threshold** : 2 (It is the number of consecutive health checks successes required before considering an unhealthy target healthy)

**Unhealthy threshold** : 2 (It is the number of consecutive health check failures required before considering a target unhealthy)

**Timeout** : 5 seconds (It is the amount of time, in seconds, during which no response means a failed health check)

**Interval** : 30 seconds (It is the approximate amount of time between health checks of an individual target)

**Success codes** : 200

![image](https://github.com/anoop00m/jugulinux/assets/108973116/b8134cc5-4507-4152-a4fd-4eb804dadca0)


**Register targets** : Do not select any specific instance as targets. Why registering instances as targets is not recommended here is, we will be attaching asg to target group. If we select and register a particular instance from the list shown in the pic, when that particular instance is down ASG will create new instance following the health check failed situation. But the new instance which is replaced by the ASG would need to be manually registered to the target group. Hence, we will attach auto scaling group to target group so that the instances created by the ASG would automatically attached as targets for the load balancer.

Click on Create Target Group. A Target Group with name "app-version1-tg" will be created.

![image](https://github.com/anoop00m/jugulinux/assets/108973116/bab1f809-637a-4a03-944f-52b04a177de3)

We can see the Target Group with name "app-version1-tg" is created with no registered targets. In the next section, we will register the targets which are created by the auto scaling group indirectly by attaching the auto scaling group to target group

![image](https://github.com/anoop00m/jugulinux/assets/108973116/5249dd69-9813-46a6-a03d-f39aa6485e33)

# Step 4 : Attach Auto Scaling Group to Target Group

EC2 management console >> Auto scaling Group >> Select the Auto scaling Group "app-version1-asg" >> Edit

![image](https://github.com/anoop00m/jugulinux/assets/108973116/7045e955-a158-47b1-8a89-1f5ca4536949)

Under **Load balancing** option, select "Application, Network or Gateway Load Balancer target groups" and select the Target group we created "app-version1-tg" and click on update.

![image](https://github.com/anoop00m/jugulinux/assets/108973116/1c8ea323-c019-4e95-b9b5-4162e67ace4c)
![image](https://github.com/anoop00m/jugulinux/assets/108973116/7f9acd68-293d-4ae0-b693-811b787459f3)

Now the Instances created by the Auto scaling Group are added to the Target Group.

![image](https://github.com/anoop00m/jugulinux/assets/108973116/14d73a27-9234-4901-81f5-6c025f2714c3)

# Step 5 : Create Application Load balancer (app-alb)

In the EC2 management console, Click on Load Balancer >> Create Load Balancer >> Application Load Balancer >> Create

![image](https://github.com/anoop00m/jugulinux/assets/108973116/c25104b7-dfce-4225-b258-e83e4222826f)
![image](https://github.com/anoop00m/jugulinux/assets/108973116/cce0e84f-71c0-4b80-ba56-b9e0cd2ecb52)

**Load balancer name** : app-alb

![image](https://github.com/anoop00m/jugulinux/assets/108973116/52388d1a-38d5-41cd-a2da-86f72bab09e6)

**Network mapping **: Select at least two Availability Zones and one subnet per zone. The load balancer routes traffic to targets in these Availability Zones only.

![image](https://github.com/anoop00m/jugulinux/assets/108973116/40a00f99-39a9-4da6-89e3-f0eed57dee98)

**Security Group** : Select an existing security group : freedom

![image](https://github.com/anoop00m/jugulinux/assets/108973116/ef8ecaf5-8f66-47ee-8619-797138e02710)


**Listeners and routing :**

Application load balancer endpoint would listen only on this particular listener protocol and port number only. Application load balancer wont support any other protocol and port other than what is defined as listener.

If a request comes with https protocol for 443 port, the default Action we select as Forward to the Target Group we created app-version1-tg which means HTTP requests that comes to the load balancer, would be forwarded to the underlying target group.

![image](https://github.com/anoop00m/jugulinux/assets/108973116/0ede2146-64c3-4111-916e-5d3f08455047)


Using **AWS Certificate Manager (ACM)** we can provision and manage SSL/TLS certificates for your AWS based websites and applications.

Since ALB is configured to listen on HTTPS port only, We are loading the certificate created for chandika.tech domain from ACM. This certificate will automatically be added to the listener certificate list.

![image](https://github.com/anoop00m/jugulinux/assets/108973116/43b07641-3a16-41e0-992a-b525c005d22a)

Now Click on **Create Load Balancer.**


![image](https://github.com/anoop00m/jugulinux/assets/108973116/9c73c310-7714-402b-a46b-fac1e58787b9)


**Step 5(1) : Add HTTP listener to redirect to HTTPS**

Another listener for HTTP(80) is added to ensure the requests that comes with HTTP protocol are also served properly.

**EC2 >> Load Balancer >> Select the load balancer "app-alb" >> Under Listeners tab >> Add Listener**

![image](https://github.com/anoop00m/jugulinux/assets/108973116/dacdf589-344e-44ab-8238-20ed54f578a6)

![image](https://github.com/anoop00m/jugulinux/assets/108973116/082c7a6b-6c8c-4c34-b6f4-960cea7d3bc3)

**Protocol** : HTTP **Port** : 80 **Default action** : Redirect to HTTPS : 443 Click on Add

![image](https://github.com/anoop00m/jugulinux/assets/108973116/31602e8c-5df2-472c-8b77-a7721a4db10a)

# Step 6 : Forwarding traffic to target group 1 (app-version1-tg) using ALB rules

**EC2 >> Load Balancer >> Select the load balancer "app-alb" >> Under Listeners tab >> Select the Listener "HTTPS:443" >> Actions >> Add rules**

![image](https://github.com/anoop00m/jugulinux/assets/108973116/52e70cae-3130-481c-97b7-3229fd3684f3)

Click on Add rules icon to add rules to edit existing rules

![image](https://github.com/anoop00m/jugulinux/assets/108973116/55a2d085-ca33-4dab-aed3-88664c4d5f47)

Add condition >> Select "Host header" >> Host header : shopping.jugulinux.site

![image](https://github.com/anoop00m/jugulinux/assets/108973116/472361b7-fe50-4ed7-b239-c7dd4da4c462)

Click Next >> Select "Forward to target groups" >> Select target group "app-Version1-tg" >> click Next

![image](https://github.com/anoop00m/jugulinux/assets/108973116/4053758a-7a19-4835-9d16-15d237e5811a)

Set **Priority** as 1 >> create

The requests come with shopping.jugulinux.site host header would be subjected to the first rule which forwards the request to the target group containing the version1 instances.

All other requests (not containing shopping.jugulinux.site host header) would be subjected to the "default action" rule(second rule in the pic). By default, it is also set to redirect to app-version1-tg. We will edit it to return fixed responses as "Site not found".


![image](https://github.com/anoop00m/jugulinux/assets/108973116/cccca8e0-dbb5-4bc5-8301-52c396c8226d)


IF (all match) : Requests otherwise not routed Forward To : delete the current rule

Click on Add action >> Return Fixed Response

Response code : 503 Content-Type : text/html Response body :

Site Not Found

![image](https://github.com/anoop00m/jugulinux/assets/108973116/5c8d68b0-d1b7-4960-a47a-7bc595e4d7e2)

Click Save changes

Default rule was successfully updated.

![image](https://github.com/anoop00m/jugulinux/assets/108973116/01f5ff2b-e2a4-4e70-883d-45ada8a3463f)


# Step 7 : Pointing my domain "shopping.jugulinux.site" to ALB endpoint in route 53

Navigate to **Route 53 Dashboard** >> Click on **Hosted Zone**

![image](https://github.com/anoop00m/jugulinux/assets/108973116/e58c543e-49c2-4dea-b093-6071e22247a2)

Click on the Domain's zone (jugulinux.site) Click on Create record

![image](https://github.com/anoop00m/jugulinux/assets/108973116/3b6565b0-7a4d-42c8-ab3b-2fbed0f36603)


Record name : shopping Enable : Alias Route traffic to : Alias to Application and Classic Load Balancer Choose Region : Asia Pacific Mumbai [ap-south-1] Choose Load Balancer : dualstack.Shopping-app-xxxxx.ap-south-1.elb.amazonaws.com Click on Create.

![image](https://github.com/anoop00m/jugulinux/assets/108973116/9b2b1604-52b4-447e-bb31-143011ff00e8)


Calling https://shopping.jugulinux.site/ is working fine

![image](https://github.com/anoop00m/jugulinux/assets/108973116/7b33a0d8-75ca-4f8d-ac93-24060ef0f041)


`Deploying App Version 2`

# Step 8 : Create Launch configuration (app-version2-lc)

**EC2 >> Auto Scaling groups >> Create Auto Scaling group**

Click on **Create a Launch configuration**

**Launch configuration Name** : app-version2-lc

**AMI** : ami-0xxxxxxx (You can get Amazon Linux ID from EC2 Instance Launch Panel)

**Instance type** : t2.micro


![image](https://github.com/anoop00m/jugulinux/assets/108973116/a049ea00-2ec1-4d6b-a769-0a28805ce39d)

Advanced configuration >> Advanced details >> Userdata : Enter the set of commands that has to be executed automatically after the instance is provisioned

![image](https://github.com/anoop00m/jugulinux/assets/108973116/9dea37f6-dfba-43ce-94ae-2e3faf554195)

**Storage(volumes) **: By default, 8GB Root volume is attached for t2.micro class

![image](https://github.com/anoop00m/jugulinux/assets/108973116/3f56e33e-712d-4f97-930c-fa7b00c7d977)

**Security groups :** Select from existing security groups. If you don't have any existing security groups, you can create a new one using "create a new security group"

![image](https://github.com/anoop00m/jugulinux/assets/108973116/e69b95b5-194e-4200-8c6b-0e3f3a0c5b46)

**Key pair** >> choose an existing key pair

Existing key pair >> Select the keypair which you have already created and having the private key of the same in your local

Enable "I acknowledge that I have access to the selected private key file (devops.pem), and that without this file, I won't be able to log into my instance."

Click on Create launch configuration

![image](https://github.com/anoop00m/jugulinux/assets/108973116/ef899a66-68a4-481e-b066-6287ad1fd036)


We can see 2 launch configurations, One is for version1 and another is for version2.

![image](https://github.com/anoop00m/jugulinux/assets/108973116/b942b1f1-b6c1-44d7-852b-b29da4504efa)

# Step 9 : Create Auto Scaling Group (app-version2-asg)

To create AutoScalingGroup,

**EC2 >> Auto Scaling groups >> Create Auto Scaling group**

**Name** : app-version2-asg

Click on Switch to **Launch configuration**

Select the **launch configuration** in the drop down as "app-version2-lc" >> click Next

![image](https://github.com/anoop00m/jugulinux/assets/108973116/5973d879-e2fa-45a6-b935-802d7006eb2d)

![image](https://github.com/anoop00m/jugulinux/assets/108973116/9f72fd10-e6f0-4331-bc67-346c388de6f4)


Choose instance launch options >> Select the **default VPC**

**Availability Zones and subnets** : Select the subnets in which ASG provision the instances

**Configure advanced options >> Load balancing >> No load balancer**

**Health check grace period **: 120 Sec

![image](https://github.com/anoop00m/jugulinux/assets/108973116/dea7876f-952d-4f68-9791-9d06f694cb10)

Configure group size and scaling policies

**Min, Max, Desired capacity - 2**

**Scaling policies**

Dynamic scaling policy - dynamically resize your Auto Scaling group to meet changes in demand

As of now, choosing **None** to use static scaling policy

![image](https://github.com/anoop00m/jugulinux/assets/108973116/542796d9-de95-4ca6-b09a-1715ca7fa379)


**Add tags**

Enter the name and value as tags to add to the new instances that the Auto Scaling Group creates so that we can understand the instances which are created by the Auto Scaling Group

**Key : Name, Value : version2**

![image](https://github.com/anoop00m/jugulinux/assets/108973116/ecb74604-0fed-41cf-b0a6-b5c21408c8a2)

Review

In this page, we can review the AutoscalingGroup configuration and if any section need to be modified, click on edit option on the same section to make changes

Click on "Create Auto Scaling Group"

![image](https://github.com/anoop00m/jugulinux/assets/108973116/41fc5c0b-8314-4096-819d-3928a6350a5f)

![image](https://github.com/anoop00m/jugulinux/assets/108973116/2cae2dcb-d035-4f47-84cb-6eb83b4c65c3)

Now we can see the AutoScalingGroup is created.

**Details** section explains the capacity details of AutoScalingGroup

**Instance management** section shows the instances that are managed by the Auto Scaling Group

# Step 10 : Create Target group (app-version2-tg)

A Target group tells a load balancer where to direct traffic to : EC2 instances, fixed IP addresses; or AWS Lambda functions, amongst others.

**In the EC2 management console >> Click on Target Group under Load Balancing >> Click on Create Target Group**

**Target type **: Instances

![image](https://github.com/anoop00m/jugulinux/assets/108973116/9270f5b9-b3d5-43f8-a809-8501e22effda)

![image](https://github.com/anoop00m/jugulinux/assets/108973116/f0aad247-9cd0-4e86-92bb-0e85b2576c75)

**Target group name** : app-version2-tg **Protocol** : HTTP **Port** : By default, a load balancer routes requests to its targets using the protocol and port number that you specified when you created the target group. Instance Port : 80

![image](https://github.com/anoop00m/jugulinux/assets/108973116/4c6068cf-8aa2-4449-8a2d-e3cd46dc68ba)

Health checks : The associated load balancer periodically sends requests, per the settings provided, to the registered targets to test their status

**Health check protocol **: HTTP **Health check path** : /index.php

![image](https://github.com/anoop00m/jugulinux/assets/108973116/8662bfba-f49a-4bdc-8426-738df4bdc0d9)

**Advanced health check settings**

**Healthy threshold** : 2 (It is the number of consecutive health checks successes required before considering an unhealthy target healthy)

**Unhealthy threshold** : 2 (It is the number of consecutive health check failures required before considering a target unhealthy)

**Timeout** : 5 seconds (It is the amount of time, in seconds, during which no response means a failed health check)

**Interval** : 30 seconds (It is the approximate amount of time between health checks of an individual target)

**Success codes** : 200

![image](https://github.com/anoop00m/jugulinux/assets/108973116/26d6eae2-02b6-492c-a7ec-d479e1a1a146)

**Register targets** : Do not select any specific instance as targets. Why registering instances as targets is not recommended is, when that particular instance is down ASG will create new instance following the health check failed situation. But the new instance which is replaced by the ASG would need to be manually registered to the target group. Hence, We will attach auto scaling group to target group so that the instances created by the ASG would automatically act as targets for the load balancer.

![image](https://github.com/anoop00m/jugulinux/assets/108973116/28bb8a80-c662-4bed-b5be-33ea6b70a2e5)

Click on Create Target Group. A Target Group with name "app-version2-tg" will be created. Select the target group "app-version2-tg" from the list, you can see **no targets** under "Registered targets"

![image](https://github.com/anoop00m/jugulinux/assets/108973116/955fab72-ef0f-4b9d-8f32-d6fcf79c0aa6)

# Step 11 : Attach Auto Scaling Group to Target Group

**EC2 management console >> Auto scaling Group >> Select the Auto scaling Group "app-version2-asg" >> Edit**

![image](https://github.com/anoop00m/jugulinux/assets/108973116/583ded81-7a8d-44b8-94d0-fdd5f4fda616)

Under **Load balancing** option, select "Application, Network or Gateway Load Balancer target groups" and select the Target group we created "app-version2-tg" and click on update.

![image](https://github.com/anoop00m/jugulinux/assets/108973116/dc5ab87a-e922-4b9c-bd69-adb57bbb6435)

The instances of the auto scaling group are attached to the target group now.

![image](https://github.com/anoop00m/jugulinux/assets/108973116/5c6d34b6-c14b-4e8a-9347-dcf5b9063d7e)

# Step 12 : Forwarding % of traffic to version2 target group "app-version2-tg" using ALB rules

**EC2 console >> Load Balancers >> Click on app-alb**

Under **Listener tab >> Choose HTTPS:443 listener >> Actions >> Add rules**

![image](https://github.com/anoop00m/jugulinux/assets/108973116/9f3a480a-40ce-4f2f-8e55-d501da1ad5d7)

Click Add Condition >> Host Header is shopping.jugulinux.site

![image](https://github.com/anoop00m/jugulinux/assets/108973116/abfab1b7-e52a-4a73-9ac9-d5192dcad76e)

Select a second target group from the dropdown >> Choose app-version2-tg

![image](https://github.com/anoop00m/jugulinux/assets/108973116/f15daad8-84c7-40f8-b7b0-61f8d07162f8)

![image](https://github.com/anoop00m/jugulinux/assets/108973116/f96f7fc1-38da-41f9-9f7b-12a781555ca6)

Enter the **weightage** in the small box next to target group box app-version1-tg : 9 (90%) app-version2-tg : 1 (10%)

This allows the ALB to forward 90% of the traffic to app-version1-tg target group and 10% of the traffic to app-version2-tg target group.

For example, if you specify two target groups, each with a weight of 10, each target group receives half the requests. If you specify two target groups, one with a weight of 10 and the other with a weight of 20, the target group with a weight of 20 receives twice as many requests as the other target group.

Click the **tick** to save the rule


![image](https://github.com/anoop00m/jugulinux/assets/108973116/c3d4d9e3-6033-4053-8376-5f4ee269259d)

The website/application shopping.jugulinux.site is served mostly by app-version1-tg target group and few times by app-version2-tg target group as in the screenshot

![image](https://github.com/anoop00m/jugulinux/assets/108973116/a8c93a9d-2037-4512-9ffa-95ae1ab580d8)

All other requests having host header other than shopping.chandika.tech are served with "Site Not Found" fixed response.

![image](https://github.com/anoop00m/jugulinux/assets/108973116/1485a375-6d0e-4bb9-aa10-62d6fce24099)

![image](https://github.com/anoop00m/jugulinux/assets/108973116/c3949b97-b13e-4cca-9a47-4738687a4918)

![image](https://github.com/anoop00m/jugulinux/assets/108973116/86e99027-ac40-46bd-902a-e593852b4562)


# Step 13 : Enabling group level stickiness

To ensure that sticky sessions are honored, enable target group stickiness for the rule. When the load balancer first routes a request to a weighted target group, it generates a cookie named AWSALBTG that encodes information about the selected target group, encrypts the cookie, and includes the cookie in the response to the client. The client should include the cookie that it receives in subsequent requests to the load balancer. When the load balancer receives a request that matches a rule with target group stickiness enabled and contains the cookie, the request is routed to the target group specified in the cookie.

Some applications use session cookies in order to remember a specific user's session info. In such cases, the server which served the first request would need to serve the subsequent request for better user experience. We can leverage the use of group level stickiness to serve the same user(session) by the same target group for a fixed period of time which we mention in the group level stickiness.

**EC2 console >> Load Balancers >> Click on app-alb**

Under **Listener tab >> Choose HTTPS:443 listener >> Actions >> Manage rules**

![image](https://github.com/anoop00m/jugulinux/assets/108973116/08ddf774-d144-493a-9899-221845ce794f)

Checkmark on Newrule >> Dropdown "Action" >> Edit Rule

![image](https://github.com/anoop00m/jugulinux/assets/108973116/bdc0ab11-4b49-4191-9e7c-60fa9aa2e4b8)

Click on Group-level stickiness >> check mark "Turn on group-level stickiness" 

Enable up to 1 hours or any value as per your requirement.

This will enable the target group to keep the user's session data for an hour.

Click on the tick to save >> Next >> Save Changes

![image](https://github.com/anoop00m/jugulinux/assets/108973116/b3314007-dbfb-40fc-bce3-94d826a678f5)

![image](https://github.com/anoop00m/jugulinux/assets/108973116/a57aa983-0cf7-4d6b-b03a-2a740184f48f)

After monitoring the new version's performance, you can slowly increase the weightage to 50:50 for target group 1 (version1 application) and target group 2 (version2 application). Then, increase the weightage to 90:10 so 90% of the traffic would be forwarded to version 2 instances and 10% traffic would be forwarded to version 1 instances. If application is flawless, bug free, performance of the application is satisfied and peak traffic to the version 2 application is handled properly by the target group, we can change the weightage 100% for target group 2 completely. So that all the users will make use of the new version release.

For a cost effective solution, reduce the auto scaling group version1's (app-version1-asg) capacity to 0. When there is a revert needed to version 1, we can increase the capacity to the need so the auto scaling group 1(app-version1-asg) will launch new instances from the launch configuration 1(app-version1-lc).

In this blog, we learned about how to deploy application's new versions without downtime, without affecting the performance ensuring user satisfaction.

Thank you. Hope the post is useful ! See you again !!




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

**[Glossary](https://github.com/anoop00m/jugulinux/wiki/_new)**

_**Application Load balancer**_ is used to route the requests to a specific target group(servers) based on the rules defined in it

_**Target group**_ is a group of servers/instances which process and serves the request back to Application Load balancer

_**Auto scaling group**_ is used to automatically provision new instances so as to handle the peak requests. To what limit Auto scaling group could create new instances is defined in min, max and desired capacity. By using scaling policies of Auto scaling group, we can set to provision new instances based on resource utilization metrics (dynamic scaling policies).ASG is attached to target group so that the new instances created by Auto scaling group would be attached to the corresponding target group. And so, application load balancer would start to send requests to the new instance which is recently attached to the target group by the Auto scaling group

_**Launch configuration**_ is a template contains the configuration and specification of an instance which Auto scaling group use to provision new instances

Let's first look at the deployment of version1 of the App under an Application Load balancer

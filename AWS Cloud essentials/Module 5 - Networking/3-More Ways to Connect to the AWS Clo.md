###### More Ways to Connect to the AWS Cloud





###### AWS Client VPN



— ***AWS Client VPN is a networking service you can use to connect your remote workers and on-premises networks to the cloud.*** It is a fully managed, elastic VPN service that automatically scales up or down based on user demand. Because it is a cloud VPN solution, you don’t need to install and manage hardware or try to estimate how many remote users to support at one time.



**Benefits:** AWS Client VPN provides ***advanced authentication***, remote access. It is ***elastic and fully managed.***



Use case: It can be used to ***quickly scale remote-worker access.***



A globe with sites dispersed and remote workers connecting to the different sites.

Client VPN, a managed VPN service, provides secure access to AWS resources and on-premises networks from anywhere. ***It uses an OpenVPN-based client***, ***and it works with global Regions by using the AWS global network.***







###### AWS Site-to-Site VPN



— ***Site-to-Site VPN creates a secure connection between your data center or branch offices and your AWS Cloud resources.***



***Benefits***: Site-to-Site VPN provides ***high availability***, secure and ***private sessions,*** and ***accelerates applications***.



***Use cases: It can be used for application migration and secure communication between remote locations.***







###### AWS PrivateLink



— AWS PrivateLink is a highly available, scalable technology that you can use to ***privately connect your VPC to services and resources as if they were in your VPC.*** You do not need to use an internet gateway, NAT device, public IP address, Direct Connect connection, or AWS Site-to-Site VPN connection to allow ***communication with AWS services or resources from your private subnets. Instead, you control the specific API endpoints***, sites, services, and resources that are reachable from your VPC.



***Benefits: AWS PrivateLink helps you secure your traffic and connect with simplified management rules.***









###### AWS Direct Connect



— Direct Connect is a service that makes it possible for you to establish a ***dedicated private connection between your network and VPC in the AWS Cloud.***



***Benefits:*** AWS Direct Connect reduces network costs and ***increases amount of bandwidth***.





***Latency-sensitive applications***



Media files moving quickly labeled latency-sensitive applications

***Direct Connect bypasses the internet and provides a consistent,*** low-latency network experience. This makes it ideal for applications like video streaming and other real-time applications that require high performance.





***Large-scale data migration or transfer***



Businesses moving data to the cloud labeled large-scale data transfer

***Direct Connect helps ensure smooth and reliable data transfers at massive scale for real-time analysis, rapid data backup, or broadcast media processing.***





***Hybrid cloud architectures***



A business with direct connect lines to a cloud labelled hybrid-cloud architectures

***You can use Direct Connect to link your AWS and on-premises networks to build applications that span environments without compromising performance.***









###### Additional gateway services





**AWS Transit Gateway**



AWS Transit Gateway is used to connect your Amazon VPCs and on-premises networks ***through a central hub***. As your cloud infrastructure expands globally, ***inter-Region peering connects transit gateways together using the AWS Global Infrastructure.***





**Network Address Translation (NAT) Gateway**



A NAT gateway is a NAT service. ***You can use a NAT gateway so that instances in a private subnet can connect to services outside your VPC but external services can't initiate a connection with those instances.***





**Amazon API Gateway**



You learned about Application Programming Interface (API)s earlier. Quick refresher, an ***API defines how different software systems can interact and communicate with each other.*** The Amazon API Gateway is an AWS service for creating, publishing, maintaining, monitoring, and securing APIs at any scale.









###### 

###### ***AWS Direct Connect***

###### 

###### ***AWS Direct Connect is a private, dedicated AWS connection to your data center or office.***

###### 

###### 

###### ***AWS Client VPN***

###### 

###### ***AWS Client VPN connects your remote workforce to AWS or on-premises with a VPN.***

###### 

###### 

###### ***AWS Site-to-Site VPN***

###### 

###### ***AWS Site-to-Site VPN is an encrypted network connection to your Amazon VPCs.***

###### 

###### 

###### ***AWS Private Link***

###### 

###### ***AWS PrivateLink connects your VPC privately to services and resources as though they were in your VPC.***


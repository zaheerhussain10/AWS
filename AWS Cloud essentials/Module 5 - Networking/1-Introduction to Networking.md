##### Introduction to Networking



The term networking refers to ***interconnected devices that can exchange data and resources.*** Networking in the AWS Cloud consists of the infrastructure and services working together to host your applications, data, and any other resources you might need.







###### Amazon Virtual Private Cloud (Amazon VPC)



An Amazon VPC lets you ***provision a logically isolated section of the AWS Cloud*** where you can launch AWS resources in a ***virtual network that you define.***









###### Subnet



Subnets are used ***to organize your resources and can be made publicly or privately accessible***. A private subnet is commonly used to contain resources like a database storing customer or transactional information. A public subnet is commonly used for resources like a customer-facing website.









##### AWS Cloud, Regions, Amazon VPC, and AZs



The AWS Cloud is the outermost box in most diagrams.



Region is the next box. AWS Regions are separate geographic areas. You choose your Region based on your users' geographic location for lower latency, compliance and data residency requirements, available services, and cost.



Amazon VPC is a solid box, and it represents your isolated, logically segmented network within AWS. A VPC helps you to control your network resources and security.



Availability Zones are shown as separate boxes across a region. AZs consist of one or more discrete data centers, each with redundant power, networking, and connectivity, and housed in separate facilities. Using multiple AZs can protect your applications from the failure of a single location in the Region.





###### Private subnets



***Subnets are essentially segments of your VPC, allowing you to divide your VPC into smaller, manageable sections. A subnet is a range of IP addresses in your VPC.***



Private subnets are designed to ***isolate resources that shouldn't be directly exposed to the public internet.*** In diagrams, they are illustrated with solid boxes.





###### Public subnets



Public subnets are ***designed to provide direct internet access to resources placed inside them.*** To allow access, ***they are connected with an internet gateway***. You will learn more about internet gateways in a later lesson. In diagrams, public subnets are drawn with dashed boxes.




##### Organizing AWS Cloud Resources







###### Establishing boundaries around AWS resources



When organizing your resources in the AWS Cloud, you need to be able to ***group certain functions together and isolate them from the public, or make them available to the public.*** You've been introduced to what Amazon VPCs do. Next, you will review the benefits.





###### Amazon VPC



— With Amazon VPC, you can ***provision an isolated section of the AWS Cloud.*** In this isolated section, you can launch resources in a virtual network that you define. It provides three main benefits. It helps ***increase security*** because you can secure and monitor connections, *screen traffic*, and restrict instance access. Amazon ***VPC gives you full control*** over your resource placement, connectivity, and security. The convenience of using ***Amazon VPC means you will spend less time setting up, managing, and validating your virtual network when compared to on-premises network management.***







###### Subnets



Within an Amazon VPC, you can organize your resources into subsections or subnets. ***A subnet is a section of an Amazon VPC that can contain resources,*** such as Amazon EC2 instances. You will learn more about subnets in the next lesson.







###### Connecting your resources with an internet gateway



To allow public traffic from the internet to access your VPC, you attach an internet gateway to the VPC. ***An internet gateway is a connection between a VPC and the internet.*** You can think of an internet gateway as being similar to a doorway that customers use to enter the coffee shop. Without an internet gateway, no one can access the resources within your VPC.









###### Virtual private gateways



What if you have a VPC that includes only private resources? The following example shows how a virtual private gateway works. You can think of the internet as the road between your home and the coffee shop. It is open and accessible to anyone. ***You want a way to protect the traffic you send on the internet from the public, internet service providers, and others who might be trying to track or intercept it. This is where a virtual private network (VPN) connection comes in.***



VPN creates a connection that is more like a secure tunnel through the internet. Using encryption, it hides and protects everything you send and receive from outside eyes. ***A virtual private gateway is the component in the AWS Cloud that makes it possible for you to connect this protected traffic to enter the VPC. With a VPN connection, your data travels privately and safely, hidden from others using the same route.***



With a virtual private gateway, you can establish a VPN connection between your VPC and a private network, such as an on-premises data center or internal corporate network. A virtual private gateway allows traffic into the VPC only if it is coming from an approved network.









###### Amazon Virtual Private Cloud



Amazon VPC is used to ***establish boundaries around your AWS resources.***





###### Virtual private gateway



A virtual private gateway ***allows protected internet traffic to enter into the VPC***.



###### 

###### Virtual private network



A VPN ***encrypts your internet traffic,*** helping protect it from anyone who might try to intercept or monitor it.


##### Subnets, Security Groups, and Network Access Control Lists







###### **Subnets**



###### A section of a VPC for grouping resources based on security or operational needs



A subnet is a section of a VPC in which you can group resources based on security or operational needs. Subnets can be public or private.



***Public subnets*** contain resources that need to be ***accessible by the public***, such as an online store’s website.



***Private subnets*** contain resources that should be ***accessible only through your private network,*** such as a database that contains customers’ personal information and order histories.









###### **The movement of data packets traveling across a network**



When a customer requests data from an application hosted in the AWS Cloud, this request is ***sent as a packet***. A ***packet is a unit of data sent over the internet or a network.***



It enters into a VPC through an internet gateway. Before a packet can enter into a subnet or exit from a subnet, it will run into several checks for permissions, one being a network ACL associated with the subnet the packet is being routed to. ***The permissions defined by the network ACLs indicate what is allowed or denied. It is based on who sent the packet and how the packet is trying to communicate with the resources in a subnet***.







###### **Network ACLs**



* **Virtual firewall controlling traffic**



A network ACL is a virtual firewall that controls inbound and outbound traffic at the subnet level.





Each AWS account includes a default network ACL. When configuring your VPC, you can use your account’s default network ACL or create custom network ACLs. ***By default, your account’s default network ACL allows all inbound and outbound traffic, but you can modify it by adding your own rules.***





For ***custom network ACLs, all inbound and outbound traffic is denied until you add rules to specify which traffic to allow. Additionally, all network ACLs have an explicit deny rule.*** This rule makes sure that if a packet doesn’t match any of the other rules on the list, the packet is denied.





* **Stateless packet filtering**



**Network ACLs perform stateless packet filtering. They remember nothing and check packets that cross the subnet border each way: inbound and outbound.**







###### **Security groups**



**Control inbound and outbound traffic at the resource level**



After a packet has entered a subnet, it must have its permissions evaluated for resources within the subnet, such as Amazon EC2 instances. ***A security group is the VPC component that checks packet permissions for an Amazon EC2 instance.*** It is a ***virtual firewall that controls inbound and outbound traffic for specific AWS resources,*** like Amazon EC2 instances.





**By default, a security group denies all inbound traffic and** allows **all outbound traffic.**





**Note: If you have multiple Amazon EC2 instances within the same VPC, you can associate them with the same security group or use different security groups for each instance.**







###### **Stateful packet filtering**

Security groups perform stateful packet filtering. **They remember previous decisions made for incoming packets.**



Consider the same example of sending a request out from an Amazon EC2 instance to the internet. ***When a packet response for that request returns to the instance, the security group remembers your previous request.*** The security group allows the response to proceed, regardless of inbound security group rules.



+------------------+----------------------------------------------+----------------------------------------------+

| Feature          | Security Groups (SG)                         | Network ACLs (NACL)                          |

+------------------+----------------------------------------------+----------------------------------------------+

| Scope            | Instance level                               | Subnet level                                 |

|                  | (attached to EC2 instances)                  | (associated with subnets)                    |

+------------------+----------------------------------------------+----------------------------------------------+

| State            | Stateful                                     | Stateless                                    |

|                  | (remembers connection state)                 | (does not remember connection state)         |

+------------------+----------------------------------------------+----------------------------------------------+

| Rule Types       | Allow rules only                             | Allow and Deny rules                         |

+------------------+----------------------------------------------+----------------------------------------------+

| Return Traffic   | Automatically allowed if the original        | Must be explicitly allowed in both           |

|                  | request is allowed                           | inbound and outbound directions              |

+------------------+----------------------------------------------+----------------------------------------------+

| Applied To       | EC2 instances and ENIs                       | Entire subnets                               |

+------------------+----------------------------------------------+----------------------------------------------+

| Evaluation Order | All rules are evaluated together             | Rules are evaluated in numerical order       |

|                  | (no rule numbers)                            | (lowest number first)                        |

+------------------+----------------------------------------------+----------------------------------------------+

| Default Behavior | Deny all inbound traffic                     | Default NACL allows all traffic              |

|                  | Allow all outbound traffic                   | Custom NACL denies all until rules added     |

+------------------+----------------------------------------------+----------------------------------------------+

| Use Case         | Fine-grained control for individual          | Broad network-level control for              |

|                  | EC2 instances                                | an entire subnet                             |

+------------------+----------------------------------------------+----------------------------------------------+

| Example          | Allow SSH (Port 22) to a specific            | Block a specific IP range from               |

|                  | EC2 instance                                 | accessing the entire subnet                  |

+------------------+----------------------------------------------+----------------------------------------------+

| Security Layer   | Instance-level firewall                      | Subnet-level firewall                        |

+------------------+----------------------------------------------+----------------------------------------------+


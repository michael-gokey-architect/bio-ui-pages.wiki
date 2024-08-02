# Setting up RDS and networking


Before creating AWS RDS instances, it's crucial to establish networking requirements. RDS operates within a Virtual Private Cloud (VPC), allowing you to control the environment in which your databases run. RDS Subnet Groups play a crucial role in defining the network architecture for RDS instances within a Virtual Private Cloud (VPC). The purpose of RDS Subnet Groups is to:

1. **Group Subnets**:
Aggregate multiple subnets within a VPC to form a subnet group.
These subnets are distributed across different Availability Zones (AZs) to enhance fault tolerance.

2. **Specify Availability Zones**:
Enable the placement of RDS instances in specific subnets associated with distinct AZs.
Facilitate Multi-AZ deployments, ensuring that if one AZ fails, RDS instances can seamlessly fail over to another.

3. **Improve High Availability**:
Contribute to the creation of highly available RDS environments by leveraging redundancy across AZs.
In the event of a failure in one AZ, the standby RDS instance in another AZ can take over to minimize downtime.

4. **Facilitate Regional Resilience**:
Support the design of robust and resilient architectures by spanning RDS instances across multiple AZs within a selected AWS reign.

5. **Simplify Management**:
Streamline the deployment and management of RDS instances by pre-defining the network configuration.
Allow users to focus on other aspects of database administration without dealing with intricate networking details.


### Key steps in setting up networking for RDS include:
1. **Region and VPC Creation**:
Choose the AWS region where you want to deploy RDS instances.
Create a custom VPC rather than using the default VPC for better security.
Define a CIDR range (IP address range) for the VPC.

2. **Subnet Configuration**:
Divide the VPC into multiple subnets to separate different workloads and apply distinct security rules.
Subnets are assigned to specific AWS availability zones, aiming to protect applications from failure.
Private subnets, which are not accessible from the internet, are often preferred for security reasons.
For a highly available database, ensure at least two subnets in different availability zones.

3. **Subnet Group Creation**:
Create a subnet group, a collection of subnets where your RDS instances will reside.
RDS instances will be automatically placed in one of these subnets, providing fault tolerance.


***
Ohio, us-east-2

**Virtual Private Cloud: Biotool-dev-vpc**, 10.1.0.0/16 = 65,536 IPs
* Public, 10.1.1.0/25 = 128 hosts 
* Public, 10.1.2.0/25 = 128 hosts
* Private, 10.1.3.0/25 = 128 hosts
* Private, 10.1.4.0/25 = 128 hosts


**Availability Zones:**
* **us-east-2a**
* Biotool-dev-subnet-public1-us-east-2a
* Biotool-dev-subnet-private1-us-east-2a
* **us-east-2b**
* Biotool-dev-subnet-public2-us-east-2b
* Biotool-dev-subnet-private2-us-east-2b

**Route tables:**
* Biotool-dev-rtb-public
* Biotool-dev-rtb-private1-us-east-2a
* Biotool-dev-rtb-private2-us-east-2b

**Internet gateway: Biotool-dev-igw**

**NAT gateways: Biotool-dev-nat-public1-us-east-2a**


Biotool-dev-db-subnet

--fr0d0--Ky0$h!--

endpoint

myrdstest.c3o0syyw0kr6.us-east-2.rds.amazonaws.com


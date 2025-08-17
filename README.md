# Networking-Project
# Task 1: Explore the Example VPC Configuration
- In the AWS Management Console, search for VPC and select it.
- In the left navigation pane, choose Your VPCs to view both the default VPC and the Example VPC (CIDR 172.31.0.0/16).
- Note the VPC ID ending in 882de for later tasks.
- Click Continue.

# Task 2: Explore a Public Subnet
- In the left navigation pane, choose Subnets.
- Select the checkbox for PublicSubnet1 (CIDR 172.31.0.0/20).
- Confirm it’s associated with the Example VPC and that Auto-assign public IPv4 address is Yes.
- Click Continue.

# Task 3: Explore the Internet Gateway
- In the left navigation pane, choose Internet gateways.
- Locate Example Internet Gateway and verify its State is Attached to the Example VPC.
- Click Continue.

# Task 4: Explore the Route Table
- In the left navigation pane, choose Route tables.
- Select the row for Public Route Table associated with the Example VPC.
- On the Routes tab, review:
- Local route (172.31.0.0/16 → local)
- Public route (0.0.0.0/0 → internet gateway)
- On the Subnet associations tab, confirm 172.31.0.0/20 is listed.
- Click Continue.

# Task 5: Explore and Update Security Groups
- In the left navigation pane, choose Security groups.
- Select the default security group for the Example VPC (VPC ID ending in 882de).
- On the Outbound rules tab, note it allows all traffic to 0.0.0.0/0.
- On the Inbound rules tab, note it allows only traffic from within the same group.
- Deselect the default group, then select Web-Server-SG.
- Edit its Inbound rules to add:
- Type: HTTP
- Source: Anywhere-IPv4 (0.0.0.0/0)
- Description: Allow web access
- Save the rules.

# Task 6: Identify EC2 Instance’s VPC and Subnet
- Search for EC2 in the console and go to Instances (running).
- Select the instance named Web-Server.
- In the details pane, note its VPC ID and Subnet ID (this confirms it’s in PublicSubnet1 of the Example VPC).
- Click Continue.

# Task 7: Create a Custom VPC with Subnets
- In the VPC console, choose Your VPCs → Create VPC.
- Select VPC and more, name it Lab, and set CIDR 10.0.0.0/16.
- Choose 2 Availability Zones, 2 public subnets, 2 private subnets.
- Expand Customize subnets CIDR blocks and enter:
- PublicSubnet1a: 10.0.0.0/24
- PublicSubnet2b: 10.0.1.0/24
- PrivateSubnet1a: 10.0.2.0/24
- PrivateSubnet2b: 10.0.3.0/24
- Click Continue → Create VPC.
- After creation, view the VPC to confirm it includes subnets, route tables, internet gateway, and default security group.

# Task 8: Launch an EC2 Instance in the Custom VPC
- In the VPC console, go to Security groups → Create security group.
- Name: Web-Server2-SG
- Description: Allows HTTP access
- VPC: Lab-vpc
- Add inbound rule: HTTP from Anywhere-IPv4, description Allow web access.
- In the EC2 console, click Launch instance.
- Configure the instance:
- Name: Web-Server2
- AMI: Amazon Linux 2 AMI
- Instance type: t2.micro
- Key pair: Proceed without a key pair
- Network settings → VPC: Lab-vpc, Subnet: public1, Auto-assign public IP: Enable, Security Group: Web-Server2-SG
- Click Launch instance.

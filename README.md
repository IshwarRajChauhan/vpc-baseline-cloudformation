# AWS VPC Baseline Infrastructure using CloudFormation

This project provisions a baseline AWS networking architecture using Infrastructure as Code (IaC) with CloudFormation (YAML).

It creates:
- Custom VPC
- 3 Public Subnets (Multi-AZ)
- 3 Private Subnets (Multi-AZ)
- Internet Gateway
- Route Table with Public Route
- Security Group
- Network ACL

Region used: ap-south-1 (Mumbai)

------------------------------------------------------------

ARCHITECTURE DETAILS

<p align="center">
  <img src="Architecture.png" width="800">
</p>

VPC CIDR: 10.0.0.0/16

Public Subnets:
- 10.0.0.0/24 (ap-south-1a)
- 10.0.1.0/24 (ap-south-1b)
- 10.0.2.0/24 (ap-south-1c)

Private Subnets:
- 10.0.3.0/24 (ap-south-1a)
- 10.0.4.0/24 (ap-south-1b)
- 10.0.5.0/24 (ap-south-1c)

Public subnets are associated with a Route Table that routes 0.0.0.0/0 to the Internet Gateway.

Security Group:
- Allows inbound HTTP (port 80) from 0.0.0.0/0
- Allows outbound HTTP (port 80) to 0.0.0.0/0

Network ACL:
- Allows all inbound traffic
- Allows all outbound traffic

------------------------------------------------------------

PARAMETERS REQUIRED

You must provide the following when creating the stack:

- ProjectName
- ProjectId
- VPCName
- PublicSubnet1Name
- PublicSubnet2Name
- PublicSubnet3Name
- PrivateSubnet1Name
- PrivateSubnet2Name
- PrivateSubnet3Name
- RouteTableName
- InternetGatewayName
- SecurityGroupName
- NACLName

Optional:
- VPC CIDR (default: 10.0.0.0/16)
- Environment (Dev or Prod)

------------------------------------------------------------

HOW TO DEPLOY (AWS CONSOLE)

1. Login to AWS Console
2. Go to CloudFormation
3. Click "Create Stack"
4. Choose "Upload a template file"
5. Upload vpc-baseline.yaml
6. Click Next
7. Enter Stack Name (example: vpc-dev-stack)
8. Fill all required parameters
9. Click Next → Next
10. Click Create Stack
11. Wait until status shows CREATE_COMPLETE

------------------------------------------------------------

VERIFICATION STEPS

After deployment, verify:

- VPC is created
- 6 subnets are available
- Internet Gateway is attached
- Route table has 0.0.0.0/0 route
- Security Group allows port 80
- NACL rules are applied

------------------------------------------------------------

WHAT THIS PROJECT DEMONSTRATES

- Multi-AZ VPC architecture
- Infrastructure as Code using CloudFormation
- Parameterized templates
- Networking fundamentals (VPC, Subnets, IGW, Route Tables)
- Basic security configuration (Security Groups, NACL)

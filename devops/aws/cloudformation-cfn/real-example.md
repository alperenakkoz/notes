# Real CloudFormation Example

This example provisions a complete web application stack for **Gitea** on AWS: a VPC with public and private subnets across two Availability Zones, an Internet Gateway and NAT Gateway, an Application Load Balancer, an Auto Scaling Group running Docker Compose, an Amazon EFS file system, an Amazon RDS MySQL instance, and an Amazon CloudWatch Dashboard.

> **Warning:** This is a lab/study template. For production use, never hardcode database passwords, avoid `0.0.0.0/0` ingress on SSH/RDS/EFS security groups, and replace `AdministratorAccess` with least-privilege IAM policies.

---

## Architecture Overview

```text
Internet
   |
   v
[ Internet Gateway ]
   |
   v
[ Application Load Balancer (HTTP :80) ]  <-- Public Subnets (AZ-a, AZ-b)
   |
   v
[ Auto Scaling Group (2-4x EC2 t2.micro, Docker Compose: Gitea) ]
   |                        |
   v                        v
[ Amazon EFS (:2049) ]   [ Amazon RDS MySQL (:3306) ]  <-- Private Subnets (AZ-a, AZ-b)

[ CloudWatch Dashboard ] <-- Monitors RDS, ALB, and EFS metrics
```

### Provisioned Resources by Tier

| Tier | CloudFormation Resources |
| --- | --- |
| **Networking** | `VPC` (`10.0.0.0/16`), `PubSubnet1`/`2`, `PrivSubnet1`/`2`, `Igw`, `VpcGatewayAttachment`, `EIP`, `NatGateway`, Route Tables & Subnet Associations |
| **Security** | `AlbSg` (:80), `Ec2Sg` (:80, :22), `RdsSg` (:3306), `EfsSg` (:2049), `Ec2IamRole`, `IamInstanceProfile` |
| **Load Balancing** | `Alb` (internet-facing), `TargetGroup` (HTTP :80), `AlbListener` |
| **Compute & Scaling** | `LaunchTemplate` (UserData installs Docker, mounts EFS, runs Gitea), `AutoScalingGroup` (Min 2 / Max 4), `ScalePolicy` (`ALBRequestCountPerTarget = 10`) |
| **Data & Storage** | `RdsSubnetGroup`, `GiteaRds` (MySQL `db.t3.micro`, private), `Efs`, `EfsMountTarget1`/`2` |
| **Observability** | `CloudWatchDashboard` (RDS CPU/Connections, ALB HealthyHostCount/RequestCount, EFS ClientConnections) |

---

## Full CloudFormation Template

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Resources:
  # VPC
  VPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: "10.0.0.0/16"
      Tags:
        - Key: Name
          Value: cmtr-1dfa3c08-vpc

  # Public Subnet 1
  PubSubnet1:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      CidrBlock: "10.0.1.0/24"
      AvailabilityZone: "us-east-1a"
      MapPublicIpOnLaunch: true
      Tags:
        - Key: Name
          Value: cmtr-1dfa3c08-pub-sub1

  # Public Subnet 2
  PubSubnet2:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      CidrBlock: "10.0.2.0/24"
      AvailabilityZone: "us-east-1b"
      MapPublicIpOnLaunch: true
      Tags:
        - Key: Name
          Value: cmtr-1dfa3c08-pub-sub2

  # Private Subnet 1
  PrivSubnet1:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      CidrBlock: "10.0.3.0/24"
      AvailabilityZone: "us-east-1a"
      Tags:
        - Key: Name
          Value: cmtr-1dfa3c08-priv-sub1

  # Private Subnet 2
  PrivSubnet2:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      CidrBlock: "10.0.4.0/24"
      AvailabilityZone: "us-east-1b"
      Tags:
        - Key: Name
          Value: cmtr-1dfa3c08-priv-sub2

  # Internet Gateway
  Igw:
    Type: AWS::EC2::InternetGateway
    Properties:
      Tags:
        - Key: Name
          Value: cmtr-1dfa3c08-igw

  # Attach Internet Gateway to VPC
  VpcGatewayAttachment:
    Type: AWS::EC2::VPCGatewayAttachment
    Properties:
      VpcId: !Ref VPC
      InternetGatewayId: !Ref Igw

  # Elastic IP for NAT Gateway
  EIP:
    Type: AWS::EC2::EIP
    Properties:
      Domain: vpc

  # NAT Gateway (must reside in a public subnet)
  NatGateway:
    Type: AWS::EC2::NatGateway
    Properties:
      SubnetId: !Ref PubSubnet1
      AllocationId: !GetAtt EIP.AllocationId

  # Private Route Table
  PrivRouteTable:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId: !Ref VPC
      Tags:
        - Key: Name
          Value: cmtr-1dfa3c08-private-rt1

  # Public Route Table 1
  PublicRouteTable1:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId: !Ref VPC
      Tags:
        - Key: Name
          Value: cmtr-1dfa3c08-public-rt1

  # Public Route Table 2
  PublicRouteTable2:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId: !Ref VPC
      Tags:
        - Key: Name
          Value: cmtr-1dfa3c08-public-rt2

  # Public Route (Internet Gateway)
  PublicRoute1:
    Type: AWS::EC2::Route
    Properties:
      RouteTableId: !Ref PublicRouteTable1
      DestinationCidrBlock: "0.0.0.0/0"
      GatewayId: !Ref Igw

  PublicRoute2:
    Type: AWS::EC2::Route
    Properties:
      RouteTableId: !Ref PublicRouteTable2
      DestinationCidrBlock: "0.0.0.0/0"
      GatewayId: !Ref Igw

  # Private Route (NAT Gateway)
  PrivateRoute:
    Type: AWS::EC2::Route
    Properties:
      RouteTableId: !Ref PrivRouteTable
      DestinationCidrBlock: "0.0.0.0/0"
      NatGatewayId: !Ref NatGateway

  # Subnet Route Table Associations
  PubSubnet1RouteTableAssociation:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PubSubnet1
      RouteTableId: !Ref PublicRouteTable1

  PubSubnet2RouteTableAssociation:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PubSubnet2
      RouteTableId: !Ref PublicRouteTable2

  PrivSubnet1RouteTableAssociation:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PrivSubnet1
      RouteTableId: !Ref PrivRouteTable

  PrivSubnet2RouteTableAssociation:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PrivSubnet2
      RouteTableId: !Ref PrivRouteTable

  # Security Groups
  AlbSg:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: "Allow traffic on port 80"
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          CidrIp: "0.0.0.0/0"
      VpcId: !Ref VPC
      Tags:
        - Key: Name
          Value: cmtr-1dfa3c08-alb-sg

  Ec2Sg:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: "Allow traffic on ports 80 and 22"
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          CidrIp: "0.0.0.0/0"
        - IpProtocol: tcp
          FromPort: 22
          ToPort: 22
          CidrIp: "0.0.0.0/0"
      VpcId: !Ref VPC
      Tags:
        - Key: Name
          Value: cmtr-1dfa3c08-ec2-sg

  RdsSg:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: "Allow traffic on port 3306"
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 3306
          ToPort: 3306
          CidrIp: "0.0.0.0/0"
      VpcId: !Ref VPC
      Tags:
        - Key: Name
          Value: cmtr-1dfa3c08-rds-sg

  EfsSg:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: "Allow traffic on port 2049"
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 2049
          ToPort: 2049
          CidrIp: "0.0.0.0/0"
      VpcId: !Ref VPC
      Tags:
        - Key: Name
          Value: cmtr-1dfa3c08-efs-sg

  # Application Load Balancer
  Alb:
    Type: AWS::ElasticLoadBalancingV2::LoadBalancer
    Properties:
      Name: cmtr-1dfa3c08-alb
      Subnets:
        - Ref: PubSubnet1
        - Ref: PubSubnet2
      SecurityGroups:
        - Ref: AlbSg
      Scheme: internet-facing

  # Target Group
  TargetGroup:
    Type: AWS::ElasticLoadBalancingV2::TargetGroup
    Properties:
      Name: cmtr-1dfa3c08-tg
      Protocol: HTTP
      Port: 80
      VpcId: !Ref VPC
      HealthCheckProtocol: HTTP
      HealthCheckPort: "80"
      HealthCheckPath: "/"
      Matcher:
        HttpCode: "200"

  # Listener for ALB
  AlbListener:
    Type: AWS::ElasticLoadBalancingV2::Listener
    Properties:
      DefaultActions:
        - Type: forward
          TargetGroupArn: !Ref TargetGroup
      LoadBalancerArn: !Ref Alb
      Port: 80
      Protocol: HTTP

  # DB Subnet Group
  RdsSubnetGroup:
    Type: AWS::RDS::DBSubnetGroup
    Properties:
      DBSubnetGroupDescription: "Subnet group for RDS"
      SubnetIds:
        - !Ref PrivSubnet1
        - !Ref PrivSubnet2
      Tags:
        - Key: Name
          Value: cmtr-1dfa3c08-rds-subnet-group

  # RDS Database
  GiteaRds:
    Type: AWS::RDS::DBInstance
    Properties:
      DBInstanceIdentifier: giteadb
      Engine: MySQL
      DBInstanceClass: db.t3.micro
      AllocatedStorage: "20"
      VPCSecurityGroups:
        - Ref: RdsSg
      DBSubnetGroupName: !Ref RdsSubnetGroup
      DBName: gitea
      MasterUsername: admin
      MasterUserPassword: password123
      PubliclyAccessible: false
      Tags:
        - Key: Name
          Value: giteadb

  # EFS File System
  Efs:
    Type: AWS::EFS::FileSystem
    Properties:
      FileSystemTags:
        - Key: Name
          Value: cmtr-1dfa3c08-efs

  # EFS Mount Targets
  EfsMountTarget1:
    Type: AWS::EFS::MountTarget
    Properties:
      FileSystemId: !Ref Efs
      SubnetId: !Ref PrivSubnet1
      SecurityGroups:
        - Ref: EfsSg

  EfsMountTarget2:
    Type: AWS::EFS::MountTarget
    Properties:
      FileSystemId: !Ref Efs
      SubnetId: !Ref PrivSubnet2
      SecurityGroups:
        - Ref: EfsSg

  # IAM Role for EC2 instances
  Ec2IamRole:
    Type: AWS::IAM::Role
    Properties:
      RoleName: cmtr-1dfa3c08-role
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Action: "sts:AssumeRole"
            Effect: "Allow"
            Principal:
              Service: "ec2.amazonaws.com"
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
        - arn:aws:iam::aws:policy/AdministratorAccess

  # IAM Instance Profile for EC2 instances
  IamInstanceProfile:
    Type: AWS::IAM::InstanceProfile
    Properties:
      InstanceProfileName: cmtr-1dfa3c08-profile
      Roles:
        - Ref: Ec2IamRole

  # Launch Template for EC2 Instances
  LaunchTemplate:
    Type: AWS::EC2::LaunchTemplate
    DependsOn:
      - EfsMountTarget1
      - EfsMountTarget2
    Properties:
      LaunchTemplateName: cmtr-1dfa3c08-launch-template
      VersionDescription: "1"
      LaunchTemplateData:
        InstanceType: t2.micro
        ImageId: ami-05b10e08d247fb927
        SecurityGroupIds:
          - Ref: Ec2Sg
        IamInstanceProfile:
          Arn: !GetAtt IamInstanceProfile.Arn
        UserData:
          Fn::Base64: !Sub |
            #!/bin/bash
            sudo dnf update -y
            sudo dnf install docker -y
            sudo systemctl start docker
            sudo systemctl enable docker
            sudo curl -L https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m) -o /usr/local/bin/docker-compose
            sudo chmod +x /usr/local/bin/docker-compose
            sudo mkdir -p /gitea
            sudo mount -t efs ${Efs}.efs.us-east-1.amazonaws.com:/ /gitea
            cd /gitea
            cat <<EOF > /gitea/docker-compose.yml
              services:
                gitea:
                  image: gitea/gitea:latest
                  container_name: gitea
                  restart: always
                  ports:
                    - "80:3000"
                  environment:
                    - GITEA__database__DB_TYPE=mysql
                    - GITEA__database__HOST=${GiteaRds.Endpoint.Address}
                    - GITEA__database__NAME=gitea
                    - GITEA__database__USER=admin
                    - GITEA__database__PASSWD=password123
                    - GITEA__server__ROOT_URL=http://localhost:3000/
                  volumes:
                    - /gitea:/data
                  networks:
                    - gitea-net

              networks:
                gitea-net:
                  driver: bridge
            EOF
            sudo docker-compose up -d

  # Auto Scaling Group
  AutoScalingGroup:
    Type: AWS::AutoScaling::AutoScalingGroup
    Properties:
      MinSize: "2"
      MaxSize: "4"
      LaunchTemplate:
        LaunchTemplateId: !Ref LaunchTemplate
        Version: !GetAtt LaunchTemplate.LatestVersionNumber
      VPCZoneIdentifier:
        - Ref: PubSubnet1
        - Ref: PubSubnet2
      TargetGroupARNs:
        - Ref: TargetGroup

  # Scale Policy
  ScalePolicy:
    Type: AWS::AutoScaling::ScalingPolicy
    Properties:
      PolicyType: TargetTrackingScaling
      AutoScalingGroupName: !Ref AutoScalingGroup
      TargetTrackingConfiguration:
        PredefinedMetricSpecification:
          PredefinedMetricType: ALBRequestCountPerTarget
          ResourceLabel: !Join 
            - '/' 
            - - !GetAtt Alb.LoadBalancerFullName
              - !GetAtt TargetGroup.TargetGroupFullName
        TargetValue: 10

  # CloudWatch Dashboard
  CloudWatchDashboard:
    Type: AWS::CloudWatch::Dashboard
    Properties:
      DashboardName: cmtr-1dfa3c08-dashboard
      DashboardBody: !Sub |
        {
          "widgets": [
            {
              "type": "metric",
              "x": 0,
              "y": 0,
              "width": 12,
              "height": 6,
              "properties": {
                "metrics": [
                  [ "AWS/RDS", "CPUUtilization", "DBInstanceIdentifier", "giteadb" ],
                  [ "AWS/RDS", "DatabaseConnections", "DBInstanceIdentifier", "giteadb" ],
                  [ "AWS/ElasticLoadBalancing", "HealthyHostCount", "LoadBalancer", "${Alb}" ],
                  [ "AWS/ElasticLoadBalancing", "RequestCount", "LoadBalancer", "${Alb}" ],
                  [ "AWS/EFS", "ClientConnections", "FileSystemId", "${Efs}" ]
                ],
                "view": "timeSeries",
                "stacked": false,
                "region": "us-east-1",
                "title": "Gitea Metrics",
                "period": 300
              }
            }
          ]
        }
```

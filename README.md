# AWS-LOAD-BALANCER
# EX 6B AWS LOAD BALANCER
### NAME: THASLIMA BANU V
### REG NO: 26018475
## AIM
To use Elastic Load Balancing (ELB) and Auto Scaling services to load balance and automatically scale an AWS infrastructure.

## ALGORITHM
### Step 1: Create an AMI for Auto Scaling
Open the EC2 console, confirm that Web Server 1 is running (2/2 status checks passed), select the instance, and choose Actions → Image and templates → Create image. Name it "WebServerAMI" and create it. This AMI will be used to launch identical instances later.

### Step 2: Create a Target Group and Load Balancer
Create a Target Group named "LabGroup" (type: Instances, VPC: Lab VPC) without registering targets yet. Then create an Application Load Balancer named "LabELB" under Lab VPC, mapped to Public Subnet 1 and Public Subnet 2, using the Web Security Group, with the HTTP:80 listener forwarding to LabGroup.

### Step 3: Create a Launch Template and Auto Scaling Group
Create a Launch Template named "LabConfig" using the WebServerAMI, instance type t2.micro, key pair "vockey", the Web Security Group, and Detailed CloudWatch monitoring enabled. Using this template, create an Auto Scaling group named "Lab Auto Scaling Group" attached to Private Subnet 1 and Private Subnet 2, linked to the LabGroup target group, with desired/minimum/maximum capacity of 2/2/6 and a target tracking scaling policy set to maintain 60% average CPU utilization.

### Step 4: Verify Load Balancing
Confirm that two new "Lab Instance" EC2 instances were launched by Auto Scaling and that both show a "healthy" status in the LabGroup target group. Copy the Load Balancer's DNS name and open it in a browser to confirm the application is being served correctly through the load balancer.

### Step 5: Test Auto Scaling
Lower the scaling policy's target CPU value to 50% to make scaling trigger sooner, then use the application's "Load Test" feature to generate high CPU load across the instances. Monitor the CloudWatch alarms (AlarmLow/AlarmHigh) until AlarmHigh enters the "In alarm" state, then verify in the EC2 console that additional instances were automatically launched to handle the load.

### Step 6: Terminate the Original Web Server
Select Web Server 1 (the original instance used to create the AMI) and terminate it, since it is no longer needed once the Auto Scaling group is managing instances independently.

## OUTPUT

<img width="960" height="1140" alt="Screenshot 2026-11-18 151734" src="https://github.com/user-attachments/assets/39b9217b-ce4e-4546-ae61-eadbf2ef26d4" />
<img width="955" height="1130" alt="Screenshot 2026-11-18 151934" src="https://github.com/user-attachments/assets/3ff7ed1c-98c0-4231-9a17-46b49388ed1b" />
<img width="955" height="1133" alt="Screenshot 2026-11-18 152632" src="https://github.com/user-attachments/assets/9e5930fa-d0c5-4900-a56b-cc16f4430102" />
<img width="963" height="1138" alt="Screenshot 2026-11-18 154320" src="https://github.com/user-attachments/assets/0fd17185-6253-4806-aaf3-fb835f06a296" />
<img width="950" height="1082" alt="Screenshot 2026-11-18 155112" src="https://github.com/user-attachments/assets/0b77e357-b21c-475c-8ca0-597035d526a4" />
<img width="1880" height="973" alt="Screenshot 2026-11-18 160317" src="https://github.com/user-attachments/assets/0ae30760-bf20-4505-be48-409120efe426" />



## RESULT
Thus, an AMI was created from a running EC2 instance, a Load Balancer was configured to distribute traffic across multiple instances, an Auto Scaling group was set up with a target tracking scaling policy, and the infrastructure was verified to automatically scale out under increased load using CloudWatch alarms.

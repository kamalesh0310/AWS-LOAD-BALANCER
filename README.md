# AWS-LOAD-BALANCER
AWS LOAD BALANCER
AWS-LOAD-BALANCER
AIM
To use Elastic Load Balancing (ELB) and Auto Scaling services to load balance and automatically scale an AWS infrastructure.

ALGORITHM
Step 1: Create an AMI for Auto Scaling
Open the EC2 console, confirm that Web Server 1 is running (2/2 status checks passed), select the instance, and choose Actions → Image and templates → Create image. Name it "WebServerAMI" and create it. This AMI will be used to launch identical instances later.

Step 2: Create a Target Group and Load Balancer
Create a Target Group named "LabGroup" (type: Instances, VPC: Lab VPC) without registering targets yet. Then create an Application Load Balancer named "LabELB" under Lab VPC, mapped to Public Subnet 1 and Public Subnet 2, using the Web Security Group, with the HTTP:80 listener forwarding to LabGroup.

Step 3: Create a Launch Template and Auto Scaling Group
Create a Launch Template named "LabConfig" using the WebServerAMI, instance type t2.micro, key pair "vockey", the Web Security Group, and Detailed CloudWatch monitoring enabled. Using this template, create an Auto Scaling group named "Lab Auto Scaling Group" attached to Private Subnet 1 and Private Subnet 2, linked to the LabGroup target group, with desired/minimum/maximum capacity of 2/2/6 and a target tracking scaling policy set to maintain 60% average CPU utilization.

Step 4: Verify Load Balancing
Confirm that two new "Lab Instance" EC2 instances were launched by Auto Scaling and that both show a "healthy" status in the LabGroup target group. Copy the Load Balancer's DNS name and open it in a browser to confirm the application is being served correctly through the load balancer.

Step 5: Test Auto Scaling
Lower the scaling policy's target CPU value to 50% to make scaling trigger sooner, then use the application's "Load Test" feature to generate high CPU load across the instances. Monitor the CloudWatch alarms (AlarmLow/AlarmHigh) until AlarmHigh enters the "In alarm" state, then verify in the EC2 console that additional instances were automatically launched to handle the load.

Step 6: Terminate the Original Web Server
Select Web Server 1 (the original instance used to create the AMI) and terminate it, since it is no longer needed once the Auto Scaling group is managing instances independently.

OUTPUT
<img width="1920" height="1080" alt="Screenshot (100)" src="https://github.com/user-attachments/assets/e15ab92f-3530-4e6b-9392-e9bbb9b7e397" />
<img width="1920" height="1080" alt="Screenshot (105)" src="https://github.com/user-attachments/assets/b4bf4703-1d18-4666-bda8-fb8f43cb37d4" />
<img width="1920" height="1080" alt="Screenshot (107)" src="https://github.com/user-attachments/assets/67674fcc-60cb-4280-93b8-590c83a392d7" />
<img width="1920" height="1080" alt="Screenshot (111)" src="https://github.com/user-attachments/assets/9aa74df1-2f00-4e35-a7a2-76501dbd7f1d" />
<img width="1920" height="1080" alt="Screenshot (115)" src="https://github.com/user-attachments/assets/f61c75dc-2ee6-4bfe-b144-851d85547428" />
<img width="1920" height="1080" alt="Screenshot (116)" src="https://github.com/user-attachments/assets/16a94259-0c3f-46cb-9889-e71902db0f4b" />
<img width="1920" height="1080" alt="Screenshot (117)" src="https://github.com/user-attachments/assets/91d497a8-3b0d-4183-a8f0-ff20553e727b" />
<img width="1920" height="1080" alt="Screenshot (118)" src="https://github.com/user-attachments/assets/d5b39a7c-a295-45cb-9176-eedc00153f5b" />
RESULT
Thus, an AMI was created from a running EC2 instance, a Load Balancer was configured to distribute traffic across multiple instances, an Auto Scaling group was set up with a target tracking scaling policy, and the infrastructure was verified to automatically scale out under increased load using CloudWatch alarms.


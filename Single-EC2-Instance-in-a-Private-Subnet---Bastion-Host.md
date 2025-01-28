### Goal:
The goal of this lab is to demonstrate how to access an EC2 instance launched in a private subnet using a bastion host.
### Step1: Create VPC
Create a new VPC with the Name tag my_vpc and the IPv4 CIDR block 192.168.0.0/16.
![image](https://github.com/user-attachments/assets/40eb805f-cd8e-48b9-a768-9f6c08737a08)
![image](https://github.com/user-attachments/assets/1191e1f7-e8c5-42a8-a7ee-51ac7feecdc9)
![image](https://github.com/user-attachments/assets/30a348cd-76a0-4a3b-9eff-4a79557fa8d6)
### Step2: Create an Internet Gateway
Create an internet gateway with name and attach with recently created 'my_vpc' VPC.
![image](https://github.com/user-attachments/assets/3b08af07-aaa5-4161-9e07-9774da618b54)
![image](https://github.com/user-attachments/assets/3b89f969-6fc9-406d-9530-b3b3c007b0fe)
![image](https://github.com/user-attachments/assets/6e0a49b9-a5c1-45ea-bbab-1033bb6efaab)
![image](https://github.com/user-attachments/assets/472d8f81-4444-419a-9b8c-a24112cbe411)
![image](https://github.com/user-attachments/assets/1d872f52-2ade-4888-abcb-1c8743f60dd6)
### Step3: Create the Public Subnet
Create a public subnet on my-vpc VPC with the Name tag public and IPv4 CIDR block 192.168.100.0/24.
![image](https://github.com/user-attachments/assets/66153f59-7d21-42e0-8106-28c1aa97d460)
![image](https://github.com/user-attachments/assets/08bdf469-1932-4d63-9839-33c35c954861)
### Step4: Enable auto-assign IPv4
Enable Auto-assign IPv4 in the newly created public subnet.
![image](https://github.com/user-attachments/assets/eaee01db-cf25-4960-b6f6-b5d7242ac7d1)
### Step5: Create route table
Create a new route table with the Name tag public and with a default route to the internet gateway created in step 2.
![image](https://github.com/user-attachments/assets/f8783371-b599-47d5-9da5-9f82ddcf3f58)
![image](https://github.com/user-attachments/assets/26c227aa-bde5-4ff6-8eb2-ee192dec1b53)
![image](https://github.com/user-attachments/assets/430d0173-5f87-497c-9da9-a761ceaad537)
![image](https://github.com/user-attachments/assets/4ccd3c48-0c67-4e4c-b69f-be237938e0b4)
![image](https://github.com/user-attachments/assets/2d6f6a30-57dc-4d8d-8ba1-7d6bdf40e38d)
![image](https://github.com/user-attachments/assets/a76c11a4-aa5f-4f22-b13e-cba34a9763ef)
### Step 6 - Associate the Route Table to the Public Subnet
Associate the newly created route table to the public subnet.
![image](https://github.com/user-attachments/assets/7f054fab-d83e-4f06-a05d-7d8d5fd3be57)
![image](https://github.com/user-attachments/assets/8fb0fa29-6091-4104-b419-4ce925328edc)
![image](https://github.com/user-attachments/assets/a30d6e00-8848-4871-b9f5-871ae123a771)
### Step 7 - Create the Private Subnet
Create a private subnet on with the Name tag private and the IPv4 CIDR block 192.168.200.0/24.
![image](https://github.com/user-attachments/assets/5d66945b-e8b1-478c-9625-f5fd85566518)
![image](https://github.com/user-attachments/assets/024c4193-c21d-4b9b-9811-b269370ac082)
### Step 8 - Launch the EC2 Instances
Launch two EC2 instances using the procedure, make sure that each subnet has one of the instances.
Note that the EC2 instance that you will create in the public subnet (labeled as A in the diagram) is necessary so you can later connect to the EC2 instance in the private subnet (labeled as B in the diagram). EC2 A is normally called bastion host or jump host.
![image](https://github.com/user-attachments/assets/cf7136a8-cf96-41e1-adcb-7a031a6896f3)
![image](https://github.com/user-attachments/assets/732fa7d4-0310-4c04-a12e-0a0c95edf777)
## Test and Validation
First add the EC2 key pair into your local ssh authentication agent using:
`ssh-add -K lab-002.pem (macos)`
`ssh-add -c lab-002.pem (linux)`
Then connect to the EC2 instance A but with ssh agent forwarding enabled:
`ssh -A ec2-user@<public-IP of A>`
Finally, from EC2 instance A ssh to the EC2 instance B using its private IP address:
`ssh <private-IP of B>`

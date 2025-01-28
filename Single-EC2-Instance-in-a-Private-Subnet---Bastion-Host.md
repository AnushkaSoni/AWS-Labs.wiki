### Goal:
The goal of this lab is to demonstrate how to access an EC2 instance launched in a private subnet using a bastion host.
### Step1: Create VPC
Create a new VPC with the Name tag lab-002 and the IPv4 CIDR block 192.168.0.0/16.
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





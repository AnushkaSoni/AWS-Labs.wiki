### Goal: 
Launch a single EC2 instance in a public subnet accessible over the Internet via SSH.
### Step1: 
Open the AWS console and search for EC2.
![image](https://github.com/user-attachments/assets/8777a9c0-5a6b-4a40-8c1a-55771aefc905)
### Step2: 
Click on Launch Instance.
![image](https://github.com/user-attachments/assets/91c840ee-70d4-4317-ab78-af1c7de690b6)
### Step3: 
Name your instance (it is optional), define number of instances you want to launch and select AMI (An AMI is a template that contains the software configuration (operating system, application server, and applications) required to launch your instance.)
![image](https://github.com/user-attachments/assets/5d632fe7-6c7a-439f-8c4a-cbd830e87b4c)
### Step4: 
Select the instance type for your instance. The instance type defines the CPU and memory capacity. It also specifies the storage architecture that the instance will suppport, along with network perfomance available.
### Step5: 
Create a new key pair and download it to your system.
![image](https://github.com/user-attachments/assets/69419a7b-851d-47c6-b8e4-f4c3b925a40e)
### Step6: 
Make sure you select the public default subnet and that the Auto-assign Public IP setting is enabled for that subnet. You may leave all the other settings with their default values.
![image](https://github.com/user-attachments/assets/9792144e-2b70-45be-8efd-5c81af5daa43)
### Step7:
You can accept the default settings which creates an EBS root volume.
![image](https://github.com/user-attachments/assets/b419a08a-7828-43af-9ac1-afe4b74785d0)
### Step8: 
Click on 'Launch Instance', check the settings if everything looks good, go on to Launch. You will be redirected to new window and see your instance launched successfully.
![image](https://github.com/user-attachments/assets/7f2cc535-8eea-48c7-b864-d5d88ca7f22f)

Once the instance is up and running you can test and validate it through terminal.aws-ec2 instance connect.
### Step1: 
Select the EC2 instance and click on 'Connect'.
![image](https://github.com/user-attachments/assets/d3f66a41-fc8b-401d-a7b4-0cc87a82d166)

From the new window, copy the example ssh command-line. It will have the following format:
`$ ssh -i "lab-001.pem" ec2-user@ec2-100-25-181-143.compute-1.amazonaws.com`
The ec2-user is the default user name in Amazon Linux AMIs. The hostname ec2-100-25-181-143.compute-1.amazonaws.com is the DNS name for your instance that AWS automatically defines. Open a terminal window and move to the folder where you saved the downloaded key file lab-001.pem. Change the permissions of the key file:

`$ chmod 400 lab-001.pem`
Paste and run the ssh command. You should be able to log into your instance. If you are a Windows user, you can also use Putty to connect. 
Follow this [link](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/putty.html?icmpid=docs_ec2_console) for instructions.


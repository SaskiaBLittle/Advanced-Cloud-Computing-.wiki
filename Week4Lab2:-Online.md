# Lab 4.2 - Public Cloud Foundations

# Part A - Launch Your First VM with the Console

Starting up the console on AWS and clicking the AWs button

## A1 - Launch an instance with the console wizard

<img width="1034" height="826" alt="image" src="https://github.com/user-attachments/assets/53067530-a2b8-43e1-8604-535b50b95574" />

## A2 - Study the machine you just made

Follow the set up instructions and name it

Console Key: sbl-console-key

.pem For use with openssh : meaning open git bash and ssh in

After launching you should be able to access your instance

<img width="1163" height="904" alt="image" src="https://github.com/user-attachments/assets/33cf1136-1c31-4b61-9fc7-fffeb21ce8de" />

## A3 - From console fields to CLI parameters

Reflection, looking at tables and locating your key

# Part B - Connect to Your VM

## B1 - Option 1: SSH from macOS, Linux, or Windows with OpenSSH

Open it in git bash

<img width="566" height="326" alt="image" src="https://github.com/user-attachments/assets/950869a1-40c5-4e46-8a41-9c2816adc7e5" />

## B4 - The same facts from inside the machine

Query the instance metadata service

get a session token (Valid 6 hours)

<img width="679" height="46" alt="image" src="https://github.com/user-attachments/assets/0f81e031-40db-4c04-a58b-40704696594d" />

now query attributes, presenting the token each time

<img width="554" height="321" alt="image" src="https://github.com/user-attachments/assets/5f6def33-ba97-4fb6-9734-3a9039b16ef5" />

Confirm the point made in Part A — the OS cannot see its own public address

<img width="709" height="230" alt="image" src="https://github.com/user-attachments/assets/c2081449-7c3f-4988-9251-d848817531c7" />

# Part C - Configure the AWS CLI on Your VM

## Step 4: Install the AWS CLI (if it is not already there)

Check

<img width="632" height="50" alt="image" src="https://github.com/user-attachments/assets/f664d178-3bf8-4bcd-877a-1f3dc86f5688" />

## Step 5: Give the CLI your credentials

[default]
aws_access_key_id=ASIA4LPVVBIJ7X4OC5OH
aws_secret_access_key=Aj1ytE5lDbs0athzamYjijJAapMJOLK/Qvs5UFA3
aws_session_token=IQoJb3JpZ2luX2VjEA8aCXVzLXdlc3QtMiJGMEQCIEdXxJ8PyoyOtz7MP2WW8bHVydtTNtWq2KdcDe3MJD/yAiAPnZJorR39VPq1mao3iqjyOE7ncEHIBSis02EVyWIpBCqqAgjX//////////8BEAQaDDg0OTMwODA5Mjk0NyIMl/Auv4p2BYMcMBKRKv4BQ6ZkB/q8Xy3l0GStYWzjAd5feUyyTIojj5Y/C8sxAh1TfTKZtcLnewQtevCZznJqsBkkIrOtv+GL6AFVYnjTiZmwjVDWBbD0xHTVo4auRoXNaEB97z2TdfGDR0c/bbfCdKO2HOkGimNQCIS6lT52SYXIRgZL45DENoenaq5IKf95V9GV7x3/zvzLT9DFt6pvpCOs6OABrDMxERGZVjSEW6T2LTYF1RJf+m6f6bGfhRUbkA2tMKsD52fJoslQAGBkOKkwL6nE9NX5tq+h2fL42EGtdW8VUrBdy8hazDbhdhcPRkiRs9TJv0OFfi8yJUHeTqx3FkbvnNkd7gEm4eUwvePz0wY6ngE98UPM2GQR5WnuMV1JHaKBpRE0EFzu1TOp2dTBiB9EPDhUGFWI3H1AetEIMtzDCtVzAnqBD51ehRxTTvTTZqznUtkxzPhVZXHbaX9HahtGH7oErlrpt88I+0+N2f/o0Hh293D3kT5Bw+WUkHy2zJIIxYJWeBbVBrpomtLQPnHmQLAIrdZ5UsYOQJuQDnHgitsYWnoiZN6FvOYFOM/wMQ==

<img width="749" height="513" alt="image" src="https://github.com/user-attachments/assets/7056e440-52d4-4a12-99e5-1529ad54c5dd" />

Then set your region in the config file

<img width="746" height="516" alt="image" src="https://github.com/user-attachments/assets/3f36a3d8-5e4d-4e9c-a1a5-ab5e340d68b6" />

## Step 6: Inspect the files you just created, then verify

<img width="741" height="244" alt="image" src="https://github.com/user-attachments/assets/d63976ea-175d-4a81-8049-34b83072c7a9" />

Now confirm the CLI is authenticated as the identity you expect

<img width="563" height="106" alt="image" src="https://github.com/user-attachments/assets/1093b9c2-67b6-4896-ac96-27ed5933cd92" />

## Step 7: Read your instance’s attributes back a third way

<img width="513" height="273" alt="image" src="https://github.com/user-attachments/assets/043feb94-8deb-4924-a169-665400f70714" />

# Part D - Identity: Exploring IAM in the Console and the CLI

## Task 3: Observe IAM configuration in the AWS Management Console

<img width="1624" height="844" alt="image" src="https://github.com/user-attachments/assets/7363dd94-b082-47d7-80eb-ca14986eba5c" />

enable

<img width="847" height="292" alt="image" src="https://github.com/user-attachments/assets/846dfcb5-fa26-4786-8266-3aea8294f01d" />

## Task 4: See the same identity information from the CLI

This shows how we currently have a limited policy meaning there are no users

<img width="732" height="135" alt="image" src="https://github.com/user-attachments/assets/4aa6f9ac-8f38-4da5-b56c-aed74c7365dd" />

# Part E - Launching a Second Instance from the CLI

## Step 8: Create a key pair

<img width="402" height="96" alt="image" src="https://github.com/user-attachments/assets/1532c36f-4f1f-46a4-a14a-1d42285d02ef" />

## Step 9: Find a current Amazon Linux AMI ID

<img width="598" height="106" alt="image" src="https://github.com/user-attachments/assets/89875951-0284-446c-a646-f56bc42e6c37" />

## Step 10: Launch the instance via the CLI

aws ec2 run-instances \
--image-id ami-0bdc7d025135d7b49 \
--instance-type t2.micro \
--key-name sbl-console-key \
--tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=ab12-cli-web}]' \
--query 'Instances[0].InstanceId' \
--output text

<img width="588" height="133" alt="image" src="https://github.com/user-attachments/assets/9799c659-fecd-41a7-b21f-4aa880045658" />

<img width="1410" height="318" alt="image" src="https://github.com/user-attachments/assets/096ef489-9d35-4769-8bf9-7c8f3c90142e" />

## Step 11: Check instance status and get its public IP

aws ec2 describe-instances \
--instance-ids i-06197a4df51ad25f4 \
--query 'Reservations[0].Instances[0].[State.Name,PublicIpAddress]' \
--output text

<img width="498" height="89" alt="image" src="https://github.com/user-attachments/assets/1a4c5763-47a7-4579-af49-fbe990fa3ace" />

# Part F - Security Groups: Your First Network Boundary

## Step 12: Find your public IP and create a scoped security group

<img width="487" height="47" alt="image" src="https://github.com/user-attachments/assets/9c6bc1a9-144a-4d54-a78a-cc1d7d3dba9e" />

aws ec2 create-security-group \
--group-name ab12-cli-sg \
--description "Lab - SSH from my IP only" \
--query 'GroupId' --output text

<img width="452" height="96" alt="image" src="https://github.com/user-attachments/assets/acebcfbe-0855-425b-a09f-0534150db4f3" />

aws ec2 authorize-security-group-ingress \
--group-id sg-00c79606f372c3cf1 \
--protocol tcp --port 22 \
--cidr 54.210.244.108/32

<img width="733" height="314" alt="image" src="https://github.com/user-attachments/assets/8c3a3cbf-d74d-4996-9bfe-90d6b7b69ba1" />

## Step 13: Attach the security group to your instance

aws ec2 modify-instance-attribute \
--instance-id i-06197a4df51ad25f4 \
--groups sg-00c79606f372c3cf1

<img width="476" height="63" alt="image" src="https://github.com/user-attachments/assets/ec5966a7-bdd3-41ce-9fdb-5f57309abca9" />

## Step 14: Connect over SSH

ssh -i sbl-console-key.pem ec2-user@184.73.114.255

<img width="569" height="326" alt="image" src="https://github.com/user-attachments/assets/34eabc31-6efd-4fae-9983-95a2d9c11a21" />

# Part G - Tagging, Cost Hygiene, and Cleanup

## Task 5: Tag your resources consistently

aws ec2 create-tags \
--resources i-06197a4df51ad25f4 sg-00c79606f372c3cf1 \
--tags Key=Owner,Value=<your-initials> Key=Lab,Value=lab4-foundations

## Step 15: Tear everything down

CLI Created resources

aws ec2 terminate-instances --instance-ids i-06197a4df51ad25f4 
aws ec2 delete-security-group --group-id sg-00c79606f372c3cf1
aws ec2 delete-key-pair --key-name ab12-labkey
rm ab12-labkey.pem

<img width="736" height="400" alt="image" src="https://github.com/user-attachments/assets/3a23a551-322a-4d69-945a-7959244d8aa7" />

console created resources


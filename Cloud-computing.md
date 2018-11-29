The Analytics Hub provides cloud computing infrastructure to Earth Lab members and affiliates through Amazon Web Services (AWS). 

## What is cloud computing

Cloud computing is when you rent a computer from someone else and connect to it via the internet to do stuff. 
Contrary to expectation, clouds do not play a significant role in the process. 
At Earth Lab we use cloud computing to access hardware that we do not have locally. 
For example, if I need a machine with 8 CPU cores, I can rent one from Amazon Web Services and pay an hourly rate for what I use. 

## Why use cloud computing

The primary applications that we have for cloud computing are:

- Parallel CPU intensive applications: you are running a job that requires many CPU cores, which are running in parallel.
- High memory applications: you are reading in some huge dataset into memory (because there is no way to chunk it out into smaller tasks), and you need a lot of RAM. 
- GPU enabled linear algebra heavy/deep learning applications: you need access to a machine with one or more GPUs. For example, you're training a model in Pytorch or Tensorflow. 
- Long-running applications: your workload needs to run for hours or days. 


## Getting started

### 1. Get AWS credentials

To start using Amazon Web Services, you'll need AWS credentials. 
Contact the Analytics Hub directly to get these. 
Once your request is processed, you'll receive a CSV file with your user name, a temporary password, access key ID, secret access key, and a login link. 
**Save this CSV file in a secure location on your computer**.

Your AWS credentials should be kept secret. 
Do not release them to the public, especially your password, access key ID, or secret access key. 
In particular, never commit these to a git repository. 
We have had these accidentally posted on GitHub in the past, and this is a major security risk. 

### 2. Log in to the AWS console

Once you have your user name and password, log in to the AWS console here: https://732215511434.signin.aws.amazon.com/console

From here, you can access specific AWS services using the search bar. 
We will cover two: 

#### EC2 ("Elastic Compute Cloud")

Amazon EC2 is basically a computer rental service. 
In other words, if you need access to a computer with 8 CPUs and 32 GB of RAM, or a computer with a GPU, you can use EC2 to temporarily gain access, do your analysis, and pay by the hour only for the resources that you've used. 
For more on EC2 see https://aws.amazon.com/ec2/

#### S3 ("Simple Storage Service")

Amazon S3 is basically a place to store data, kind of like an external hard drive.
If you need a space to store data temporarily, S3 is relatively cheap and the transfer speeds from S3 to EC2 and from EC2 to S3 are very fast. 
for more on S3 see https://aws.amazon.com/s3/

### 3. Use RStudio or Jupyter on EC2

Next, we'll walk through our most common use case: setting up an RStudio or Jupyter Notebook instance on EC2. 
The goal here is to deploy a familiar development environment in the cloud, and use a web browser to connect and do your work. 

From the AWS console, find EC2 in the search bar and click on it.
This will bring you to the EC2 Dashboard. 

#### Selecting the Oregon region

Make sure that "Oregon"/US West (Oregon) is selected as your AWS region in the upper right. 
If this is your first time logging in, your default region may be "Ohio"/US East (Ohio).

![](https://github.com/earthlab/analytics-hub/blob/master/fig/ec2-region-dropdown.png)

#### Launching an instance

Next, click the big blue button "Launch Instance".

This will bring you to Step 1: Choose an Amazon Machine Image (AMI). 
On the left panel, choose "My AMIs", and select the most recent YYYY-mm-dd-earthlab-docker image (see the AMI Name field): 


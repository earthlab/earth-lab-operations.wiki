## What is Scalable Compute? Aren't HPC and Cloud the same? What makes them different?

Scalable compute refers to clusters of networked computers that increase our capacity to run jobs with big data and require many cores and/or a lot of random access memory (RAM) for intermediate data storage mid-processing stream. Physically, HPC and "cloud" are the same thing! HPC stands for High-Performance Computing that are supercomputers owned by a single organization and often available to the employees within that organization. "Cloud" is often used to reference commercial cloud that offers supercomputer capability to anyone who has funds to pay for the service. 

## Why use scalable compute?
- Parallel CPU intensive applications: you are running a job that requires many CPU cores, which are running in parallel.
- High memory applications: you are reading in some huge dataset into memory (because there is no way to chunk it out into smaller tasks), and you need a lot of RAM. 
- GPU enabled linear algebra heavy/deep learning applications: you need access to a machine with one or more GPUs. For example, you're training a model in Pytorch or Tensorflow. 
- Long-running applications: your workload needs to run for hours or days. 

## When should I use HPC vs Cloud?
### Cloud Advantages and Disadvantages
> * **Advantages:** Non-exclusive use by anyone with money as there are lower firewall barriers for cross-organization collaboration. Users can share data easily and not have to move data around, merely open permissions for access to their collaborators (or publicly). There is also a seemingly bottom-less pit to the amount of compute you can request at any given time, provided you have the funds to pay for it.
> * **Disadvantages:** It can be expensive and often has complex cost models that result in hidden costs and surprise bills

#### Use AWS for:
* Forward-processing, streaming for real-time compute
* Access to government data already in AWS without download or moving data around
* Need for access to HPC data stored

#### Use Google Earth Engine for:
* analyzing datasets that are already stored in Google Earth Engine
* LIMITS: downloading lots of raster data is challenging. The learning curve for the programming language can be steep because there are many Earth Engine-specific syntax rules (even though the base languages are JavaScript and Python). However, there are libraries of other users' code, as well as dedicated tutorials that are constantly improving and becoming more available.

### HPC Advantages and Disadvantages
> * **Advantages:** The company hosting the HPC supercomputer often offer discounts for using these services and they have built-in firewalls to protect users.
> * **Disadvantages:** There are often limits on who can access the system, which can limit collaborations. Also, there are often limits on the supercomputing resources the organization has available so you may spend time waiting in queue to run your job or waiting for a renewed compute allocation. Furthermore, you may have to spend time waiting to move data round between different owned systems as it is often hard to expose just a part of the system to an outside collaborator.

#### Use HPC for:
* Big compute (MCMC, simulations, future projections) that doesn’t require a ton of data for batch processing
* Access to Petalibrary and GLOBUS

## Trainings
### HPC offered by CU Research Computing
* [New User Seminar](https://github.com/ResearchComputing/New_User_Seminar)
* [User Guides](https://curc.readthedocs.io/en/latest/)
* [Events and Training](https://www.colorado.edu/rc/events)

### AWS Cloud Computing
To set up an account, please work with the Analytics Hub Staff. We will need to identify a project for the work you expect to perform. Note that every project must have its own account as this is linked to the payment of your use on that account. We use the CU Federated AWS with each grant linked to its own AWS project. Analytics Hub will help you set up your account through CU to ensure proper project tagging. Once you are set up, you can follow the instructions below on how to set up an instance and get to work!

There are many advantages to using the CU Federated AWS:
1. Simplified user onboarding and account maintenance. You can use your CU Identikey log-in and DUO MFA (two-factor authentication). Also,  You can have several AWS accounts for your single sign-on.
2. Improved Security - CU supported IT security (i.e., removal of public access keys to Github)
3. Each Account is linked to a single grant workspace, that will help you with reproducibility as you can easily (dockerize)[https://github.com/earthlab/analytics-hub/wiki/Docker] only the relevant code for the workflows specific to a grant
4. It's cheaper! CU has a negotiated a discounted rate as a big institution. This can save you up to 5%! CU is part of a consortium that gets a bulk price discount from AWS on the order of 5% this Reduced overhead to Earth Lab staff for monthly charging.
5. There is a direct line of communication between AWS and CU High Performance Computing so you can work with Analytics Hub staff to create a cost-optimized data processing and storage getting from both types of scalable compute.

Some caveats:
1. You _**must be diligent about using the appropriate account for the work you are doing**_. It is illegal to use federal dollars on a grant for use on another project.
2. AWS costs money, so we don’t want to be using it for long-term data storage (see HPC vs AWS use cases)
3. Please notify Analytics Hub Director if you plan to do any big computing pushes as this costs money and we want to make sure you have the funds available.

#### AWS Resources

* [AWS Frequently Asked Questions](https://curc.readthedocs.io/en/latest/cloud/aws/index.html)
* [AWS Getting Started](https://curc.readthedocs.io/en/latest/cloud/aws/getting-started/index.html)
* [AWS Troubleshooting](https://curc.readthedocs.io/en/latest/cloud/aws/troubleshooting/troubleshooting.html)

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

To get started, see our quick start tutorial: INSERT LINK HERE
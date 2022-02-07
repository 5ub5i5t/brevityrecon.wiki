# Summary
There are a lot of different ways and steps required to get brevityrecon setup and working.

The current process is quite manual and requires using various .sh scripts and manually creating the AWS infrastructure.

In the future it would be nice to build all of this with Terraform to leverage best practices for Infrastructure as Code (IaC).

## Original Documentation
Make sure to read through the original documentation on the "Brevity In Motion" website.

[Bug Bounty Cloud Automation at Scale](https://www.brevityinmotion.com/bug-bounties-cloud-automation-at-scale/)

[AWS Step Functions to accelerate bug bounty recon workflows](https://www.brevityinmotion.com/aws-step-functions-to-accelerate-bug-bounty-recon-workflows/)

## Manual AWS Setup

### Create a new user in IAM
Make sure you aren't using the AWS "root" account for any development work. Create a new user to use instead.

### AWS Cloud9
Cloud9 IDE was originally used for the development process of brevityrecon. If you do not want to have to change the path in a lot of the brevityrecon scripts, then you will want to setup a Cloud9 environment as well. Using a Cloud9 environment will give you the proper "/home/ec2-user/environment" path that is in the brevityrecon scripts.

Once you have Cloud9 setup you can clone this repo for the next steps.

** ALTERNATIVELY **
You could also build a local image of the "Amazon Linux" environment instead of using Cloud9.
[Amazon Linux 2 Virtual Machine Download](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/amazon-linux-2-virtual-machine.html#amazon-linux-2-virtual-machine-download)

---

In Cloud9 environment clone with this repo with:

`git clone https://github.com/JonHInfoSec/brevityrecon.git`

Install boto3
`pip install boto3`
`pip install docker`

cd `/home/ec2-user/environment/brevityrecon/`

You might need to create a new "brevity-infra" folder and copy all of the "lambdas" and "lib" into that folder before running the scripts (.sh). 

You might also want to update all of the "python3.7" to the latest version of python. Right now it is "python3.9".

You will also need to create your own IAM roles, S3 buckets, etc. that are listed in the .sh files.

# -Deploying-a-Highly-Available-Web-App-on-AWS-CloudFront-ALB-EC2-SSM
## Architecture
A production-grade, highly available web application deployed on AWS using a 
secure, scalable multi-layer architecture. The app is served globally via
Amazon CloudFront, load balanced across two EC2 instances(on two regionns) running Nginx, 
with a fully SSH-free deployment pipeline using AWS Systems Manager and S3.

Live URL: https://d1iyiv1byaatz1.cloudfront.net

## Tech Stack

| Layer | Service | Details |

Cloud Delivery Network | Amazon CloudFront | Global edge caching, HTTP origin |
Load Balancer | Application Load Balancer | Internet-facing, port 80, round-robin |
Compute | Amazon EC2 (x2) | `t3.micro`, Nginx, two Availability Zones |
Networking | Amazon VPC | Private subnets, no public EC2 exposure |
Storage| Amazon S3 | Deployment artifact storage |
Deployment | AWS Systems Manager | SSM Run Command — zero SSH access |
Private S3 Access | VPC Gateway Endpoint | S3 access without internet routing |
Region| eu-north-1 | Stockholm, Sweden |

## Key Features
- Zero SSH architecture — Port 22 is never opened. All deployments are 
  handled via AWS Systems Manager Run Command, the same pattern used in 
  enterprise production environments
- Private networking — EC2 instances live in private subnets and never 
  touch the public internet. S3 access is routed privately through a VPC 
  Gateway Endpoint
- High availability — Two EC2 instances deployed across two separate 
  Availability Zones. If one AZ goes down, the ALB automatically routes 
  all traffic to the healthy instance
- Global performance — CloudFront serves content from 400+ edge 
  locations worldwide, reducing latency for users regardless of location

## Deployment Process

No SSH. No open ports. Here is how the code gets from the local machine to 
production:

1. App files (HTML, CSS, JS) are uploaded to an S3 bucket
2. SSM Run Command sends a shell script to both EC2 instances remotely
3. The script pulls files from S3 via the VPC Gateway Endpoint
   (private AWS network — no internet)
4. Files are copied to `/usr/share/nginx/html/`
5. Nginx serves the updated app immediately

## Troubleshooting PROCESS

1. EC2 Instances Could Not Reach S3
Problem: SSM deployment script failed — EC2 instances could not pull 
files from S3.

Root Cause:Instances were in private subnets with no internet gateway. 
S3 requests were being routed to the public internet, which was blocked by 
the subnet route table.

Fix: Created an S3 VPC Gateway Endpoint. This adds a private route 
inside the VPC directly to S3, so instances reach S3 buckets entirely within 
the AWS network — no internet access required.

2. CloudFront Returning 504 Gateway Timeout
Problem: `https://d1iyiv1byaatz1.cloudfront.net` returned a 
`504 Gateway Timeout` despite the ALB and EC2 instances being healthy.

Diagnosis:
- Both EC2 instances confirmed *healthy* in ALB target group `my-app-tg`
- ALB confirmed *active* with a port 80 HTTP listener
- CloudFront origin settings revealed *Protocol Policy: HTTPS only*

Root Cause: CloudFront was forwarding all requests to the ALB on 
**port 443 (HTTPS)**, but the ALB only had a **port 80 (HTTP) listener**. 
Every request timed out because nothing was listening on 443.

Fix: Changed CloudFront origin Protocol Policy from `HTTPS only` → 
`HTTP only`. CloudFront now correctly forwards requests to the ALB on 
port 80.
3. Finding the Right Deployment Method

Problem: Needed a way to get application files onto the EC2 instances
without opening SSH access through the instances or exposing port 22.

Process:

The first step was installing the **AWS CLI on Windows locally** to be able
to interact with AWS services from the terminal. From there, several
deployment approaches were explored before landing on the right one:

| Method | Reason Rejected |

| SCP / SSH | Requires port 22 open — against the no-SSH goal |
| EC2 Instance Connect | Browser-based SSH — still requires port 22 on the security group |
| AWS CodeDeploy | Viable but added significant complexity for a simple file deployment |
| Manual upload via EC2 console | Not scalable, not repeatable, not automatable |

Fix:

Settled on **S3 + SSM Run Command** as the cleanest solution:

1. AWS CLI installed locally on Windows
2. App files uploaded to S3 from the local machine using the CLI
3. SSM Run Command triggers a shell script on both EC2 instances remotely
4. Script pulls files from S3 via the VPC Gateway Endpoint (private network)
5. Files land in `/usr/share/nginx/html/` and Nginx serves them immediately

No open ports. No manual steps. Fully repeatable on every deployment.


## Infrastructure Details

| Resource | ID / Value |

| CloudFront Distribution | `E12JMRVZDMIB8Z` |
| CloudFront Domain | `d1iyiv1byaatz1.cloudfront.net` |
| ALB Name | `my-app-alb` |
| ALB DNS | `my-app-alb-773997134.eu-north-1.elb.amazonaws.com` |
| EC2 Instance 1 | `i-0411e087187cb41d9` — `myapp-server-1` |
| EC2 Instance 2 | `i-04905e5b45675f050` — `my-app-server-2` |
| Instance Type | `t3.micro` |
| VPC | `vpc-0ac4afa796b5dbcea` |
| Region | `eu-north-1` (Stockholm) |







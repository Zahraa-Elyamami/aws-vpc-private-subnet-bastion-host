# AWS VPC Architecture: Secure SSH Access to a Private Subnet via Bastion Host

## Overview
In a production AWS environment, backend servers and databases should never be exposed directly to the public internet. This project demonstrates how to isolate an Amazon EC2 instance inside a private subnet while maintaining secure administrative access using a public-facing bastion host (`ps_webserver`) in `us-west-2` (Oregon) from a Linux (WSL) environment.
## Architecture Diagram
![Bastion Host Architecture Diagram](0-bastion-architecture-diagram.jpg)

## VPC Architecture & Resource Map
![VPC Resource Map](1-vpc-resource-map.png)

## Traffic Flow & Security Design
1. **Admin Workstation (WSL) → Bastion Host (`ps_webserver`):** Initiated an SSH connection over TCP Port 22 to the public subnet instance using SSH Agent Forwarding (`ssh -A`) so the private `.pem` key is never stored on the bastion server.
2. **Bastion Host → Private Backend Instance:** Pivoted over SSH to the private EC2 instance via its internal VPC private IPv4 address.
3. **Zero Public Exposure:** Verified `100% packet loss` to external public IPs (`8.8.8.8`) from the private instance, confirming complete isolation with no public IP, Internet Gateway route, or NAT Gateway.

## Security Group Chaining (Least Privilege)
* **`bastion-public-sg`:** Restricts inbound SSH (Port 22) strictly to the administrator's `/32` IP address.
* **`private-backend-sg`:** Restricts inbound SSH (Port 22) exclusively to traffic originating from `bastion-public-sg`.

![Private Security Group Rules](2-private-sg-rules.png)

## WSL Terminal Verification
* Transferred key to native WSL Linux filesystem (`~/aws-bastion-lab/`) and enforced `chmod 400` permissions.
* Loaded identity into `ssh-agent` and verified two-hop SSH connectivity and network isolation.

![WSL SSH Jump Proof](3-wsl-ssh-jump.png)

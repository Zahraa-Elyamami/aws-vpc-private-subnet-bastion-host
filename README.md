# AWS VPC Architecture: Secure SSH Access to a Private Subnet via Bastion Host

## Overview
In a production AWS environment, backend servers and databases should never be exposed directly to the public internet. This project demonstrates how to isolate an Amazon EC2 instance inside a private subnet while maintaining secure administrative access using a public-facing bastion host (`ps_webserver`) in `us-east-1`.

## Architecture & Traffic Flow
1. **Local Machine → Bastion Host (`ps_webserver`):** Administrator initiates an SSH connection over Port 22 to the public subnet instance using a private `.pem` key pair.
2. **Bastion Host → Private Instance:** From `ps_webserver`, the administrator pivots (SSH jump) into the isolated private subnet EC2 instance over its private IP address.
3. **Isolation:** The private instance has no public IP address and no direct route to an Internet Gateway, blocking all unsolicited inbound internet traffic.

## Key AWS Services & Security Controls
* **Amazon VPC:** Segmented network into Public and Private subnets to enforce defense-in-depth.
* **Amazon EC2 (`ps_webserver`):** Deployed in the public subnet to act as a hardened jump host/bastion.
* **Amazon EC2 (Private Instance):** Deployed in the private subnet to host backend workloads away from public exposure.
* **Security Groups (Stateful Firewalls):**
  * **Public Security Group:** Allows inbound SSH (TCP Port 22) strictly from authorized administrator IP ranges.
  * **Private Security Group:** Restricts inbound SSH (TCP Port 22) *only* to traffic originating from the Public Security Group ID—blocking all other VPC or external traffic.
* **Key Pairs (`.pem`) & Linux Permissions:** Enforced `chmod 400` permissions on private key files to meet strict SSH client security requirements.

## Skills Demonstrated & Support Relevance
* **Network Troubleshooting:** Verified Security Group chaining, subnet routing boundaries, and private IP reachability.
* **Linux Administration:** Configured SSH key permissions (`chmod 400`), agent forwarding / key management, and terminal-based remote connections.
* **Least Privilege Networking:** Applied stateful firewall rules referencing Security Group IDs rather than broad CIDR blocks.

# AWS VPC Practical – Public & Private Subnet with Bastion Host and NAT Gateway

## 📌 Objective
Understand how AWS VPC works by creating:

- Custom VPC
- Public Subnet
- Private Subnet
- Internet Gateway (IGW)
- Route Tables
- Security Groups
- EC2 Instances
- Bastion Host
- NAT Gateway

This practical demonstrates:
- Public subnet with internet access
- Private subnet without direct internet access
- Accessing private instance using Bastion Host
- Providing outbound internet to private subnet using NAT Gateway

---

# 🏗️ Architecture Overview

```
Internet
   |
Internet Gateway (IGW)
   |
Public Subnet (10.0.1.0/24)
   | 
   |-- Public EC2 (Bastion Host)
   |
Private Subnet (10.0.2.0/24)
   |
   |-- Private EC2
```

---

# Step 1: Create Custom VPC

### Navigate:
AWS Console → VPC → Create VPC

### Configuration:
- Name: `My-VPC`
- IPv4 CIDR block: `10.0.0.0/16`
- Tenancy: Default

### Explanation:
- `/16` gives **65,536 IP addresses**
- CIDR range allowed in VPC:
  - Minimum: `/28`
  - Maximum: `/16`

---

# Step 2: Create Subnets

## Public Subnet

- Name: `Public-Subnet`
- VPC: My-VPC
- Availability Zone: Any
- CIDR: `10.0.1.0/24`

### Explanation:
- `/24` gives 256 IP addresses

---

## Private Subnet

- Name: `Private-Subnet`
- VPC: My-VPC
- Availability Zone: Same or different
- CIDR: `10.0.2.0/24`

---

# Step 3: Create Internet Gateway (IGW)

### Navigate:
VPC → Internet Gateways → Create

- Name: `My-IGW`

After creation:
- Attach IGW to `My-VPC`

### Explanation:
Internet Gateway allows communication between VPC and Internet.

Without IGW → No internet access.

---

# Step 4: Create Public Route Table

### Navigate:
VPC → Route Tables → Create

- Name: `Public-RT`
- VPC: My-VPC

### Add Route:
- Destination: `0.0.0.0/0`
- Target: Internet Gateway

### Associate:
Associate this route table with:
- Public Subnet

### Explanation:
`0.0.0.0/0` means traffic from anywhere in the world.

Now Public Subnet has internet access.

---

# Step 5: Create Security Groups

## Public EC2 Security Group

Allow:
- SSH (22) → Anywhere (0.0.0.0/0)
- RDP (3389) → Anywhere
- HTTP (80) → Anywhere
- HTTPS (443) → Anywhere

---

## Private EC2 Security Group

Allow:
- SSH only from Public EC2 Security Group
- No public internet access

---

# Step 6: Launch EC2 Instances

## Public EC2 (Bastion Host)

- Subnet: Public Subnet
- Auto-assign Public IP: Enabled
- Security Group: Public SG

---

## Private EC2

- Subnet: Private Subnet
- Auto-assign Public IP: Disabled
- Security Group: Private SG

---

# Step 7: Test Internet Access

## Public EC2

Connect via SSH or RDP.

Test:
```
ping google.com
```

Internet works ✅

---

## Private EC2

Try:
```
sudo apt-get update
```

It will hang at 0% ❌

### Explanation:
Private subnet has no route to Internet Gateway.

This is expected behavior.

---

# Step 8: Bastion Host Concept

Public EC2 acts as:

```
Bastion Host (Jump Server)
```

Purpose:
- Secure access to private instances
- No direct internet exposure for private servers

Access flow:
```
Local Machine → Public EC2 → Private EC2
```

---

# Step 9: Create Private Route Table

Create:
- Name: `Private-RT`
- Associate with Private Subnet

Do NOT add Internet Gateway route.

At this stage:
- Private EC2 cannot access internet.

---

# Step 10: Create NAT Gateway

### Navigate:
VPC → NAT Gateways → Create

Configuration:
- Subnet: Public Subnet
- Allocate Elastic IP

Create NAT Gateway.

---

# Step 11: Update Private Route Table

Edit Private-RT.

Add route:
- Destination: `0.0.0.0/0`
- Target: NAT Gateway

Save.

---

# Step 12: Clean Up – Delete Resources in Correct Order

⚠️ Important:  
AWS will NOT allow you to delete a VPC directly if dependent resources exist.  
You must delete resources in the correct order.

Follow the steps below carefully.

---

## 1️⃣ Terminate EC2 Instances

Navigate:
EC2 → Instances

Select:
- Public EC2 (Bastion Host)
- Private EC2

Click:
Instance State → Terminate Instance

Wait until status shows:
terminated

Why?
You cannot delete subnets or security groups if instances are running.

---

## 2️⃣ Delete NAT Gateway

Navigate:
VPC → NAT Gateways

Select your NAT Gateway.

Click:
Delete NAT Gateway

⚠️ Very Important:
After NAT Gateway is deleted,
go to Elastic IPs and release it.

Navigate:
EC2 → Elastic IPs → Release

Why?
Elastic IPs are billable if not released.

---

## 3️⃣ Detach and Delete Internet Gateway

Navigate:
VPC → Internet Gateways

Select your IGW.

Click:
Actions → Detach from VPC

After detaching:
Click → Delete Internet Gateway

Why?
VPC cannot be deleted while IGW is attached.

---

## 4️⃣ Delete Route Tables (Custom Only)

Navigate:
VPC → Route Tables

Delete:
- Public Route Table
- Private Route Table

⚠️ Do NOT delete the Main route table (AWS default one).

Why?
Custom route tables must be removed before deleting subnets.

---

## 5️⃣ Delete Subnets

Navigate:
VPC → Subnets

Delete:
- Public Subnet
- Private Subnet

Why?
VPC cannot be deleted while subnets exist.

---

## 6️⃣ Delete Security Groups (Custom Only)

Navigate:
EC2 → Security Groups

Delete:
- Public Security Group
- Private Security Group

⚠️ Do NOT delete default security group.

---

## 7️⃣ Finally Delete VPC

Navigate:
VPC → Your VPCs

Select your custom VPC.

Click:
Actions → Delete VPC

Confirm deletion.

---

# ✅ Correct Deletion Order Summary

1. Terminate EC2 Instances
2. Delete NAT Gateway
3. Release Elastic IP
4. Detach & Delete Internet Gateway
5. Delete Custom Route Tables
6. Delete Subnets
7. Delete Custom Security Groups
8. Delete VPC

---

# 🔥 Why Order Matters?

AWS prevents deletion if dependencies exist.

For example:
- Cannot delete VPC if Subnets exist
- Cannot delete Subnet if Instance exists
- Cannot delete IGW if attached
- Cannot delete NAT if in use

Understanding deletion order is important in real-world cloud operations.

---

# 💡 Pro Tip

Before deleting, always check:

VPC → Resource Map

It visually shows what resources are attached.

This helps avoid errors.

---
# Final Architecture

Now:

| Resource | Internet Access |
|----------|----------------|
| Public EC2 | Yes (Direct via IGW) |
| Private EC2 | Yes (Outbound via NAT) |
| Internet → Private EC2 | No |

---

# Key Concepts Explained

## VPC
Isolated virtual network inside AWS.

## CIDR Block
Defines IP address range.

## Subnet
Smaller network inside VPC.

## Internet Gateway (IGW)
Allows internet communication.

## Route Table
Controls traffic routing.

## Security Group
Firewall for EC2.

## Bastion Host
Public server used to access private servers.

## NAT Gateway
Allows private subnet to access internet (outbound only).

---

# Interview Questions

1. Difference between IGW and NAT Gateway?
2. Why do we need Bastion Host?
3. What happens if we don't associate route table?
4. Can private subnet have public IP?
5. What is CIDR and why is it important?

---

# Conclusion

In this practical we learned:

- How to create custom VPC
- Public & Private Subnets
- Internet Gateway
- Route Tables
- Bastion Host
- NAT Gateway
- Secure architecture design

This is foundational knowledge for:
- AWS Cloud Engineer
- DevOps Engineer
- Solutions Architect

---

## Practice Recommendation

Repeat this lab 3–4 times.

Try breaking things:
- Remove route
- Remove security group rule
- Detach IGW

Understand troubleshooting.

That is how real cloud engineers learn.

---

# Author

Practice Project – AWS VPC Hands-On  

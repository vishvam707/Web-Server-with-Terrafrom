# Web Server on AWS with Terraform

This was one of my first Terraform projects. The goal was simple: build a working web server on AWS without clicking through the console. One `terraform apply` creates the network, the server and a running Apache web page, and one `terraform destroy` removes everything again.

## What it builds

```mermaid
flowchart LR
    internet(["Internet"]) --> igw["Internet Gateway"]
    subgraph vpc["VPC 10.0.0.0/16 · us-east-1"]
        igw --> rt["Route table<br/>0.0.0.0/0 and ::/0 to the gateway"]
        subgraph subnet["Subnet 10.0.1.0/24 · us-east-1a"]
            eni["Network interface<br/>private IP 10.0.1.50<br/>+ Elastic IP"]
            ec2["EC2 t3.micro · Ubuntu<br/>Apache web server"]
        end
        rt --> subnet
        sg["Security group<br/>in: 80, 443, 22"] -.- eni
    end
    eni --- ec2
```

In plain words:

- **VPC:** my own private network (`10.0.0.0/16`) instead of the default one.
- **Internet gateway and route table:** they send all outside traffic (IPv4 and IPv6) to the internet. That's what makes the subnet "public".
- **Subnet:** `10.0.1.0/24` in `us-east-1a`, where the server lives.
- **Security group:** lets in web traffic (HTTP 80, HTTPS 443) and SSH (22). All outbound traffic is allowed.
- **Network interface with a fixed private IP** (`10.0.1.50`), plus an **Elastic IP** on top of it, so the server keeps the same public address.
- **EC2 instance:** a `t3.micro` running Ubuntu. Its startup script (user data) waits for the network, installs Apache and writes a small test page.

One thing I had to learn along the way: the Elastic IP needs `depends_on = [aws_internet_gateway.gw]`. An Elastic IP only works once the VPC has an internet gateway, and Terraform can't work that out from the references alone.

## Files

| File | What it's for |
| --- | --- |
| `main.tf` | All the infrastructure: provider, network, security group, Elastic IP, EC2 instance, and the `public_ip` output |
| `.terraform.lock.hcl` | Pins the AWS provider version (5.100.0), so every `terraform init` uses the same one |
| `.gitignore` | Keeps state files, variable files and the local `.terraform/` folder out of Git |

## Run it yourself

**You'll need:**

- Terraform 1.x (I used 1.14)
- An AWS account, with credentials set up through `aws configure`. Terraform reads them from there, so they never go into the code.
- An EC2 key pair called `main-key` in `us-east-1`, or change `key_name` in `main.tf` to one you have

**Then:**

```bash
terraform init      # downloads the AWS provider
terraform plan      # shows what will be created
terraform apply     # builds it (type "yes" to confirm)
```

When it's done, Terraform prints the server's `public_ip`. Give it a minute or two to install Apache, then open `http://<public_ip>` in your browser. You should see:

> My Web Server created via Terraform

To log in to the server:

```bash
ssh -i main-key.pem ubuntu@<public_ip>
```

## Clean up

```bash
terraform destroy
```

Don't skip this. The instance and the Elastic IP cost money for as long as they exist.

## What I'd improve next

- **Lock down SSH:** port 22 is open to the whole internet right now. It should only allow my own IP.
- **Use variables:** move the region, instance type, key name and AMI into `variables.tf` instead of hard-coding them.
- **Find the AMI automatically:** look up the latest Ubuntu image with a `data "aws_ami"` block, because hard-coded AMI IDs go out of date.
- **Remote state:** keep the state file in an S3 bucket with locking instead of on my laptop.
- **CI checks:** run `terraform fmt` and `terraform validate` with GitHub Actions on every push.

## Related

A bigger project that builds on these basics: [ownCloud on AWS](https://github.com/vishvam707/Owncloud-AWS). It's a high-availability setup across two Availability Zones, with a load balancer, Auto Scaling, RDS Multi-AZ and EFS, built with OpenTofu and Ansible.

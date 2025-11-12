# How to Use This VPC Module from GitHub

This guide explains how to use the VPC Terraform module from the GitHub repository `https://github.com/cham207388/tf-vpc` in your Terraform configurations.

## Quick Start

### 1. Basic Usage

Create a new Terraform configuration file (e.g., `main.tf`) and reference the module:

```hcl
module "vpc" {
  source = "git::https://github.com/cham207388/tf-vpc.git"
}
```

### 2. Initialize Terraform

Run the following command to download the module:

```bash
terraform init
```

This will download the module from GitHub and prepare your workspace.

### 3. Plan and Apply

```bash
terraform plan
terraform apply
```

## Module Source Options

### Option 1: Latest from Main Branch (Default)

```hcl
module "vpc" {
  source = "git::https://github.com/cham207388/tf-vpc.git"
}
```

### Option 2: Specific Branch

```hcl
module "vpc" {
  source = "git::https://github.com/cham207388/tf-vpc.git?ref=main"
}
```

### Option 3: Specific Tag/Version

```hcl
module "vpc" {
  source = "git::https://github.com/cham207388/tf-vpc.git?ref=v1.0.0"
}
```

### Option 4: Specific Commit SHA

```hcl
module "vpc" {
  source = "git::https://github.com/cham207388/tf-vpc.git?ref=abc123def456789"
}
```

### Option 5: SSH (for private repos or SSH preference)

```hcl
module "vpc" {
  source = "git::ssh://git@github.com/cham207388/tf-vpc.git"
}
```

## Complete Example Configuration

Here's a complete example showing how to use the module with custom configuration:

```hcl
# provider.tf
terraform {
  required_version = ">= 1.0"
  
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

# main.tf
module "vpc" {
  source = "git::https://github.com/cham207388/tf-vpc.git"
  
  # Optional: Override default CIDR block
  cidr_block = "10.0.0.0/16"
  
  # Optional: Customize tags
  vpc_tags = {
    Name        = "MyProductionVPC"
    Environment = "production"
    Project     = "my-project"
    ManagedBy   = "terraform"
  }
  
  igw_tags = {
    Name = "MyProductionIGW"
  }
  
  public_subnet_1a_tags = {
    Name = "MyPublicSubnet-1A"
  }
  
  public_subnet_1b_tags = {
    Name = "MyPublicSubnet-1B"
  }
  
  private_subnet_1a_tags = {
    Name = "MyPrivateSubnet-1A"
  }
  
  private_subnet_1b_tags = {
    Name = "MyPrivateSubnet-1B"
  }
  
  private_route_table_tags = {
    Name = "MyPrivateRouteTable"
  }
}

# outputs.tf
output "vpc_id" {
  description = "The ID of the created VPC"
  value       = module.vpc.vpc_id
}

output "public_subnet_ids" {
  description = "List of public subnet IDs"
  value       = module.vpc.public_subnet_ids
}

output "private_subnet_ids" {
  description = "List of private subnet IDs"
  value       = module.vpc.private_subnet_ids
}
```

## Available Input Variables

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `cidr_block` | `string` | `"10.0.0.0/16"` | The CIDR block for the VPC |
| `vpc_tags` | `map(any)` | `{ Name = "SAA-VPC" }` | Tags to apply to the VPC |
| `igw_tags` | `map(any)` | `{ Name = "SAA-IGW" }` | Tags to apply to the Internet Gateway |
| `public_subnet_1a_tags` | `map(any)` | `{ Name = "SAA-Public-1A" }` | Tags for public subnet in us-east-1a |
| `public_subnet_1b_tags` | `map(any)` | `{ Name = "SAA-Public-1B" }` | Tags for public subnet in us-east-1b |
| `private_subnet_1a_tags` | `map(any)` | `{ Name = "SAA-Private-1A" }` | Tags for private subnet in us-east-1a |
| `private_subnet_1b_tags` | `map(any)` | `{ Name = "SAA-Private-1B" }` | Tags for private subnet in us-east-1b |
| `private_route_table_tags` | `map(any)` | `{ Name = "SAA-Private-RT" }` | Tags for the private route table |

## Available Outputs

| Output | Description |
|--------|-------------|
| `vpc_id` | The ID of the VPC |
| `internet_gateway_id` | The ID of the Internet Gateway |
| `public_subnet_1a_id` | The ID of the public subnet in us-east-1a |
| `public_subnet_1b_id` | The ID of the public subnet in us-east-1b |
| `private_subnet_1a_id` | The ID of the private subnet in us-east-1a |
| `private_subnet_1b_id` | The ID of the private subnet in us-east-1b |
| `private_route_table_id` | The ID of the private route table |
| `availability_zones` | List of availability zones used |

## Using Module Outputs with Other Resources

### Example: Create a Security Group

```hcl
resource "aws_security_group" "web" {
  name        = "web-sg"
  description = "Security group for web servers"
  vpc_id      = module.vpc.vpc_id

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

### Example: Launch EC2 Instance in Public Subnet

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"  # Replace with your AMI
  instance_type = "t2.micro"
  subnet_id     = module.vpc.public_subnet_1a_id
  
  vpc_security_group_ids = [aws_security_group.web.id]
  
  tags = {
    Name = "WebServer"
  }
}
```

## Important Notes

### 1. Hardcoded Values

The module currently has hardcoded values for:
- **Subnet CIDRs**: `10.0.1.0/24`, `10.0.2.0/24` (public), `10.0.3.0/24`, `10.0.4.0/24` (private)
- **Availability Zones**: `us-east-1a` and `us-east-1b`

If you need different CIDR blocks or availability zones, you'll need to:
- Fork the repository and modify the module
- Or create a local copy of the module

### 2. Region Considerations

The availability zones are hardcoded to `us-east-1a` and `us-east-1b`. If you're deploying to a different region:
- The availability zone names will be different (e.g., `us-west-2a`, `us-west-2b`)
- You may need to modify the module or use a fork

### 3. Authentication

For **public repositories**: No authentication needed.

For **private repositories**: Configure Git credentials:
- Use SSH: `git::ssh://git@github.com/cham207388/tf-vpc.git`
- Or configure HTTPS credentials in your Git config

### 4. Terraform Init

When using a Git source, Terraform will:
1. Clone the repository to `.terraform/modules/` directory
2. Cache it for future use
3. Update it when you run `terraform init -upgrade`

## Troubleshooting

### Module Not Found

If you get an error like "Module not found":
1. Ensure you have internet access
2. Check the repository URL is correct
3. Verify the repository is public (or you have access)
4. Try running `terraform init -upgrade`

### Authentication Issues

If you get authentication errors:
1. For private repos, use SSH: `git::ssh://git@github.com/...`
2. Configure Git credentials: `git config --global credential.helper store`
3. Or use a personal access token

### Version Pinning

For production use, always pin to a specific version:
```hcl
module "vpc" {
  source = "git::https://github.com/cham207388/tf-vpc.git?ref=v1.0.0"
}
```

This ensures your infrastructure doesn't break if the module changes.

## Resources Created by This Module

- 1 VPC with DNS support enabled
- 1 Internet Gateway attached to the VPC
- 2 Public Subnets (us-east-1a, us-east-1b) with auto-assign public IP
- 2 Private Subnets (us-east-1a, us-east-1b)
- 1 Private Route Table
- 2 Route Table Associations (for private subnets)
- 1 Route (default route to Internet Gateway for public subnets)

## Next Steps

1. Review the example configuration in `example-usage.tf`
2. Customize the tags and CIDR block for your needs
3. Run `terraform init` to download the module
4. Run `terraform plan` to preview changes
5. Run `terraform apply` to create the infrastructure

## Additional Resources

- [Terraform Module Sources Documentation](https://www.terraform.io/docs/language/modules/sources.html)
- [AWS VPC Documentation](https://docs.aws.amazon.com/vpc/)
- [Terraform AWS Provider Documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)


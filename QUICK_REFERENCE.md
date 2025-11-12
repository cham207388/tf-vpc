# Quick Reference: Using the VPC Module

## Basic Syntax

```hcl
module "vpc" {
  source = "git::https://github.com/cham207388/tf-vpc.git"
}
```

## Initialize Terraform

```bash
terraform init
```

## Common Usage Patterns

### 1. Basic Usage (Default Values)
```hcl
module "vpc" {
  source = "git::https://github.com/cham207388/tf-vpc.git"
}
```

### 2. With Custom Tags
```hcl
module "vpc" {
  source = "git::https://github.com/cham207388/tf-vpc.git"
  
  vpc_tags = {
    Name = "MyVPC"
    Environment = "production"
  }
}
```

### 3. Pin to Specific Version/Tag
```hcl
module "vpc" {
  source = "git::https://github.com/cham207388/tf-vpc.git?ref=v1.0.0"
}
```

### 4. Pin to Specific Commit
```hcl
module "vpc" {
  source = "git::https://github.com/cham207388/tf-vpc.git?ref=abc123def"
}
```

### 5. Use SSH (Private Repos)
```hcl
module "vpc" {
  source = "git::ssh://git@github.com/cham207388/tf-vpc.git"
}
```

## Available Outputs

Access module outputs using: `module.vpc.<output_name>`

- `module.vpc.vpc_id` - VPC ID
- `module.vpc.internet_gateway_id` - Internet Gateway ID
- `module.vpc.public_subnet_1a_id` - Public subnet in us-east-1a
- `module.vpc.public_subnet_1b_id` - Public subnet in us-east-1b
- `module.vpc.private_subnet_1a_id` - Private subnet in us-east-1a
- `module.vpc.private_subnet_1b_id` - Private subnet in us-east-1b
- `module.vpc.private_route_table_id` - Private route table ID
- `module.vpc.availability_zones` - List of AZs used

## Example: Using Outputs

```hcl
# Create security group in the VPC
resource "aws_security_group" "web" {
  vpc_id = module.vpc.vpc_id
  # ... other configuration
}

# Launch instance in public subnet
resource "aws_instance" "web" {
  subnet_id = module.vpc.public_subnet_1a_id
  # ... other configuration
}
```

## Commands

```bash
# Initialize (downloads module)
terraform init

# Preview changes
terraform plan

# Apply changes
terraform apply

# Destroy infrastructure
terraform destroy
```


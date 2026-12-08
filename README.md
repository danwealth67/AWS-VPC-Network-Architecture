# AWS VPC Network Architecture – SwiftHaul

## Project Overview

This project demonstrates the design and implementation of a secure AWS Virtual Private Cloud (VPC) for a logistics application.

The objective is to establish network isolation, controlled internet connectivity, and separate network environments for application and database resources.

## Architecture

The VPC uses the CIDR block:

`10.0.0.0/16`

The network design includes:

- Public subnets for internet-facing resources.
- Private application subnets.
- Isolated database subnets.
- Internet Gateway (IGW).
- NAT Gateway for outbound internet connectivity from private resources.
- Public and private route tables.
- Route table associations.

## Network Components

| Component | Purpose |
|---|---|
| VPC | Isolated AWS network |
| Public Subnets | Host internet-facing resources |
| Private App Subnets | Host application resources |
| Database Subnets | Isolate database resources |
| Internet Gateway | Internet connectivity for public resources |
| NAT Gateway | Outbound internet access for private resources |
| Route Tables | Control network traffic routing |

## Practical AWS CLI

The following commands demonstrate how to inspect VPC resources.

### 1. Configure AWS CLI

```bash
aws configure

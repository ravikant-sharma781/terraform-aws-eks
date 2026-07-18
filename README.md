# terraform-aws-eks

Provision a **production-style Amazon EKS cluster** — VPC, subnets, NAT, managed
node groups, and core add-ons — with a handful of Terraform variables.

Built on the battle-tested [`terraform-aws-modules`](https://github.com/terraform-aws-modules)
for VPC and EKS, with sane, cost-aware defaults.

## What it creates

- **VPC** across 3 AZs — 3 public + 3 private subnets, with correct
  `kubernetes.io/role/*` tags for load balancer discovery.
- **Cost-aware NAT** — single NAT gateway in non-prod, one-per-AZ in prod.
- **EKS cluster** (configurable Kubernetes version) with public API endpoint.
- **Managed node group** — On-Demand or **Spot** (toggle `use_spot`) with
  autoscaling min/desired/max.
- **Core add-ons** — CoreDNS, kube-proxy, VPC CNI, EBS CSI driver.

## Prerequisites

- Terraform >= 1.5
- AWS credentials with permissions to create VPC/EKS/IAM resources
- `kubectl` and `aws` CLI

## Usage

```bash
cp terraform.tfvars.example terraform.tfvars   # edit to taste

terraform init
terraform plan
terraform apply

# Point kubectl at the new cluster (command is also a terraform output):
aws eks update-kubeconfig --region ap-south-1 --name demo-eks
kubectl get nodes
```

## Key variables

| Variable | Default | Description |
|----------|---------|-------------|
| `region` | `ap-south-1` | AWS region |
| `environment` | `dev` | Drives NAT HA behaviour |
| `cluster_name` | `demo-eks` | Cluster name |
| `cluster_version` | `1.29` | Kubernetes version |
| `node_instance_types` | `["t3.medium"]` | Worker instance types |
| `node_desired_size` / `min` / `max` | `2 / 1 / 4` | Node group scaling |
| `use_spot` | `false` | Run workers on Spot to cut cost |

See [`variables.tf`](variables.tf) for the full list.

## Cost note

Non-prod defaults use a **single NAT gateway** and support **Spot** workers to
keep the bill low. For production, set `environment = "prod"` for NAT HA and use
On-Demand (or a Spot/On-Demand mix) for critical workloads.

> ⚠️ This provisions billable AWS resources. Run `terraform destroy` when done.

## License

MIT — see [LICENSE](LICENSE).

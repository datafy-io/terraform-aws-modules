# IAM role for Datafy controller on EKS

It creates the IRSA trust relationship for the specified Kubernetes service account.
The module resolves the OIDC provider from `cluster_name`.

## Usage

```hcl
module "irsa" {
  source  = "datafy-io/modules/aws//modules/iam-role-for-datafy-controller-eks"
  version = "~> 1.0"

  cluster_name                = "my-eks-cluster"
  datafy_controller_namespace = "datafy-agent"

  # Optional (default shown):
  # datafy_controller_service_account_name = "datafy-controller-sa"
}
```

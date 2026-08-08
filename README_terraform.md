# Terraform Projects

A collection of hands-on Terraform projects built while learning Terraform and Infrastructure as Code on AWS. Each project lives in its own folder and repository, covering a different area of the AWS + Terraform ecosystem.

## Projects

### [terraform-project-1](https://github.com/mdahamshi/terraform-project-1)
**AWS IAM Users & Roles** — Manages AWS IAM users, login profiles, and role-based access control using Terraform. User definitions live in a YAML file (`users.yaml`) and Terraform dynamically creates IAM users, assigns roles, and configures assume-role policies via `for_each` and `yamldecode()`.

### [terraform-project-3](https://github.com/mdahamshi/terraform-project-3)
**Terraform Import & Lambda Function URL** — Focuses on resource imports, state management, and deploying a public AWS Lambda function with a function URL endpoint. Uses Terraform `import` blocks to adopt existing resources and `plan -generate-config-out` to scaffold configurations.

### [terraform-project-4](https://github.com/mdahamshi/terraform-project-4)
**AWS RDS Module** — A reusable Terraform module that automates the deployment of an Amazon RDS instance with a strong focus on security, modularity, and reusability. Features comprehensive input validation, network postconditions, custom VPC isolation, and non-publicly-accessible instances.

### [terraform-project-5](https://github.com/mdahamshi/terraform-project-5)
**Enabling OIDC for AWS Authentication from Terraform Cloud** — Enables OpenID Connect (OIDC) so Terraform Cloud can authenticate to AWS without long-lived IAM access keys. Creates a web-identity provider and an IAM role with a scoped trust relationship, imported into Terraform and managed as code.

### [terraform-example-terraform-cloud](https://github.com/mdahamshi/terraform-example-terraform-cloud)
**Terraform Cloud Example** — Uses Terraform Cloud as the remote backend with a VCS-driven workspace. Provisions an S3 bucket and VPC networking using a module from the private module registry (`networking-tf-course`), demonstrating `moved` blocks for refactoring existing state.



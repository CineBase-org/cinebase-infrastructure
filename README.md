# CineBase Infrastructure

Infrastructure as Code for **CineBase**, a movie discovery and catalog platform. This repository provisions and configures the application's AWS infrastructure with Terraform, including networking, frontend delivery, backend hosting, CI/CD permissions, database, storage, monitoring, scheduled movie imports, Stripe configuration, and restricted data-analyst access.

**Infrastructure release:** [`v1.1.0`](https://github.com/CineBase-org/cinebase-infrastructure/tree/v1.1.0) (Git tag)  
**Frontend:** https://cinebase.fun  
**Backend API:** https://api.cinebase.fun  
**Backend repository:** https://github.com/CineBase-org/cinebase-backend  
**Infrastructure region:** `eu-central-1` (Frankfurt), with CloudFront-related AWS resources also in `us-east-1`.

> **Scope:** This is a team/portfolio project designed with cost-conscious infrastructure choices. It should not be treated as a production hardening reference without reviewing security, recovery, capacity, and availability requirements.

## Architecture

```mermaid
flowchart TB
    User[Users / Browsers]
    Analyst[Data analyst]
    CF["Amazon CloudFront<br/>HTTPS + OAC"]
    ALB["Application Load Balancer<br/>HTTPS"]
    Frontend[(Private S3: Frontend assets)]
    Avatars[(Private S3: User avatars)]
    ECS["Amazon ECS on EC2<br/>Django backend"]
    EC2["SSM-managed ECS EC2 instance"]
    RDS[(Amazon RDS PostgreSQL: Private subnets)]
    SSM["AWS Systems Manager<br/>Parameter Store"]
    Session["AWS Systems Manager<br/>Session Manager"]
    AnalystIAM["Restricted IAM user<br/>cinebase-analyst"]
    ECR[Amazon ECR]
    GHA["GitHub Actions<br/>OIDC authentication"]
    Scheduler["EventBridge Scheduler<br/>Every 30 days"]
    Import["ECS one-off task<br/>Movie import"]
    TMDB[TMDB API]
    Stripe[Stripe API]
    CW[CloudWatch / SNS]

    User -->|cinebase.fun| CF
    User -->|api.cinebase.fun| ALB
    CF --> Frontend
    CF -->|/avatars/*| Avatars
    ALB --> ECS
    ECS --> RDS
    ECS -->|IAM Task Role| Avatars
    ECS -. secrets and payment config .-> SSM
    ECS -->|payment integration| Stripe
    GHA -->|build + push| ECR
    GHA -->|deploy| ECS
    ECR --> ECS
    Scheduler --> Import
    Import --> RDS
    Import --> TMDB
    Analyst -->|AWS CLI credentials| AnalystIAM
    AnalystIAM -->|authorized session| Session
    Session -->|port forwarding| EC2
    EC2 -->|TCP 5432| RDS
    ECS -. metrics + logs .-> CW
    ALB -. metrics .-> CW
    RDS -. metrics .-> CW
    CF -. metrics .-> CW
```

Cloudflare manages DNS records for the application domains. ACM provides TLS certificates: the CloudFront certificate is in `us-east-1`, while the backend ALB certificate is in `eu-central-1`. The analyst's path reaches the private database via an SSM-managed ECS EC2 instance; RDS is not exposed to the public internet.

## Technology stack

| Area | Technology / implementation |
| --- | --- |
| Infrastructure as Code | Terraform; AWS provider `6.66.0`, Cloudflare provider `5.27.0`, Archive provider `2.8.1` |
| Compute | Amazon ECS with EC2 Capacity Provider, Auto Scaling Group, ECS-optimized Amazon Linux 2023 |
| Containers | Docker images in Amazon ECR; ECS `bridge` network mode |
| Frontend | Amazon S3, Amazon CloudFront, Origin Access Control (OAC) |
| Backend routing | Application Load Balancer, HTTPS, blue/green target groups |
| Database | Amazon RDS for PostgreSQL, private subnets |
| Identity and secrets | IAM roles/users, GitHub OIDC, AWS Systems Manager Parameter Store (`SecureString`) |
| CI/CD | GitHub Actions in application repositories; ECR and ECS integration |
| Deployment verification | ECS blue/green lifecycle hook with AWS Lambda smoke tests |
| Monitoring | Amazon CloudWatch dashboards and alarms, Amazon SNS email notifications |
| Automation | Amazon EventBridge Scheduler and one-off ECS tasks |
| Payments configuration | Stripe credentials, price ID, checkout redirect URLs, and portal return URL delivered to ECS through SSM |
| Analyst access | Scoped IAM user, AWS Systems Manager Session Manager port forwarding, PostgreSQL read-only grants |
| DNS and certificates | Cloudflare DNS, AWS Certificate Manager |

## Infrastructure components

### Networking and compute

- VPC with public and private subnets in `eu-central-1`, with subnet definitions supplied through Terraform variables.
- Internet Gateway and routing for public subnets; no NAT Gateway in the current cost-optimized architecture.
- ECS on EC2, using an Auto Scaling Group and ECS Capacity Provider with managed scaling and draining.
- ECS container instances run in public subnets; RDS remains private.
- Security Groups restrict backend traffic from the ALB to ECS and PostgreSQL traffic from ECS EC2 to RDS.
- EC2 Instance Profile includes ECS permissions and `AmazonSSMManagedInstanceCore` for Session Manager access without SSH.

### Backend and deployment strategy

- Django runs in an ECS Service with two desired tasks.
- An ALB uses separate blue and green target groups; the ECS Service uses the `BLUE_GREEN` deployment strategy.
- Before production traffic shifts, an ECS lifecycle hook invokes a Lambda smoke-test function.
- Smoke tests use the `X-Smoke-Test: true` header to reach the test deployment and check read-only API endpoints, including health, movies, genres, comments, and image configuration.
- Application deployment is driven by GitHub Actions, which builds and publishes an image to ECR, registers a new ECS Task Definition revision, runs database migrations, and updates the ECS Service.
- Terraform intentionally uses `ignore_changes = [task_definition]` for the ECS Service so CI/CD can manage application revisions independently. **A Terraform apply that registers a new Task Definition does not itself deploy that revision to the running service.**

### Frontend and avatar storage

- The frontend uses a private S3 bucket delivered through CloudFront.
- A second private S3 bucket stores user avatars under the `avatars/` object prefix.
- CloudFront uses OAC to read both buckets. The `/avatars/*` cache behavior routes to the avatar bucket with the AWS managed `CachingDisabled` policy; the frontend uses `CachingOptimized`.
- The backend accesses avatar objects using its ECS Task Role, with permissions scoped to `avatars/*`.
- Images are served through `https://cinebase.fun/avatars/...` rather than direct public S3 access.

### Database

- RDS PostgreSQL uses private subnets and an encrypted `gp3` volume.
- The current Terraform configuration uses `db.t4g.micro`, 20 GiB of allocated storage, a 7-day backup retention period, and single-AZ deployment.
- The database is not publicly accessible. Administrators and the authorized data analyst can use an SSM port-forwarding session via an existing ECS EC2 instance.
- The data analyst has a separate PostgreSQL login (`cinebase_analyst`) with tested read-only grants on selected tables, rather than access through the application database administrator account.

### Stripe payment configuration (v1.1.0)

Six additional parameters are created under `/cinebase/prod/stripe/` in AWS Systems Manager Parameter Store. The ECS Task Definition references them through its `secrets` array, with the ECS **Task Execution Role** granted `ssm:GetParameters` on the corresponding parameter ARNs.

| ECS environment variable | SSM parameter name |
| --- | --- |
| `STRIPE_SECRET_KEY` | `/cinebase/prod/stripe/secret_key` |
| `STRIPE_WEBHOOK_SECRET` | `/cinebase/prod/stripe/webhook_secret` |
| `STRIPE_PRICE_ID` | `/cinebase/prod/stripe/price_id` |
| `STRIPE_SUCCESS_URL` | `/cinebase/prod/stripe/success_url` |
| `STRIPE_CANCEL_URL` | `/cinebase/prod/stripe/cancel_url` |
| `STRIPE_PORTAL_RETURN_URL` | `/cinebase/prod/stripe/portal_return_url` |

The URL values are generated from `domain_name` in the SSM module:

```text
https://cinebase.fun/payment/success
https://cinebase.fun/payment/cancel
https://cinebase.fun/profile
```

These are application redirect destinations supplied by the backend team, **not** separate CloudFront/ALB routing rules. All six parameters currently use `SecureString`; the URL values and Stripe Price ID are configuration values rather than confidential credentials.

Sensitive Terraform inputs (`stripe_secret_key`, `stripe_webhook_secret`, and `stripe_price_id`) use `sensitive = true` and `ephemeral = true`, and SSM resources use write-only `value_wo` attributes. This design avoids persisting these supplied plaintext values in Terraform state. Secrets must never be committed to the repository.

**Deployment note:** after updating Task Definition secrets with Terraform, the backend CI/CD pipeline must deploy a new Task Definition revision to the ECS Service. Verify that the pipeline starts from the updated Task Definition and preserves all required `secrets` entries.

### Data analyst access (v1.1.0)

The [`modules/analists/`](modules/analists/) module creates an IAM user named `cinebase-analyst` and attaches an inline IAM policy for Session Manager access. The directory is named **`analists`** in this repository (not `analysts`).

The policy permits:

- `ssm:StartSession` on EC2 instances with the tag `Name = cinebase-ecs-ec2` in the configured AWS account and region.
- Use of the AWS-managed `AWS-StartPortForwardingSessionToRemoteHost` session document; `ssm:SessionDocumentAccessCheck` is used when authorizing instance access.
- `ssmmessages:OpenDataChannel`, `ssm:ResumeSession`, and `ssm:TerminateSession` on sessions belonging to the IAM user.

An attempt to open a standard SSM shell session was denied during testing. The end-to-end SSM tunnel and PostgreSQL connection were also tested using the analyst identity.

**PostgreSQL permissions** were granted manually in the database and are **not managed by Terraform**. The account `cinebase_analyst` can read these nine tables:

| Analytics tables | Movie-related tables |
| --- | --- |
| `analytics_event` | `movie_movie` |
| `analytics_session` | `movie_genre` |
| `analytics_visitor` | `movie_movie_genres` |
| — | `movie_rating` |
| — | `movie_watchlist` |
| — | `movie_comment` |

For `public.user_user`, the role has column-level `SELECT` only on `id`, `date_joined`, and `is_active`—not on `email`, `password`, or the other user columns. Unauthorized reads were tested and denied. The account is not intended for application writes or administrative tasks.

**Security boundary:** the remote-host port-forwarding document accepts a host and port supplied by the caller. The IAM policy restricts the session document and EC2 instances, but does **not** independently restrict the remote destination to the RDS endpoint. PostgreSQL permissions remain an essential second layer of authorization. If stricter network isolation is required, use a dedicated tunnel host/network policy.

AWS CLI Access Keys for this analyst IAM user are created and distributed **outside Terraform**; PostgreSQL credentials are separate and must also be delivered securely. Neither set of credentials belongs in Git or Terraform variables.

### Monitoring and alerts

Three CloudWatch dashboards cover the backend, database, and frontend. Terraform also configures CloudWatch alarms for ECS CPU/memory and task count, RDS CPU and free space, ALB/backend 5xx rates, and CloudFront 5xx rate. Alarm notifications are sent to SNS email subscriptions.

### Scheduled movie import

EventBridge Scheduler invokes a separate one-off ECS task every 30 days using the existing ECS Capacity Provider. It overrides the container command with:

```bash
python manage.py import_movies --source new
```

The configured Scheduler target is explicitly pinned to **ECS Task Definition revision `14`**. It does **not** automatically track the latest revision published by GitHub Actions, including revisions introduced for Stripe. This is intentional for the current import workload; review compatibility whenever Django's import logic or database schema changes. The Scheduler's IAM `ecs:RunTask` permission is pinned to the same revision.

The import was tested through a one-time Scheduler invocation. Operational verification should check the ECS task's container exit code and CloudWatch logs, not merely that `RunTask` succeeded.

## Repository structure

```text
.
├── main.tf                     # Root module wiring
├── provider.tf                 # Providers and remote state backend
├── variables.tf                # Root input variables
├── outputs.tf                  # Root outputs
├── modules/
│   ├── acm/                    # TLS certificates
│   ├── analists/               # Restricted analyst IAM user and SSM permissions
│   ├── backend/                # ECS, EC2, IAM, S3 avatars, Scheduler
│   │   └── scheduler.tf
│   ├── cloudflare/             # DNS records
│   ├── cloudwatch/             # Dashboards, alarms, SNS
│   ├── database/               # Private RDS PostgreSQL
│   ├── ecr/                    # Container registry and deploy IAM role
│   ├── frontend/               # CloudFront, frontend S3, OAC, frontend IAM
│   ├── github-oidc/            # GitHub OIDC provider
│   ├── lambda/                 # Blue/green smoke-test Lambda
│   ├── loadbalancer/           # ALB, listeners, blue/green target groups
│   ├── network/                # VPC, subnets, routes, Internet Gateway
│   └── ssm/                    # Application secrets and Stripe parameters
└── .gitignore
```

The application CI/CD workflows live in the respective application repositories, not in this Terraform repository. PostgreSQL user creation and table/column grants were performed outside Terraform.

## Prerequisites

- Terraform CLI **1.11 or newer** (for ephemeral input variables and write-only SSM attributes), compatible with the pinned providers.
- AWS credentials with the permissions required to manage the resources defined here.
- Access to the existing S3 Terraform state bucket and lock objects.
- A Cloudflare API token with permissions to manage DNS records in the target zone.
- Configuration values for the required Terraform variables, including networking, domains, GitHub repositories, AWS region, AMI SSM parameter, and instance type.
- Secure access to the PostgreSQL password, Django secret key, TMDB API key, Stripe secret key, Stripe webhook secret, and Stripe Price ID.

Terraform remote state is configured in `provider.tf` using an S3 backend and `use_lockfile = true`. The backend bucket must already exist before `terraform init`; this repository does not bootstrap it.

The Cloudflare provider reads its authentication token from the environment (for example, `CLOUDFLARE_API_TOKEN`). The root Terraform variables `db_password`, `django_secret_key`, `tmdb_api_key`, `stripe_secret_key`, `stripe_webhook_secret`, and `stripe_price_id` are declared sensitive and ephemeral. **Do not commit secret values, `.tfvars` files, Terraform state, saved plans, or AWS credentials.**

## Terraform workflow

Run these commands from the repository root, after configuring AWS/Cloudflare authentication and supplying the required variables securely:

```bash
terraform init
terraform fmt -check -recursive
terraform validate
terraform plan -out=tfplan
terraform apply tfplan
terraform output
```

Review the entire plan before applying it. Terraform can change network access, IAM permissions, ECS resources, and persistent storage. Provider-managed AMI parameters may cause an EC2 Launch Template version update even when the relevant HCL has not changed.

**Important:** `terraform destroy` is destructive. The current configuration includes `force_destroy = true` on S3 content buckets, `skip_final_snapshot = true` for RDS, and ECR deletion settings intended for a disposable project environment. Do not reuse these defaults for production data.

## Operational checks

### Frontend and backend

```bash
curl -I https://cinebase.fun
curl https://api.cinebase.fun/health/
```

For backend deployments, inspect the ECS Service's deployment status, ALB target-group health, Lambda lifecycle-hook logs, and CloudWatch alarms. A successful Terraform apply is not a substitute for a successful application deployment. After updating Stripe parameters, verify that the running Task Definition revision contains the six `STRIPE_*` entries (only their `valueFrom` ARNs should be visible, not the secret values).

### ECS and Scheduler

Check the ECS cluster `cinebase-cluster` for running backend service tasks and stopped one-off import tasks. The scheduled import is configured as `cinebase-scheduler` in EventBridge Scheduler (`eu-central-1`) with `rate(30 days)`.

A stopped one-off task is expected after the import finishes; check that the container exited successfully and review its CloudWatch log stream. Avoid running additional import tasks during resource-intensive blue/green deployments if EC2 capacity is limited.

### Private PostgreSQL access through SSM

An authorized operator or analyst uses **AWS CLI** and the **Session Manager Plugin**, plus a PostgreSQL client (`psql` or DBeaver). These tools are available on macOS and Windows. On Windows, run the AWS CLI command in **PowerShell**; on macOS, use Terminal.

The analyst configures a dedicated profile with securely supplied IAM credentials:

```bash
aws configure --profile cinebase-analyst
aws sts get-caller-identity --profile cinebase-analyst
```

The expected identity is an ARN ending in `user/cinebase-analyst`. The analyst IAM policy does not grant EC2 instance discovery, so an administrator must provide a **current** SSM-managed ECS EC2 Instance ID (which may change after Auto Scaling replacements) and the private RDS hostname.

Open the port-forwarding session and leave the terminal open while using the database:

```bash
aws ssm start-session \
  --profile cinebase-analyst \
  --region eu-central-1 \
  --target INSTANCE_ID_HERE \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["RDS_ENDPOINT_HERE"],"portNumber":["5432"],"localPortNumber":["15433"]}'
```

The above multiline form is for **macOS Terminal**. In **Windows PowerShell**, use a single line with AWS CLI shorthand parameters (replace `INSTANCE_ID_HERE` and `RDS_ENDPOINT_HERE`):

```powershell
aws ssm start-session --profile cinebase-analyst --region eu-central-1 --target INSTANCE_ID_HERE --document-name AWS-StartPortForwardingSessionToRemoteHost --parameters host="RDS_ENDPOINT_HERE",portNumber="5432",localPortNumber="15433"
```

Then use a second terminal and the separately supplied PostgreSQL password:

```bash
psql "host=127.0.0.1 port=15433 dbname=cinebase_db user=cinebase_analyst sslmode=require"
```

For DBeaver, connect using host `127.0.0.1`, port `15433`, database `cinebase_db`, user `cinebase_analyst`, and SSL mode `require`. The SSM tunnel must remain running. AWS authentication, tunnel authorization, and PostgreSQL privileges are separate layers. Do not share the database administrator password with the analyst.

## Security and design decisions

- **No long-lived AWS keys in GitHub Actions:** deployments authenticate using GitHub OIDC and dedicated IAM roles.
- **Private storage:** frontend and avatar S3 buckets block public access; CloudFront OAC reads permitted objects.
- **Private database:** RDS has no public endpoint exposure; PostgreSQL traffic is restricted by Security Groups.
- **Separated application roles:** EC2 instance, ECS execution, Django task, CI/CD, ECS infrastructure, Scheduler, and Lambda roles have different responsibilities.
- **Sensitive configuration:** Django/PostgreSQL/TMDB/Stripe parameters are stored as SSM `SecureString` and referenced by ECS Task Definition ARNs; write-only attributes reduce exposure in Terraform state.
- **Analyst least privilege:** the dedicated IAM user can open an SSM port-forwarding session through tagged EC2 instances; the separate PostgreSQL user has selected table read rights and column-restricted access to `user_user`.
- **Cost-conscious hosting:** ECS on EC2 and a single-AZ RDS deployment reduce recurring costs, with trade-offs in capacity and availability.
- **Controlled deployments:** ALB health checks, blue/green deployment, and smoke tests provide checks before shifting production traffic.

## Known limitations and follow-up work

- The analyst's IAM user is managed by Terraform, but the analyst PostgreSQL role and its `GRANT` statements were created manually. Database access grants should be reviewed when schemas or analytical requirements change.
- The analyst uses manually issued long-lived IAM Access Keys. Protect, rotate, and revoke them when access is no longer required; consider temporary credentials for a larger team.
- SSM remote-host port forwarding does not itself constrain the destination host or port to RDS. A dedicated access host or additional network restrictions would strengthen isolation.
- The Scheduler is pinned to Task Definition `:14`; update its target and IAM `ecs:RunTask` permission together when changing revisions.
- Add explicit alerting for failed scheduled imports, including application-level failures after an ECS task launches.
- Revisit ECS task and EC2 capacity before increasing traffic or introducing additional background workloads.
- Reassess database high availability, final snapshots, backup/restore testing, S3 deletion settings, and disaster recovery before a production rollout.
- Keep README instructions synchronized with the Terraform configuration and application deployment workflows.

## Related repositories

- [CineBase backend](https://github.com/CineBase-org/cinebase-backend)
- [CineBase frontend](https://github.com/CineBase-org/cinebase-frontend)
- [CineBase infrastructure](https://github.com/CineBase-org/cinebase-infrastructure)

---

**Release notes**

- **`v1.0.0` — Initial infrastructure baseline:** AWS networking, ECS/EC2 backend, private PostgreSQL, S3/CloudFront frontend delivery, GitHub OIDC deployments, blue/green verification, monitoring, and scheduled movie imports.
- **`v1.1.0` — Payments configuration and analyst access:** Stripe parameters in SSM and ECS, plus a restricted analyst IAM user with tested SSM tunnel access and separately configured PostgreSQL read-only grants.

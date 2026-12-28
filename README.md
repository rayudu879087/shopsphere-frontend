# ShopSphere frontend



![Traffic from DNS to the pod](docs/traffic.svg)

![Infrastructure availability, scale, and failure](docs/platform.svg)

![DevSecOps pipeline](docs/pipeline.svg)


This service listens on port 80. The UI has no database and no migration. It is a static React build. API calls go to Amazon API Gateway, which checks Cognito on the routes that require a shopper.

## How to verify this service

1. Open a pull request. Gitleaks, tests, Helm lint, SonarQube, the repository scan, and the image scan must be green. The image is not pushed.
2. Merge to `main`. The pipeline scans again, writes the SBOM, pushes `shopsphere-frontend`, signs it, and updates only `values/dev.yaml`.
3. In Argo CD at `https://argocd.dev.infralabx.space`, the dev application syncs. After Argo syncs, the frontend pods are Ready. API calls still go to Amazon API Gateway on the shop hostname.
4. QA, UAT, pre-prod, and prod move only by a pull request in shopsphere-gitops. Prod still needs a person to press Sync.

Account numbers in these pictures are masked. Non-prod ends in 7726. Prod ends in 6823. Management ends in 5105.

Every environment in both accounts has the same shape. ECR images and the private image bucket are copied to `us-west-1` as well as across accounts. The database password is created by a Lambda in that account and stored in Secrets Manager. Terraform keeps the secret name. External Secrets mounts the value into the pod. Redis, MSK, and Cognito do not use a password. The Lambda rotates the database password every 7 days. The shop does not accept file uploads, so there is no virus-scanning function.

The frontend is the React shop UI. The production image is nginx serving the built files on port 80.


## Platform path

This is the path from DNS to the pod. The service below is one hop on it.

```mermaid
flowchart TD
  browser[Browser] --> dns[Route 53 shop.env.infralabx.space]
  dns --> cf[CloudFront]
  cf -->|/images/*| s3[Private S3]
  cf -->|/api/*| apigw[Amazon API Gateway]
  cf -->|pages| alb[ALB]
  alb --> ing[Ingress]
  ing --> svc[This service]
```

The platform is highly available in two Availability Zones: two nodes, two pod replicas spread across zones, a PodDisruptionBudget, and a Horizontal Pod Autoscaler up to six replicas. Aurora has a writer and a reader behind RDS Proxy. Pre-prod and prod also replicate Aurora to `us-west-1`. Account numbers in docs are masked. Non-prod ends in `7726`. Prod ends in `6823`. Management ends in `5105`.


## Where it sits

```mermaid
flowchart LR
  browser[Browser] --> shop[shop.env.infralabx.space]
  shop --> cf[CloudFront]
  cf -->|pages| alb[ALB]
  cf -->|/api/*| apigw[Amazon API Gateway]
  apigw --> apis[product user cart order payment]
```

The public shop name is served through CloudFront. This chart serves the React pages. API calls use `/api/...` on the same host, and CloudFront sends those to Amazon API Gateway.

Images on a product are URLs. A URL under `/images/` is fetched from CloudFront, which reads the private S3 bucket.

## How this service is released

The service repository holds the code, the Dockerfile, and the Helm chart. GitHub Actions is CI only.

1. A pull request runs Gitleaks, tests, Helm lint, a Trivy scan of the repository, and an image build. Trivy scans that image. The image is not pushed.
2. A merge to `main` repeats the image scan, writes a CycloneDX SBOM, pushes one tag, and signs it with Cosign to the dev ECR repository `dev-shopsphere-frontend`.
3. The same workflow updates only `frontend/values/dev.yaml` in [shopsphere-gitops](https://github.com/Johnson9393/shopsphere-gitops). The write uses a short-lived GitHub App token.
4. Argo CD in the dev cluster sees the new tag and syncs. QA, UAT, pre-prod, and prod do not change until a pull request in the GitOps repository copies that tag into the value file for that environment.
5. `@Johnson9393/qa-team` owns the QA and UAT value files. `@Johnson9393/release-team` owns pre-prod and prod. Prod does not sync itself. A person presses Sync in Argo CD.

The chart runs at least two replicas, spreads them across Availability Zones, keeps one pod available during a voluntary disruption, and scales up to six replicas when CPU stays above 70 percent.

Dev, QA, and UAT pull from the non-prod account registry. Pre-prod and prod value files name the registry in the prod account. The platform repository is [shopsphere-infra](https://github.com/Johnson9393/shopsphere-infra).

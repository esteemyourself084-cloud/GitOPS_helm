# GitOPS_helm

Helm chart for the **vProfile** application. Argo CD watches this repository and deploys what is in it to Amazon EKS, so Git is the record of what should be running.

This is one of three repositories that make up a full GitOps pipeline:

| Repository | What it does |
|---|---|
| [GitOPS_infra](https://github.com/esteemyourself084-cloud/GitOPS_infra) | Builds the AWS network, EKS cluster and storage driver |
| [GitOPS_app](https://github.com/esteemyourself084-cloud/GitOPS_app) | Application code and the CI/CD pipeline |
| **GitOPS_helm** (this one) | Helm chart that Argo CD deploys |

## What gets deployed

```mermaid
flowchart LR
    user[User] -->|HTTPS| alb[AWS load balancer]
    alb --> app[vproapp: Tomcat, port 8080]
    app --> db[(vprodb: MySQL, port 3306)]
    app --> mc[vprocache01: Memcached, port 11211]
    app --> mq[vpromq01: RabbitMQ, port 5672]
    db --> disk[EBS disk, 3 GiB]
```

- **Application:** waits for the database and cache names to resolve in DNS before it starts
- **Database:** keeps its data on an EBS volume through a persistent volume claim
- **Ingress:** creates an AWS Application Load Balancer that sends HTTP to HTTPS

The application running on EKS, healthy and in sync with this repository:

![Argo CD showing the vprofile application as Healthy and Synced, with all four pods running](docs/images/argocd-healthy.png)

## How a new version is released

1. A change is merged in `GitOPS_app`.
2. The pipeline builds an image and pushes it to Amazon ECR, tagged with the Git commit ID.
3. The pipeline commits the new image and tag to `helm/vprofile/values.yaml` here.
4. Argo CD sees the difference. It deploys it straight away if auto-sync is on, or when you click **Sync**.

To roll back, revert the commit that changed the tag.

## Files

```text
helm/vprofile/
├── Chart.yaml
├── values.yaml      Images, tags, ports, storage and hostname
└── templates/       Deployments, services, ingress, secret and volume claim
kubedefs/            The original plain Kubernetes files, kept for reference
```

## Main settings

These are in `helm/vprofile/values.yaml`.

| Setting | Meaning | Current value |
|---|---|---|
| `app.image`, `app.tag` | Application image. Updated by the pipeline | ECR image, commit ID |
| `app.replicas` | Number of application pods | `1` |
| `db.storageClass`, `db.storageSize` | Database disk type and size | `gp2`, `3Gi` |
| `ingress.enabled`, `ingress.host` | Public address of the application | `true`, `vprofile.hkhinfo.uk` |
| `secrets.dbPassword`, `secrets.rmqPassword` | Database and RabbitMQ passwords | Demo values |
| `dockerregistry.enabled` | Use a login for a private registry | `false` |

The certificate ARN is set in `helm/vprofile/templates/ingress.yaml`. Change it, the image and the hostname to use this chart in your own account.

## Deploy with Argo CD

You need a cluster with the EBS CSI driver, the AWS Load Balancer Controller and Argo CD. See [GitOPS_infra](https://github.com/esteemyourself084-cloud/GitOPS_infra).

```bash
argocd app create vprofile \
  --repo https://github.com/esteemyourself084-cloud/GitOPS_helm.git \
  --path helm/vprofile \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace vprofile \
  --sync-option CreateNamespace=true \
  --grpc-web

argocd app sync vprofile --grpc-web
```

Add `--sync-policy automated` to the first command to deploy every change automatically.

Then get the load balancer address and point a CNAME record for your hostname at it:

```bash
kubectl get pods,pvc,ingress -n vprofile
```

## Check changes before committing

```bash
helm lint helm/vprofile
helm template vprofile helm/vprofile
```

## Known limits

- Passwords are demo values in plain text. A real deployment should use AWS Secrets Manager or Sealed Secrets, and the application would need to read its passwords from there too, as they are currently built into its configuration.
- The database, Memcached and RabbitMQ images use `latest`. Fixed versions would make deployments repeatable.
- There are no health checks or CPU and memory limits yet.
- MySQL runs as a single pod with no backups.

## Credits

Built while following a DevOps course that uses the vProfile sample application.

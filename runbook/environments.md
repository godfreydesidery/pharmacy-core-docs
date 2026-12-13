# Environments

Pharmacy Core runs in two environments: **UAT** and **production**. This page lists the names and
markers that show which environment something belongs to. Use the same convention for every new
resource.

## The two environments

| | UAT | Production |
|---|---|---|
| Short name | `uat` | `prod` |
| Status | Live since 13 Dec 2026 | Not live yet |
| Data | **Test data only.** Never load real pharmacy, patient or staff data ([data map](../privacy/data-map.md), T6) | Real data |
| Address | https://pharmacy-uat.davaghana.app | To be decided (a name without a suffix, e.g. `pharmacy.davaghana.app`) |
| Server | AWS EC2 t3.medium, eu-north-1 (Stockholm): Coolify, with nginx in front | To be decided: its own Coolify server (recommended), or the ECS stack in `pharmacy-core-infra` |
| Image tag | `:main` | `:production` |
| Deployed | Automatically on every merge to `main` | By hand, with the **Promote to production** workflow. It takes a commit that passed UAT; the image is retagged, not rebuilt |
| Database | Its own (`pharmacy-db-uat`), started empty | Its own, starts empty; nothing is copied from UAT |
| Secrets | Its own (generated for UAT, kept root-only on the server in `/root/coolify-setup/`) | Its own. Never reuse a UAT key or password |

## Names

Every resource name ends in the environment's short name: `pharmacy-<part>-<env>`.

| Part | UAT | Production |
|---|---|---|
| API | `pharmacy-api-uat` | `pharmacy-api-prod` |
| Web app | `pharmacy-web-uat` | `pharmacy-web-prod` |
| Database | `pharmacy-db-uat` | `pharmacy-db-prod` |

## Markers, by place

### Coolify

- Panel: https://coolify.davaghana.app. Project **Pharmacy Core**, with the environments `uat` and
  `production`.
- **Tags.** Each resource carries its environment's tag, `uat` or `prod`. Filter by tag in
  Coolify to see one environment. When you add a resource, add the tag in its Tags section.
- **Container labels.** Coolify labels each container with `coolify.environmentName` and
  `coolify.projectName=pharmacy-core`. Container names are Coolify ids, so use the label on the
  host:

  ```sh
  docker ps --filter label=coolify.environmentName=uat
  ```

  `coolify.resourceName` is set when a container is created, so it still shows an old name until
  the next deploy.
- **Network aliases.** On the UAT server, the web app reaches the API as
  `http://pharmacy-uat-api:8080` (alias `pharmacy-uat-api`, and `pharmacy-uat-web` for the web
  app).

### Container images (GitHub Container Registry)

`ghcr.io/godfreydesidery/pharmacy-core-api` and `ghcr.io/godfreydesidery/pharmacy-core-web`:

| Tag | Meaning |
|---|---|
| `<commit SHA>` | Every build of `main` |
| `main` | The latest build of `main`: what UAT runs |
| `production` | The commit promoted to production: what production runs |

### GitHub (`pharmacy-core-api` and `pharmacy-core-web`)

| Item | Environment |
|---|---|
| Workflow **Publish image** (`publish-image.yml`) | UAT: builds, pushes `:<sha>` and `:main`, calls Coolify |
| Workflow **Promote to production** (`promote-production.yml`) | Production: retags `:<sha>` as `:production`, under the GitHub environment `production` |
| Secret `COOLIFY_UAT_DEPLOY_URL` | UAT's deploy webhook |
| Secret `COOLIFY_PRODUCTION_DEPLOY_URL` | Production's deploy webhook (unset until production exists) |
| Secret `COOLIFY_TOKEN` | A Coolify token with the deploy ability only |

### AWS

- **The UAT server** was made by hand. Give it the tags `Name=pharmacy-uat`,
  `Environment=uat` and `Project=pharmacy-core` in the EC2 console. Do the same for any server made
  by hand.
- **The Terraform stack** (`pharmacy-core-infra`) tags every resource with `Project=pharmacy-core`
  and `Environment=<env>` and names it `pharmacy-<env>-…`. Its environments are called
  `staging` and `prod`; its `staging` is a UAT-like environment and is not in use.

### DNS (Cloudflare, DNS only)

| Record | Points to |
|---|---|
| `pharmacy-uat.davaghana.app` | The UAT server |
| `coolify.davaghana.app` | The UAT server (the Coolify panel) |

## Rules

- A new resource is named `pharmacy-<part>-<env>` and tagged with `<env>`.
- Never load real data into UAT, and never copy production data or secrets into it.
- Production gets only images that passed UAT, by promotion.
- Merging to `main` deploys UAT at once.
- Configuration of the API and the web app: [Deployment](deployment.md).

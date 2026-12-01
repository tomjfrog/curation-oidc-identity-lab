# Provisioning: Curation Identity Test

This document lists the JFrog CLI and REST API calls used to provision the **Curation Identity Test** project, its `Publish` role, a GitHub Actions OIDC integration with a project-scoped identity mapping, and the sharing of an npm remote repository.

## What gets created

| Resource | Name / key | Notes |
| --- | --- | --- |
| Project | `curationidtest` ("Curation Identity Test") | Default settings: no storage quota, default admin privileges |
| Project role | `Publish` (custom) | Repository and build read/annotate/deploy/delete actions in DEV, PROD, QA |
| OIDC integration | `github-curationidtest` | Platform-wide, GitHub provider, restricted to the `tomjfrog` GitHub organization |
| Identity mapping | `curationidtest-publish` | Matches only the `repository` claim; issues tokens scoped to the `Publish` role |
| Repository sharing | `npm-remote` | Shared with **all** projects, not read-only |

## Prerequisites

- JFrog CLI `jf` v2.x configured against the target platform with a Platform Admin access token:

  ```bash
  jf config add <server-id> --url "https://<your-instance>.jfrog.io" --access-token "<admin-access-token>" --interactive=false
  ```

- All calls below use `jf api`, which sends authenticated REST requests to paths relative to the platform base URL (listed under `jf --help`). Replace `<server-id>` with the server ID you configured.
- The steps were originally run with a mix of the JFrog MCP server and `jf api`. Each step below uses the equivalent REST endpoint so you can reproduce everything from a shell.

---

## Step 1: Create the project

```bash
jf api --server-id <server-id> /access/api/v1/projects \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "project_key": "curationidtest",
    "display_name": "Curation Identity Test"
  }'
```

Verify:

```bash
jf api --server-id <server-id> /access/api/v1/projects/curationidtest
```

---

## Step 2: Create the `Publish` role

The role applies to every environment on the platform. List them first so the role covers all of them (the instance used here had `DEV`, `PROD`, and `QA`):

```bash
jf api --server-id <server-id> /access/api/v1/environments
```

Create the custom role:

```bash
jf api --server-id <server-id> /access/api/v1/projects/curationidtest/roles \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Publish",
    "description": "Publish role for Curation Identity Test (used by GitHub OIDC identity mapping)",
    "type": "CUSTOM",
    "environments": ["DEV", "PROD", "QA"],
    "actions": [
      "READ_REPOSITORY",
      "ANNOTATE_REPOSITORY",
      "DEPLOY_CACHE_REPOSITORY",
      "DELETE_OVERWRITE_REPOSITORY",
      "READ_BUILD",
      "ANNOTATE_BUILD",
      "DEPLOY_BUILD"
    ]
  }'
```

Verify:

```bash
jf api --server-id <server-id> /access/api/v1/projects/curationidtest/roles/Publish
```

### Assign a user to the role

```bash
jf api --server-id <server-id> "/access/api/v1/projects/curationidtest/users/<username>" \
  -X PUT \
  -H "Content-Type: application/json" \
  -d '{
    "name": "<username>",
    "roles": ["Publish"]
  }'
```

> **Note:** Platform Administrators cannot be added as project members. The request fails with
> `User '<username>' is a Platform Administrator and cannot be explicitly added as a Project Member`.
> The originally requested user is a Platform Admin, so **no user is currently assigned** to the `Publish` role. Use a non-admin user, or a group via `PUT /access/api/v1/projects/curationidtest/groups/<group>`.

---

## Step 3: Create the GitHub OIDC integration

Platform-wide integration for GitHub Actions. With the GitHub provider type, an organization is mandatory unless permissive configuration is enabled. It is case-sensitive and is returned as `token_issuer` in the response. No audience is set.

```bash
jf api --server-id <server-id> /access/api/v1/oidc \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "github-curationidtest",
    "issuer_url": "https://token.actions.githubusercontent.com",
    "provider_type": "GitHub",
    "organization": "tomjfrog",
    "description": "GitHub Actions OIDC for Curation Identity Test (curationidtest)"
  }'
```

Verify:

```bash
jf api --server-id <server-id> /access/api/v1/oidc/github-curationidtest
```

### Step 3a: Create the project-scoped identity mapping

- **Claims:** only the `repository` claim, matched against `tomjfrog/curation-oidc-identity-lab`.
- **Token scope:** the `Publish` project role created in Step 2. A scope of `applied-permissions/roles:<project_key>:<Role>` makes the mapping project-scoped. The platform derives `project_key` from the scope, so the API takes no separate field for it.
- **Token expiry:** 3600 seconds (1 hour).
- **Token audience:** not set, so the platform default `*@*` applies.

```bash
jf api --server-id <server-id> /access/api/v1/oidc/github-curationidtest/identity_mappings \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "curationidtest-publish",
    "description": "tomjfrog/curation-oidc-identity-lab -> curationidtest Publish role",
    "claims": {
      "repository": "tomjfrog/curation-oidc-identity-lab"
    },
    "token_spec": {
      "scope": "applied-permissions/roles:curationidtest:Publish",
      "expires_in": 3600
    },
    "priority": 1
  }'
```

Verify (the response should include `"project_key": "curationidtest"`):

```bash
jf api --server-id <server-id> /access/api/v1/oidc/github-curationidtest/identity_mappings/curationidtest-publish
```

---

## Step 4: Share `npm-remote` with all projects

The request asked for `npmjs-remote`, which does not exist on the instance. The existing `npm-remote` (proxying `https://registry.npmjs.org`) was shared instead. It is shared with **all** projects, so `curationidtest` sees it, and it is **not** read-only.

```bash
jf api --server-id <server-id> "/access/api/v1/projects/_/share/repositories/npm-remote?readOnly=false" \
  -X PUT
```

To share with only this project instead of all projects:

```bash
jf api --server-id <server-id> "/access/api/v1/projects/_/share/repositories/npm-remote/curationidtest?readOnly=false" \
  -X PUT
```

Verify the repository is visible to the project:

```bash
jf api --server-id <server-id> "/artifactory/api/repositories?project=curationidtest"
```

---

## Using the integration from GitHub Actions

A workflow in `tomjfrog/curation-oidc-identity-lab` can exchange its GitHub OIDC token for a JFrog access token scoped to the `Publish` role:

```yaml
permissions:
  id-token: write
  contents: read

steps:
  - uses: jfrog/setup-jfrog-cli@v4
    env:
      JF_URL: https://<your-instance>.jfrog.io
      JF_PROJECT: curationidtest
    with:
      oidc-provider-name: github-curationidtest
```

---

## Teardown (optional)

```bash
jf api --server-id <server-id> "/access/api/v1/projects/_/share/repositories/npm-remote" -X DELETE
jf api --server-id <server-id> /access/api/v1/oidc/github-curationidtest/identity_mappings/curationidtest-publish -X DELETE
jf api --server-id <server-id> /access/api/v1/oidc/github-curationidtest -X DELETE
jf api --server-id <server-id> /access/api/v1/projects/curationidtest/roles/Publish -X DELETE
jf api --server-id <server-id> /access/api/v1/projects/curationidtest -X DELETE
```

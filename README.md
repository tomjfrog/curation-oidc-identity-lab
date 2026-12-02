# Curation OIDC Identity Lab

This repo checks one question: can a GitHub Actions job use a short-lived, project-role-scoped JFrog token and still get a real email when JFrog Curation blocks a package?

It can. The identity mapping keeps `applied-permissions/roles` as the token scope, and adds `username_pattern` so the token belongs to a real JFrog user. Curation then has an address to notify.

In this lab, that mapping blocked `lodash` 4.17.11 under the `CVE-2026-4800` policy. The audit event recorded the requester as `token:tomjfrog` with email `tomj@jfrog.com`, and the block notification arrived a couple of minutes later. The token's scope was still only `applied-permissions/roles:curationidtest:Publish`. It could read `npm-remote` (shared into the project) and was denied on a repository outside the project and on the admin users API.

`PROVISONING.md` has the calls that created the project, the `Publish` role, the GitHub OIDC integration, and the repository share. This page is the part to hand a customer who already has a project-scoped mapping and wants to try the email behavior.

## Update an existing identity mapping

`PUT` replaces the mapping, so read it first and send the current claims back with the new token settings. `projectKey` goes on the URL. The [project-scoped mapping article](https://jfrog.com/help/r/artifactory-how-to-create-a-project-specific-oidc-identity-mapping-using-the-rest-api/artifactory-how-to-create-a-project-specific-oidc-identity-mapping-using-the-rest-api) says that leaving it off updates a same-named global mapping instead of the project one. The project and role still have to be in `token_spec.scope`.

```bash
curl -X GET \
  "https://{jfrog_url}/access/api/v1/oidc/{provider_name}/identity_mappings/{mapping_name}?projectKey={project_key}" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

```bash
curl -X PUT \
  "https://{jfrog_url}/access/api/v1/oidc/{provider_name}/identity_mappings/{mapping_name}?projectKey={project_key}" \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "{mapping_name}",
    "description": "{description}",
    "priority": 1,
    "claims": {
      "repository": "{github_org}/{github_repo}"
    },
    "token_spec": {
      "scope": "applied-permissions/roles:{project_key}:{role_name}",
      "username_pattern": "{{actor}}",
      "audience": "*@*",
      "expires_in": 3600
    }
  }'
```

A role name that contains a space or a comma needs double quotes inside the scope, for example `applied-permissions/roles:devops:"Release Manager"`.

The mapping that produced the notification in this lab, written the same way:

```bash
curl -X PUT \
  "https://tomjpd2.jfrog.io/access/api/v1/oidc/github-curationidtest/identity_mappings/curationidtest-publish-actor?projectKey=curationidtest" \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "curationidtest-publish-actor",
    "description": "Publish role scope + username from GitHub actor",
    "priority": 1,
    "claims": {
      "repository": "tomjfrog/curation-oidc-identity-lab"
    },
    "token_spec": {
      "scope": "applied-permissions/roles:curationidtest:Publish",
      "username_pattern": "{{actor}}",
      "audience": "*@*",
      "expires_in": 3600
    }
  }'
```

That mapping was originally created with `POST` to the same path, without the `projectKey` query parameter. The platform took the project from the scope string and returned `project_key: curationidtest`. `PUT` was verified separately, updating the global mapping's claims and restoring them. I have not re-run this exact `PUT` against `curationidtest-publish-actor`.

## What has to be true for the email to show up

1. **The field is `username_pattern`, not a name buried in `scope`.** `scope` is what the token can do. `username_pattern` is who the token belongs to. `{{actor}}` resolves to the GitHub login of the person or app that triggered the workflow. GitHub's OIDC token has no email claim ([Understanding the OIDC token](https://docs.github.com/en/actions/concepts/security/openid-connect#understanding-the-oidc-token)), so the address has to come from JFrog.
2. **That login has to already exist as a JFrog user with an email.** If it does not, the platform makes a transient user for the request and Curation has nobody to write to. In this lab, `tomjfrog` exists and its profile email is `tomj@jfrog.com`.
3. **Curation has to be set to email the requester on blocked events.** The message that arrived was titled "JFrog Curation Request Results" and opened with "Hello, token:tomjfrog". The `token:` prefix is what Curation uses for this kind of identity. A mapping that set the username and no role scope recorded the bare name `tomjfrog` instead, but that token was not limited to the project role.
4. **Something has to actually block.** Dry-run policies show up in the audit and in a separate hourly summary. They did not produce this email. The message listed the one blocking policy only.

## Try it from this repo

The workflow `.github/workflows/npm-install-oidc.yml` runs on `workflow_dispatch`. It exchanges a GitHub OIDC token through `jfrog/setup-jfrog-cli`, prints the token subject and scope (not the token), probes three endpoints, and runs `npm install` against `npm-remote`. `package.json` depends on `chalk` 5.3.0, `ms` 2.1.3, and `lodash` 4.17.11. The lodash version is the one `CVE-2026-4800` blocks.

Repository variables, not secrets:

| Variable | Value in this lab |
| --- | --- |
| `JF_URL` | `https://tomjpd2.jfrog.io` |
| `OIDC_PROVIDER_NAME` | `github-curationidtest` |

The workflow does not set an OIDC audience. The integration's audience was left blank, and the issued token audience is `*@*`.

## Documentation

GitHub describes the claims in the token this lab matches on, including `actor` and `repository`. That token does not include an email.

- [Understanding the OIDC token](https://docs.github.com/en/actions/concepts/security/openid-connect#understanding-the-oidc-token)

JFrog documentation for the integration, the identity-mapping APIs, and the Curation notification this lab is checking:

- [OpenID Connect Integration](https://docs.jfrog.com/administration/docs/openid-connect-integration)
- [Manage Project-Scoped Identity Mappings](https://docs.jfrog.com/administration/reference/manage-project-scoped-identity-mappings)
- [Create an OIDC Configuration](https://docs.jfrog.com/administration/reference/createoidcconfiguration)
- [Create an OIDC Identity Mapping](https://docs.jfrog.com/administration/reference/createoidcidentitymapping)
- [Update an OIDC Identity Mapping](https://docs.jfrog.com/administration/reference/updateoidcidentitymapping)
- [JFrog Authentication and Token Management Overview](https://docs.jfrog.com/administration/docs/jfrog-authentication-and-token-management-overview)
- [Access Tokens](https://docs.jfrog.com/administration/docs/access-tokens)
- [Curation General Settings](https://docs.jfrog.com/security/docs/general)
- [Curated Packages Audit Events](https://docs.jfrog.com/security/docs/curated-packages-audit-events)
- [Get Audit Packages](https://docs.jfrog.com/security/reference/getauditpackages)

The `projectKey` query parameter on the update call comes from the JFrog help article [How to Create a Project-Specific OIDC Identity Mapping Using the REST API](https://jfrog.com/help/r/artifactory-how-to-create-a-project-specific-oidc-identity-mapping-using-the-rest-api/artifactory-how-to-create-a-project-specific-oidc-identity-mapping-using-the-rest-api). The project-scoped mappings reference above is the official docs page for the same API, and its update example does not use that query parameter.

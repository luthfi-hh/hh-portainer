# Portainer Notes

## Recommended deployment mode

Use Portainer Git repository stacks.

For each stack:

```text
Stacks → Add stack → Git repository
```

Use these compose paths:

```text
hh-engineering-infra.yml
hh-production-infra.yml
```

Set the repository reference to the branch you want Portainer to deploy, for example `refs/heads/main`.

## Updating stacks

For Git-deployed stacks, edit files in this repository first, push to Git, then redeploy the stack in Portainer.

## Webhook

Portainer can generate a stack webhook. You can use it later from CI/CD to trigger redeployment after pushing changes to this repo.

## Avoid editing from Portainer UI

For repository-based stacks, keep Git as the source of truth.

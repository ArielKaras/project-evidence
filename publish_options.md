# Publish Options For CV Link

## Recommended

Use a dedicated GitHub Pages site:

```text
https://arielkaras.github.io/project-evidence/
```

This is the cleanest CV link because it is short and belongs to Ariel's GitHub identity.

## CV Line After Publishing

```text
Portfolio: arielkaras.github.io/project-evidence - User-IP-Viewer CI/CD, Docker, tests, Snyk and AWS OIDC/ECR image promotion; zia-livescores iNT capstone with Jenkins, Docker, K8s and ECR/EKS patterns.
```

## Why Not Put Everything Inside The CV?

The one-page CV is already doing the screening job. The portfolio page should do the evidence job:

- Keep the CV readable.
- Give technical readers proof links.
- Keep claims bounded and interview-safe.
- Avoid overclaiming production Kubernetes or senior SRE ownership.

## Publishing Constraint

GitHub CLI is not authenticated on this machine right now:

```text
gh auth status -> not logged in
```

After GitHub auth is available, publish the site through either:

```powershell
gh auth login
```

or by using the GitHub web UI to upload `index.html` into the selected Pages repo.

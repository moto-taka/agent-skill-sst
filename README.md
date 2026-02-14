# agent-skill-sst

Comprehensive SST (Serverless Stack) v3 documentation as an AI agent skill. Covers the entire SST ecosystem including 40+ AWS components, 4 Cloudflare components, 150+ external providers, and 23+ framework getting-started guides.

## Install

```bash
# Install with npx skills CLI
npx skills add takahashimotoki/agent-skill-sst

# Or install for a specific agent
npx skills add takahashimotoki/agent-skill-sst -a claude-code
```

## What's Included

| Category | Files | Description |
|----------|-------|-------------|
| Core | 2 | SKILL.md + AGENTS.md navigation guide |
| Getting Started | 24 | Framework-specific setup guides (Next.js, React, Hono, Astro, etc.) |
| Concepts | 6 | Live dev, State, Linking, Console, Providers, Components |
| How-To | 10 | Custom domains, monorepo, IAM, environment variables, etc. |
| Components/AWS | 41 | Full API reference for all AWS components |
| Components/Cloudflare | 4 | Worker, KV, D1, Bucket |
| Providers | 161 | All 150+ Pulumi/Terraform providers with config & examples |
| Reference | 7 | CLI, SDK, Global, Config, Secret, Linkable, Common Errors |
| Examples | 1 | Index of 82+ example projects |
| **Total** | **256** | **~1.3MB** |

## Structure

```
skills/sst-docs/
├── SKILL.md                    # Main skill (core knowledge + best practices)
├── AGENTS.md                   # Navigation guide
└── references/
    ├── getting-started/        # Framework-specific setup guides
    ├── concepts/               # Core concepts (Live, State, Linking, etc.)
    ├── how-to/                 # Configuration guides
    ├── components/
    │   ├── aws/                # AWS component API reference
    │   └── cloudflare/         # Cloudflare component API reference
    ├── providers/
    │   ├── _index.md           # Master provider list
    │   ├── cloud/              # AWS, Azure, GCP, DO, etc.
    │   ├── database/           # Postgres, MySQL, MongoDB, etc.
    │   ├── monitoring/         # Datadog, NewRelic, Grafana, etc.
    │   ├── identity/           # Auth0, Okta, Keycloak, etc.
    │   ├── ci-cd/              # GitHub, GitLab, Buildkite, etc.
    │   ├── container/          # Docker, Kubernetes, EKS, etc.
    │   ├── cdn-dns/            # Fastly, Akamai, DNSimple, etc.
    │   └── other/              # Vercel, Stripe, Slack, etc.
    ├── reference/              # CLI, SDK, Config reference
    └── examples/               # Example projects index
```

## When to Use

This skill activates when you're:
- Setting up or configuring SST projects
- Working with AWS or Cloudflare infrastructure via SST
- Adding external providers (Stripe, Vercel, Auth0, Supabase, etc.)
- Deploying to stages (dev, staging, production)
- Troubleshooting SST configuration or deployment issues

## Source

All documentation sourced from [sst.dev/docs](https://sst.dev/docs/) and the [Pulumi Registry](https://www.pulumi.com/registry/).

## License

MIT

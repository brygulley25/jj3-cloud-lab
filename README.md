# jj3-cloud-lab

Hands-on AWS builds for **JizzJuic3**, a Boston juice brand with a subscription program. Each build solves a real problem in the business, is automated end to end, and uses enterprise-grade tools.

## Current architecture (as of Nov 2026)

```mermaid
flowchart LR
    subgraph Customers
        SOC["Instagram / Snapchat / Facebook DMs<br/>(most orders)"]
        EVT["Pop-up events"]
        WEB["Website (GoHighLevel)<br/>+ Google Reviews"]
    end

    subgraph Ops["Internal tools"]
        APP["JJ3 OS<br/>Lovable app"]
        AGT["Juiceman Agents<br/>Vercel frontend"]
    end

    subgraph Supabase["Supabase: Jizzjuic3os (us-east-1)"]
        DB[("Postgres 17<br/>38 tables, RLS on all<br/>orders · customers · subscriptions<br/>costs · flavors · B2B")]
        FN["Edge Functions (10)<br/>stripe-webhook · stripe-backfill<br/>sales-forecasting · dynamic-pricing<br/>generate-insights · voice-to-text …"]
    end

    STRIPE["Stripe<br/>payments + subscriptions"]
    AGDB[("Supabase: Juiceman Agents<br/>(us-west-2, currently paused)")]

    SOC -->|order entered by hand| APP
    EVT --> APP
    WEB -->|checkout| STRIPE
    APP <--> DB
    STRIPE -->|webhook events| FN
    FN <--> DB
    AGT --> AGDB
```

## The same stack in AWS terms

| JizzJuic3 today | AWS equivalent |
|---|---|
| Supabase Postgres | Amazon RDS / Aurora PostgreSQL |
| Edge Functions | AWS Lambda |
| `stripe-webhook` function | API Gateway → Lambda |
| Row-level security | IAM + fine-grained access policies |
| Lovable / Vercel frontends | S3 + CloudFront, or Amplify |

## Builds

| # | Build | Problem it solves | Status | Walkthrough |
|---|---|---|---|---|
| 00 | [Cost guardrails](00-cost-guardrails/) | No alert if cloud spend runs away | Done (Nov 2026) | Loom coming (winter break) |
| 01 | Lock the account + audit | Security gaps in the live backend | After CLF-C02 | — |
| 02 | [JJ3 menu page](02-s3-cloudfront/) | Static menu hosted on S3 + CloudFront | Done (Dec 2026) | [Watch on LinkedIn](https://www.linkedin.com/posts/brysongulley_aws-boston-cloud-ugcPost-7543503099521404928-5IHV/) |
| 03 | MRR snapshot | No daily record of MRR and churn | Jan 2027 | — |
| 04 | Win-back automation | When a subscriber cancels, nobody reaches out | Jan 2027 | — |
| 05 | Security baseline | No keys in GitHub, threat detection on | Feb 2027 | — |

Every build folder has a README (problem, decisions, what broke, cost, teardown) and a short Loom walkthrough.

> Portfolio replicas only. The live business stays on its current stack, and every build uses synthetic data. No keys or secrets are stored in this repo.

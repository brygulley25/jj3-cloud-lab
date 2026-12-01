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

| # | Build | Problem it solves | Status |
|---|---|---|---|
| 00 | Cost guardrails | No alert if cloud spend runs away | Next |
| 01 | Lock the account + audit | Security gaps found in the Supabase audit | Planned |
| 02 | JJ3 menu page | Static menu hosted on S3 + CloudFront | Planned |
| 03 | MRR snapshot | No daily record of MRR and churn | Jan 2027 |
| 04 | Win-back automation | When a subscriber cancels, nobody reaches out | Jan 2027 |
| 05 | Security baseline | No keys in GitHub, threat detection on | Feb 2027 |

Every build folder has a README (problem, architecture, what broke, what I learned) and a short Loom walkthrough.

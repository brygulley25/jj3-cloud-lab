# 00 · Cost guardrails

**One-liner:** Found and killed a $10 cloud-spend leak, then set up budget alerts so it can't happen silently again.

## Problem
A lab EC2 instance (t3.micro) was left running 24/7 for most of November 2026. Nothing told me until I looked at the bill.

## What broke (the leak)
| Line item | Cost (Nov 1–28) | Why |
|---|---|---|
| EC2 compute (t3.micro, 24/7 since Nov 3) | $6.54 | Instance never stopped after a lab |
| Public IPv4 address | $3.14 | AWS charges for every public IPv4 since Feb 2024, even on idle instances |
| EBS root volume | $0.56 | Storage bills as long as the volume exists |
| **Total** | **$10.24** | Covered by Free plan credits, but the lesson is real |

**How I found it:** Billing dashboard → Cost Explorer, grouped by service.

**Fix:** Terminated the instances → disassociated and released the Elastic IP → confirmed root volumes auto-deleted → deleted the lab security group.

## Decisions
| Problem | Decision | Why | What I'd do at scale |
|---|---|---|---|
| No warning before spend grows | AWS Budgets: $10 monthly budget | Alerts by email before the bill lands | Per-team budgets + Budgets Actions that apply a deny policy |
| Alert only after the fact | Two alerts: **Forecasted 80%** + **Actual 100%** | Forecast catches a leak early in the month | Cost Anomaly Detection (ML-based) |
| Hard to see where money goes | Cost Explorer grouped by service | Shows the exact service and line item | Cost allocation tags per project |
| Labs left running | Tear down after every session | Pay only while learning | Instance Scheduler / Lambda that stops tagged resources at night |

## Exam keywords (CLF-C02)
- **Budgets** = alert *before* you overspend (forecasted or actual)
- **Cost Explorer** = analyze and forecast past/future spend
- **Pricing Calculator** = estimate *before* you build
- **Trusted Advisor** = checks for cost, security, performance, fault tolerance, limits

## Cost
- Leak: $10.24 (credits). After the fix: ~$0/day.

## Walkthrough
Loom coming (winter break 12/23–1/4).

## Interview line
"I left an EC2 instance running and it cost me ten bucks, three of it just for a public IPv4. I found it in Cost Explorer, tore it down in the right order, and set forecasted budget alerts so the next leak pages me before the bill does."

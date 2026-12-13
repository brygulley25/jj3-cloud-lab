# 02 · JJ3 Menu on S3 + CloudFront

**One-liner:** A static JizzJuic3 menu page served worldwide over HTTPS from a **private** S3 bucket, with CloudFront in front using Origin Access Control (OAC). Nobody can hit the bucket directly.

> Portfolio replica. The live JJ3 site stays on GoHighLevel/Lovable. Synthetic data only.

## Architecture

```
Customer browser ──HTTPS──▶ CloudFront edge location (cache)
                                   │  signed request (OAC, SigV4)
                                   ▼
                         S3 bucket (private, Block Public Access ON)
                         index.html · error.html
```

## Decisions

| Problem | Decision | Why | AWS equivalent of what I use today | What I'd do at scale |
|---|---|---|---|---|
| Need to host a static page cheap with no servers | S3 as the origin | Pay per GB, 11 nines durability, nothing to patch | GoHighLevel / Lovable hosting | Same, plus versioning + lifecycle rules |
| Customers are everywhere, page should load fast | CloudFront in front | Caches at edge locations close to the customer, free HTTPS | Built-in CDN on my current hosts | Custom domain via Route 53 + ACM cert (us-east-1) |
| Public buckets get leaked and scraped | Bucket stays private, CloudFront uses **OAC** | Only this distribution can read the bucket; bucket policy is scoped to its ARN | n/a (managed for me today) | Same, plus AWS WAF on the distribution |
| Unknown URLs show an ugly XML error | Custom error page | Better UX | 404 page on my site | Same |
| Surprise bills | Pay-as-you-go plan, no WAF, $10 budget alerts already on | CloudFront always-free tier = 1 TB out + 10M requests/month | — | Flat-rate plan if traffic gets spiky |

## Build steps (console)
1. S3: create bucket `jj3-menu-<initials>-<random>` in us-east-1. Block all public access **ON**. No static website hosting.
2. Upload `site/index.html` and `site/error.html`.
3. CloudFront: create distribution → origin = the S3 bucket (REST endpoint, not website endpoint) → allow private S3 access via OAC → default root object `index.html` → no WAF.
4. Confirm the bucket policy CloudFront wrote (principal `cloudfront.amazonaws.com`, condition `AWS:SourceArn` = this distribution).
5. Load the `*.cloudfront.net` URL.

## Proof it's locked down (break it on purpose)
| Test | Expected | Result |
|---|---|---|
| Open the S3 object URL directly | `AccessDenied` 403 | _fill in_ |
| Open the CloudFront URL | Menu loads over HTTPS | _fill in_ |
| Upload v2 of index.html, refresh | Still shows v1 (cache) | _fill in_ |
| Create invalidation `/index.html`, refresh | Shows v2 | _fill in_ |
| Visit `/nope` | Custom 404 page | _fill in_ |

## What broke
_Bug → how I found it → fix. Fill in during the build._

## Cost
- Actual: $_._ (check Cost Explorer 24 hrs later)
- At scale: CloudFront always-free tier covers 1 TB/month out. Past that, ~$0.085/GB in North America.

## Teardown
1. Disable the distribution → wait until Deployed → delete it.
2. Empty the bucket → delete the bucket.
3. Delete the OAC (CloudFront → Origin access).

## Exam keywords this build covers (CLF-C02)
- **CloudFront** = CDN, edge locations, caching, low latency worldwide, DDoS protection with Shield Standard
- **OAC** = only CloudFront can read the private bucket (replaces legacy OAI)
- **S3 Block Public Access** = account/bucket guardrail
- **Global Accelerator** ≠ CloudFront: GA = static anycast IPs, no caching, TCP/UDP apps

## Walkthrough
Loom coming (winter break 12/23–1/4).

## Interview line
"I hosted a static storefront on a private S3 bucket behind CloudFront with OAC, so the only way in is through the CDN. I proved it by hitting the bucket URL directly and getting a 403."

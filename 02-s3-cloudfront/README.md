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
1. S3: create bucket `jj3-menu-<initials>-<random>` (I used us-east-2; CloudFront is global, so the bucket region doesn't matter much). Block all public access **ON**. No static website hosting.
2. Upload `site/index.html` and `site/error.html`.
3. CloudFront: create distribution → origin = the S3 bucket (REST endpoint, not website endpoint) → allow private S3 access via OAC → default root object `index.html` → no WAF.
4. Confirm the bucket policy CloudFront wrote (principal `cloudfront.amazonaws.com`, condition `AWS:SourceArn` = this distribution).
5. Load the `*.cloudfront.net` URL.
6. Error pages: custom error response, HTTP 403 → `/error.html`, response code 404 (see What broke #2).

## Proof it's locked down (break it on purpose)
| Test | Expected | Result |
|---|---|---|
| Open the S3 object URL directly | `AccessDenied` 403 | ✅ AccessDenied. Bucket is unreachable without CloudFront |
| Open the CloudFront URL | Menu loads over HTTPS | ✅ Loads |
| Upload v2 of index.html, refresh | Still shows v1 (cache) | ✅ Still v1. Edge served its cached copy |
| Create invalidation `/index.html`, refresh | Shows v2 | ✅ v2 appeared only after the invalidation |
| Visit `/nope` | Custom 404 page | ✅ After the error-page fix (What broke #2) |

## Screenshots
| Proof | Image |
|---|---|
| Bucket policy: only CloudFront, only GetObject, only this distribution. Block Public Access on | ![bucket policy](screenshots/bucket-policy.png) |
| OAC attached to the S3 origin, pay-as-you-go | ![origins](screenshots/origins-oac.png) |
| WAF not enabled (no surprise charges) | ![waf off](screenshots/waf-off.png) |
| Direct S3 URL → AccessDenied | ![403](screenshots/s3-direct-403.png) |
| Live menu through CloudFront (v2 after invalidation) | ![live](screenshots/live-site.png) |
| Custom 404 for missing pages | ![404](screenshots/custom-404.png) |

## What broke
| # | Bug | How I found it | Root cause | Fix |
|---|---|---|---|---|
| 1 | Root URL `https://<dist>.cloudfront.net/` returned **AccessDenied**, but `/index.html` worked | Break-it test before fixing the setting | **Default root object was blank**, so CloudFront asked S3 for nothing at `/` | Set default root object to `index.html` |
| 2 | Missing page `/nope` returned **AccessDenied (403)**, not a 404 | Break-it test | With OAC, CloudFront only has `s3:GetObject`, not `s3:ListBucket`. S3 won't confirm a file doesn't exist to someone who can't list, so it says 403 | Custom error response: 403 → `/error.html`, served as 404 |

Lesson: a locked-down bucket changes the error codes you see. Both "bugs" were the security working.

## Cost
- Actual: ~$0 (inside CloudFront always-free tier; confirm in Cost Explorer 24 hrs later)
- At scale: CloudFront always-free tier covers 1 TB/month out. Past that, ~$0.085/GB in North America.

## Teardown
_Status: left running on purpose for the Loom walkthrough (winter break 12/23–1/4). Tear down right after recording._

1. Disable the distribution → wait until Deployed → delete it.
2. Empty the bucket → delete the bucket.
3. Delete the OAC (CloudFront → Origin access).

## Exam keywords this build covers (CLF-C02)
- **CloudFront** = CDN, edge locations, caching, low latency worldwide, DDoS protection with Shield Standard
- **OAC** = only CloudFront can read the private bucket (replaces legacy OAI)
- **S3 Block Public Access** = account/bucket guardrail
- **Global Accelerator** ≠ CloudFront: GA = static anycast IPs, no caching, TCP/UDP apps

## Walkthrough
[Watch the Build 02 walkthrough on LinkedIn](https://www.linkedin.com/posts/brysongulley_aws-boston-cloud-ugcPost-7543503099521404928-5IHV/)

## Interview lines (plain English)
- **What I built:** "I hosted a static storefront on a private S3 bucket behind CloudFront with OAC, so the only way in is through the CDN. I proved it by hitting the bucket URL directly and getting a 403."
- **CloudFront:** "It's like running pop-up points in every Boston neighborhood instead of one location. If you're in Roxbury you go to the Roxbury point instead of driving to Mattapan in traffic, and each pop-up keeps stock, so it only goes back to the main kitchen when it runs out or I tell it to swap the menu. That means customers get it faster and the main kitchen gets hit less."
- **OAC:** "It's like only one delivery driver having a key to my kitchen, and the lock checks his badge every time. That means customers can't walk into the kitchen, and even another driver can't get in. Everything goes through the pop-up."
- **Invalidation:** "I changed the page and it didn't update, because the edges were serving their cached copy. An invalidation tells every edge to toss it and pull fresh."
- **What broke:** "My site 403'd at the root even though the file was there. The default root object was blank, so CloudFront had nothing to ask S3 for. Then missing pages 403'd instead of 404'd, because a locked bucket won't even confirm a file doesn't exist. I mapped 403 to a custom 404 page."

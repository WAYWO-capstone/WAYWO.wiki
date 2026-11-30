# WAYWO Hosting Choice

## Purpose

This document records how we chose hosting for WAYWO and what the free-tier limits of each option are. It completes the iteration 5 roadmap task [Choose hosting for the frontend, backend, database and file storage; check free-tier limits](https://github.com/WAYWO-capstone/WAYWO/issues/219).

All limits were taken from the providers' own pricing and documentation pages on November 25, 2026. Free tiers change often, so we will check them again before the first live deploy and after the winter break.

## Requirements

WAYWO needs four things hosted:

- **Frontend:** static site hosting for the built web app.
- **Backend:** a host where the API server runs all the time.
- **Database:** a managed PostgreSQL database, the same engine we use locally.
- **File storage:** a separate service for media and project files. Many app hosts delete files saved on the server whenever the app is redeployed, so uploads cannot be stored on the backend host.

The hosting also has to last for the rest of the project.

## Evaluation criteria

For each candidate we recorded:

- **Storage size:** how much data or how many files the free tier allows.
- **Bandwidth:** how much data can be sent to users each month.
- **Sleeping when idle:** whether the service shuts down after a period without traffic, so that the first request afterwards is slow (often around 30 seconds or more).
- **Expiry:** whether the free database is deleted or stops working after a set number of days.

We also noted whether a credit card is needed to sign up.

## Options compared

### 1. Frontend: static site hosting

| Host | Storage / site size | Bandwidth | Sleeps when idle? | Other limits |
| --- | --- | --- | --- | --- |
| **Cloudflare Pages** | Up to 20,000 files per site, 25 MiB max per file | Unlimited | No | 500 builds/month, 1 build at a time, 20-min build timeout |
| Vercel Hobby | 13 GB build disk | 100 GB/month, plus 10 GB origin transfer and 1M CDN requests | No | Personal, non-commercial use only. Over the limit, the site waits for the monthly reset. |
| GitHub Pages | Published site up to 1 GB | 100 GB/month (soft limit) | No | 10-min deploy timeout, 10 builds/hour soft limit |
| Netlify Free | Not stated | 300 credits/month, hard cap. Bandwidth costs 20 credits/GB, so about 15 GB at most. | No | Each production deploy costs 15 credits, so 20 deploys would use the whole month. |
| Render static site | Not stated | Shares the Hobby workspace's 5 GB/month with the backend | No | Would use up the backend's bandwidth |

### 2. Backend: API server

None of the free options we found keep the API awake all the time; every free tier sleeps when idle. Hosting that never sleeps starts at about $5–7/month (Railway Hobby at $5, a paid Render instance at about $7).

| Host | Compute | Bandwidth | Sleeps when idle? | Persistent disk? | Card needed? |
| --- | --- | --- | --- | --- | --- |
| **Render Free** | 750 instance hours/month, enough for one service all month | 5 GB/month on the Hobby workspace, then $0.15/GB | Yes, after 15 min. Waking up takes up to about 1 min. | No. Files saved on the server are lost on redeploy or restart. | No |
| Railway Free | $1 of usage credit/month after a 30-day, $5 trial. Up to 1 vCPU and 0.5 GB RAM per service; 1 project, 3 services | Paid from the $1 credit | Yes, after 5–10 min | 1 volume (0.5 GB) and 1 bucket (10 GB) | No |
| Google Cloud Run | 2M requests, 180,000 vCPU-seconds and 360,000 GiB-seconds per month | 1 GiB/month within North America | Yes, scales to zero | No | Yes (billing account) |
| Koyeb | One instance with 512 MB RAM, 0.1 vCPU | Not stated | Yes, after 1 h. Wakes in seconds. | No | Yes ($29 hold). Since February 2026, new accounts may not get a free web service. |
| Fly.io | No free tier; only a trial of 2 machine-hours or 7 days | — | — | — | Yes |

### 3. Database: managed PostgreSQL

| Host | Storage | Bandwidth | Sleeps when idle? | Expires? |
| --- | --- | --- | --- | --- |
| **Neon Free** | 1 GB per project | 5 GB/month | Yes, after 5 min. Wakes by itself in a few hundred milliseconds. | No. 100 compute-hours per project per month; hitting a monthly limit pauses the database until the next month. No card needed. |
| Supabase Free | 500 MB database (plus 1 GB file storage) | 5 GB, plus 5 GB cached | Paused after 1 week without activity, and stays off until restored by hand | No set expiry. Limit of 2 active projects. |
| Aiven Free | 1 GB, 1 CPU, 1 GB RAM | Included | Powers off after a period of inactivity (with an email warning) and must be turned back on by hand | No set expiry |
| Koyeb Postgres | 1 GB, 0.25 vCPU | Not stated | Yes, after 5 min | No, but only 5 compute-hours per month. Card required. |
| Render Free Postgres | 1 GB | Shares the workspace's 5 GB | No | **Yes, 30 days after creation.** After 14 more days the data is deleted unless it is upgraded. |

### 4. File storage: media and project files

| Service | Storage | Bandwidth | Operations / file size | Sleeps or expires? |
| --- | --- | --- | --- | --- |
| **Cloudflare R2** | 10 GB | Free and unlimited | 1M writes and 10M reads per month | No |
| Backblaze B2 | First 10 GB free | Free up to 3× the data stored, then $0.01/GB | Most operations free; some have a daily free allowance | No |
| Railway bucket | 10 GB | Free | Counts toward Railway's $1/month | Services stop if the credit runs out (files are kept) |
| Supabase Storage | 1 GB | Shares the 5 GB | 50 MB max per upload | Pauses with the project after 1 week |
| Cloudinary Free | 25 credits/month shared (1 credit = 1 GB stored or 1 GB delivered) | Uses the same credits | 10 MB max image, 100 MB video, 10 MB other files | No |

## Decision

| Need | Choice | Main limits |
| --- | --- | --- |
| Frontend | **Cloudflare Pages** | Unlimited bandwidth, no sleeping, 500 builds/month |
| Backend | **Render free web service** | Sleeps after 15 min idle; up to about 1 min to wake; 5 GB bandwidth/month |
| Database | **Neon Free** (PostgreSQL) | 1 GB; never expires; wakes in under a second |
| File storage | **Cloudflare R2: a public bucket (profile pictures) and a private bucket (update media, signed links only) per environment** | 10 GB; free bandwidth |

**Frontend.** Cloudflare Pages has no bandwidth cap and no restriction on commercial use. We rejected Netlify because each production deploy uses credits, and we plan to deploy on every merge to main from iteration 7.

**Backend.** Render is the only major host we found with a free web service that needs no card and can run all month. It sleeps when idle, but it wakes on the next request, and its free instance hours cover one service for the whole month. Fly.io has no free tier, and Koyeb now requires a card and may not offer a free service to new accounts.

**Database.** We chose Neon over Supabase and Render. Render's free Postgres is deleted 30 days after creation, which does not work for a project that runs until April. Supabase does not expire, but it pauses a project after one week without activity, and it stays off until someone restores it by hand; over the winter break that would leave the live site broken. Neon sleeps after 5 minutes but wakes by itself in under a second, and it offers twice the storage (1 GB against 500 MB). Supabase remains our backup option because it bundles file storage and authentication.

**File storage.** Render's free instance has no persistent disk, so uploads must live elsewhere. R2 gives 10 GB with free downloads, and it is S3-compatible, so the upload code is not tied to one provider. Private media is only reachable through signed links, so if a project becomes private, its files stop being accessible. Note: All four buckets share the account's 10 GB free storage, so staging test uploads should be cleared now and then.

## Risks and mitigations

| Risk | Mitigation |
| --- | --- |
| Render's 5 GB/month bandwidth runs out | The browser loads media directly from R2 instead of through the API, and API responses are paginated. |
| Neon's 5 GB/month transfer runs out | Paginate queries and avoid returning unused columns. |
| Slow first request after the backend sleeps (up to about 1 min) | Open the site a few minutes before the usability test (iteration 8) and the demo, and warn participants. Tell alpha testers that the first page load may take up to a minute, and keep the app loading screen visible until the API responds. |
| A provider changes its free tier | Re-check all limits before the first live deploy (iteration 6) and after the winter break (iteration 7). |
| R2 or Cloud Run asks for a payment method | Set billing alerts so we are warned before any charge. |
| Limited restore history on Neon Free | Take regular `pg_dump` backups (iteration 7 task). |
| Deleted media left behind in storage | Deleting media removes the file from R2, not just the database row (US-43). |
| Public buckets use the `r2.dev` address, which Cloudflare rate-limits and does not intend for production | Acceptable for the alpha release; move production to a custom domain if we actually get one. |

## References

- Render: [Deploy for Free](https://render.com/docs/free), [Outbound bandwidth](https://render.com/docs/outbound-bandwidth), [Free Postgres expiry](https://render.com/changelog/free-postgresql-instances-now-expire-after-30-days-previously-90), [FAQ](https://render.com/docs/faq)
- Cloudflare: [Pages limits](https://developers.cloudflare.com/pages/platform/limits), [R2 pricing](https://developers.cloudflare.com/r2/pricing/)
- Vercel: [Hobby plan](https://vercel.com/docs/plans/hobby), [Limits](https://vercel.com/docs/limits/overview), [Fair use](https://vercel.com/docs/v2/platform/fair-use-policy)
- [GitHub Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)
- Netlify: [Pricing](https://netlify.com/pricing), [Credit-based plans](https://docs.netlify.com/manage/accounts-and-billing/billing/billing-for-credit-based-plans/credit-based-pricing-plans/)
- Railway: [Free plan](https://docs.railway.com/pricing/free-plan), [Pricing](https://railway.com/pricing)
- [Google Cloud Run pricing](https://cloud.google.com/run/pricing)
- Koyeb: [Instances](https://www.koyeb.com/docs/reference/instances), [Pricing FAQ](https://www.koyeb.com/docs/faqs/pricing), [Databases](https://www.koyeb.com/docs/databases)
- Neon: [Free plan limits](https://neon.com/faqs/free-plan-limits-and-quotas), [Pricing](https://neon.com/pricing)
- [Supabase pricing](https://supabase.com/pricing)
- [Aiven free PostgreSQL](https://aiven.io/docs/products/postgresql/concepts/pg-free-tier)
- [Backblaze B2 pricing](https://www.backblaze.com/cloud-storage/pricing)
- [Cloudinary plans](https://cloudinary.com/documentation/pricing)
- [Fly.io discontinued plans](https://fly.io/docs/about/discontinued-plans/)

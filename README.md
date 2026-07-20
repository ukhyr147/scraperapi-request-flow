# How Does ScraperAPI Work? A Plain-English Walkthrough of the Request Flow, Credit System, Proxy Rotation, and Plan Pricing (With First-Request Code Examples)

If you've ever tried to scrape a website at any real scale, you've probably run into the same wall everyone runs into. You write a clean little Python script, fire off a few hundred requests, and within an hour your IP is banned, Cloudflare is asking you to solve a CAPTCHA that doesn't even have a real answer, and your script is sitting there returning nothing but 403s. That's the moment most people go searching for something like "how does scraperapi work" — because they've heard there's a service that just makes this whole mess disappear, and they want to know if it's actually true before they hand over a credit card.

This article is that walkthrough. We'll follow a request from your keyboard all the way to the HTML coming back, look at how the proxy rotation and CAPTCHA handling actually function under the hood, untangle the credit multiplier system that catches almost every new user off guard, and then lay out every plan on the pricing page side by side so you can see exactly what you're paying for. No marketing fluff — just the mechanics, the math, and the trade-offs.

## What ScraperAPI Actually Is, In One Paragraph

ScraperAPI is a web scraping API. You hand it a URL and your API key, and it hands you back the HTML of that page — or, if you use one of its structured data endpoints, a parsed JSON object with the fields already extracted. The company was founded in 2018, is headquartered in Las Vegas, and according to its own about page processes around 36 billion API requests per month for over 10,000 customers including Deloitte, Sony, and Alibaba. The whole pitch is simple: you stop worrying about proxies, browsers, and CAPTCHAs, and ScraperAPI handles all of that infrastructure in the background. Whether that pitch holds up depends entirely on what you're scraping, which we'll get into. If you want to test it before reading further, you can grab 5,000 free credits (no card required) through 👉 [this signup link](https://www.scraperapi.com/?fp_ref=coupons).

## How Does ScraperAPI Work: The Request Flow Step by Step

Here's where most explanations get vague. Let's get concrete. When you ask "how does scraperapi work," what you're really asking is what happens in the seconds between your script calling the API and the HTML landing in your variable. The flow looks like this:

1. **You send a request to ScraperAPI's endpoint.** The base URL is `https://api.scraperapi.com`. You pass two required parameters: `api_key` (your account key) and `url` (the page you want to scrape). Optionally you add feature flags like `render=true` for JavaScript rendering, `country_code=us` for geotargeting, `premium=true` for residential proxies, or `session_number=123` to keep the same IP across multiple requests.

2. **ScraperAPI inspects the target URL and decides on a strategy.** Before any traffic leaves its servers, ScraperAPI looks at the domain. If it's Amazon, it knows to apply custom scraping logic and 5-credit pricing. If it's Google, it applies SERP logic and 25-credit pricing. If the domain is known to sit behind Cloudflare, DataDome, or PerimeterX, it preps the appropriate bypass mechanism. This is why the credit cost isn't a flat rate — the work involved varies wildly by target.

3. **The request is routed through a rotating proxy from a pool of 20 million+ IPs across 30+ countries.** Each request gets a fresh IP unless you've set a `session_number`. The pool mixes datacenter and residential proxies, with residential used as a fallback when datacenter IPs get blocked. ScraperAPI claims it automatically prunes slow proxies from the pool to keep latency down.

4. **CAPTCHAs and anti-bot challenges are handled automatically.** When the target site throws a CAPTCHA, ScraperAPI's backend attempts to solve it or retry through a different IP. You don't see any of this — you just get the final HTML back. For harder targets, this is where the bulk of the processing time goes.

5. **If you enabled `render=true`, a headless browser renders the page first.** JavaScript-heavy SPAs that load content via XHR need a real browser to execute that JS before the HTML is captured. That's why rendering costs an extra 10 credits — it's genuinely more expensive to run.

6. **ScraperAPI returns the HTML (or JSON) to you.** The whole thing is wrapped in a single HTTP response. The official recommendation is to set a 70-second timeout in your client, because hard targets can take that long under load.

That's the entire mechanics. The simplicity is the selling point — one endpoint, one API key, and the entire proxy/browsers/CAPTCHA stack is somebody else's problem.

## The Six Ways You Can Send Requests to ScraperAPI

A lot of "how does scraperapi work" articles stop at the API endpoint. That's a disservice, because the endpoint is just one of six integration paths, and which one you pick changes how your code looks:

- **Synchronous API endpoint** — `https://api.scraperapi.com`. The basic GET request path. Best for low-to-medium volume where you want the response immediately.

- **Async API endpoint** — `https://async.scraperapi.com`. For millions of requests fired off in bulk with results delivered to a webhook. Best for large-scale jobs where you don't want to hold connections open.

- **Proxy port method** — `http://scraperapi:APIKEY@proxy-server.scraperapi.com:8001`. Drop-in replacement for any existing code that already uses proxies. You don't rewrite anything — you just swap the proxy URL.

- **Structured Data Endpoints** — `https://api.scraperapi.com/structured/`. Pre-built parsers for Amazon, Google, Walmart, eBay, and Redfin that return clean JSON instead of raw HTML.

- **DataPipeline** — `https://datapipeline.scraperapi.com/api/projects`. The no-code option. Schedule scraping jobs, get results via webhook, never write a line of code. Note: DataPipeline uses a different (higher) credit schedule than the standard API.

- **Official SDKs** — Available for select languages, simplifying auth and parameter handling.

For most developers getting started, the synchronous API endpoint is the right first stop. You can always move to Async or DataPipeline once you outgrow it. 👉 [Start with a free account here](https://www.scraperapi.com/?fp_ref=coupons) and you'll get 5,000 credits for 7 days to test any of these paths.

## Behind the Scenes: Proxy Rotation, CAPTCHA Handling, and Anti-Bot Bypass

This is the part that actually answers "how does scraperapi work" in any meaningful way, because the request flow above is just plumbing. The real work is in the proxy and anti-bot infrastructure.

**Proxy rotation** is the foundation. ScraperAPI maintains a pool of over 20 million rotating IPs across 30+ countries, with at least 5 million residential IPs held in reserve. Every request gets a fresh IP by default. If you want to maintain a session — say, to log a sequence of page views that look like a real user — you pass `session_number=123` and the same IP will be reused for that session, expiring 15 minutes after the last request.

**CAPTCHA handling** is automatic and invisible. When the target throws a challenge, ScraperAPI's backend either solves it or retries through a different IP. You don't configure anything. The trade-off is that this is where request latency balloons on hard targets — independent benchmarks put ScraperAPI's average response time at around 5–7 seconds, with some protected domains taking 15+ seconds.

**Anti-bot bypass** is where the credit multipliers start biting. ScraperAPI detects when a target sits behind Cloudflare, DataDome, PerimeterX/Human, or Cloudflare Turnstile and automatically activates a bypass mechanism — at +10 credits per request per protection. You don't opt into this; it's automatic. Which means if you're scraping a Cloudflare-protected site with JavaScript rendering enabled, you're already burning 1 (base) + 10 (Cloudflare) + 10 (render) = 21 credits per successful request, before any other multipliers.

**Geotargeting** is country-level on the higher plans. The `country_code` parameter itself costs zero extra credits, but country-level geotargeting beyond US and EU is only available on the Business plan ($299/month) and above. So if you need to scrape as if from Brazil or Japan, you're already at the $299 tier.

## The Credit System: The Part Most Beginners Get Wrong

If you only read one section of this article, read this one. The credit system is the single most common source of "I signed up for 100,000 credits and they were gone in three days" complaints on Reddit and Capterra. Here's the actual math.

**Base credit costs by domain type:**

| Domain Category | Base Credits per Request | Examples |

| --- | --- | --- |

| Normal websites | 1 | Blogs, news sites, simple HTML |

| E-commerce | 5 | Amazon, eBay, Walmart |

| SERP (search engines) | 25 | Google, Bing |

| Social media | 30 | LinkedIn |

**Extra credit costs from feature flags:**

| Parameter | Extra Credits | Notes |

| --- | --- | --- |

| `render=true` (JS rendering) | +10 | All plans |

| `screenshot=true` | +10 | All plans |

| `premium=true` (residential proxy) | +10 | All plans |

| `ultra_premium=true` | +30 | Paid plans only |

| Cloudflare / DataDome / PerimeterX bypass | +10 each | Auto-detected |

| `premium=true` + `render=true` combined | **+25** | NOT +20 |

| `ultra_premium=true` + `render=true` combined | **+75** | NOT +40 |

That last row is the one that hurts. Combining features costs *more* than the sum of the individual costs. Ultra-premium proxy plus JavaScript rendering should logically be 30 + 10 = 40 credits, but ScraperAPI charges 75. This non-linear stacking is documented but easy to miss, and it's the primary reason credit consumption outpaces user expectations.

A few more things to know about credits before you commit:

- **Credits do NOT roll over.** Unused credits expire at the end of each billing cycle. No accumulation.

- **You're charged for 200 and 404 responses.** Both count as successful requests from ScraperAPI's perspective.

- **Cancelled requests are charged** if you cancel before the 70-second processing window completes.

- **Pay-As-You-Go is only on Scaling ($475/mo) and above.** Lower-tier users who exhaust credits mid-cycle are cut off until renewal.

- **DataPipeline uses a separate, higher credit schedule** — basic normal requests cost 6 credits in DataPipeline vs. 1 credit via the standard API.

The good news: ScraperAPI provides a Domain Multiplier tool in the dashboard and an API endpoint (`https://api.scraperapi.com/account/urlcost`) that lets you check the exact credit cost of any URL with any parameter combination *before* you run a job. Use it. Every response also includes a `sa-credit-cost` header showing what that specific request actually consumed.

## The Complete ScraperAPI Plan Lineup (All Plans, No Omissions)

Below is every plan currently listed on the ScraperAPI pricing page. Monthly prices are listed first, with annual billing (paid monthly) in parentheses where applicable.

| Plan | Monthly Price | Annual (per month) | API Credits | Concurrent Threads | Geotargeting | Pay-As-You-Go | 👉 Get Started |

| --- | --- | --- | --- | --- | --- | --- | --- |

| **Free** | $0 | — | 1,000 / month | 5 | No | No | 👉 [Start free](https://www.scraperapi.com/pricing/?fp_ref=coupons) |

| **Hobby** | $49 | $44.10 | 100,000 | 20 | US & EU only | No | 👉 [Choose Hobby](https://www.scraperapi.com/pricing/?fp_ref=coupons) |

| **Startup** | $149 | $134.10 | 1,000,000 | 50 | US & EU only | No | 👉 [Choose Startup](https://www.scraperapi.com/pricing/?fp_ref=coupons) |

| **Business** | $299 | $269.10 | 3,000,000 | 100 | Country-level (50+ countries) | No | 👉 [Choose Business](https://www.scraperapi.com/pricing/?fp_ref=coupons) |

| **Scaling** (most popular) | $475 | $427.50 | 5,000,000 | 200 | Country-level | Yes | 👉 [Choose Scaling](https://www.scraperapi.com/pricing/?fp_ref=coupons) |

| **Professional** | $975 | $877.50 | Higher volume | Higher | Country-level | Yes | 👉 [Choose Professional](https://www.scraperapi.com/pricing/?fp_ref=coupons) |

| **Advanced** | $1,975 | — | Higher volume | Higher | Country-level | Yes | 👉 [Choose Advanced](https://www.scraperapi.com/pricing/?fp_ref=coupons) |

| **Enterprise** | Custom | Custom | 5,000,000+ | 200+ | Country-level | Yes | 👉 [Contact Sales](https://www.scraperapi.com/pricing/?fp_ref=coupons) |

A few notes that the pricing page doesn't shout about:

- **Every new account gets a 7-day trial with 5,000 free credits**, no credit card required. This is on top of the permanent 1,000-credit/month free tier. Use those 5,000 credits to test your actual target sites before paying anything.

- **Annual billing knocks roughly 10% off** the monthly price across paid tiers.

- **Geotargeting beyond US and EU requires the Business plan ($299/month).** If your targets are geo-locked to specific countries, that's your floor.

- **Pay-As-You-Go kicks in at the Scaling plan ($475/month).** Below that, exhausting credits means you're cut off until renewal. You can set a spending cap on PAYG to avoid surprise bills.

- **Refund policy**: 7-day, no-questions-asked. Cancel any time from the dashboard.

If you're not sure which tier fits, the cheapest path is to 👉 [sign up for free](https://www.scraperapi.com/?fp_ref=coupons), run your actual target URLs through the API Playground or the `urlcost` endpoint, and extrapolate monthly credit burn before upgrading.

## How to Send Your First Request: Code Examples in Three Languages

Enough theory. Here's what "how does scraperapi work" looks like in actual code. These are minimal working examples using the synchronous API endpoint.

**Python (requests):**

python

import requests

target_url = 'https://www.example.com'

api_key = 'YOUR_API_KEY'

request_url = f'https://api.scraperapi.com?api_key={api_key}&url={target_url}'

response = requests.get(request_url, timeout=70)

print(response.text)



**cURL:**

bash

curl --request GET \

--url 'https://api.scraperapi.com?api_key=API_KEY&url=https://www.example.com'



**Node.js (node-fetch):**

javascript

import request from 'node-fetch';

const url = 'http://api.scraperapi.com/?api_key=API_KEY&url=https://example.com/';

request(url)

.then(response => console.log(response))

.catch(error => console.error(error));



**Same request with JavaScript rendering and US geotargeting:**

python

import requests

target_url = 'https://www.example.com'

api_key = 'YOUR_API_KEY'

request_url = f'https://api.scraperapi.com?api_key={api_key}&render=true&country_code=us&url={target_url}'

response = requests.get(request_url, timeout=70)

print(response.text)



Note the parameter ordering: ScraperAPI's documentation explicitly recommends putting all ScraperAPI parameters *before* the `url` parameter to avoid conflicts with query parameters that might already exist in the target URL. The 70-second timeout is also a hard recommendation from the docs — going shorter will tank your success rate on hard targets.

The proxy port method deserves a special mention because it's the path of least resistance if you already have scraping code that uses proxies. Instead of rewriting your code to call the API endpoint, you just configure your existing HTTP client to use `http://scraperapi:APIKEY@proxy-server.scraperapi.com:8001` as its proxy. ScraperAPI intercepts the request, forwards it to your target, handles rotation and CAPTCHAs, and returns the response. Same backend, zero code changes on your side.

## Where ScraperAPI Performs Well — and Where It Doesn't

Independent benchmarks (not ScraperAPI's own claims) paint a useful picture. The April 2026 Scrapeway benchmark tested ScraperAPI against a panel of common scraping targets. Results worth knowing:

| Target Site | Success Rate | Avg Speed | Cost per 1K (Business Plan) |

| --- | --- | --- | --- |

| Zillow | 100% | 10.5s | $0.49 |

| Etsy | 99% | 4.8s | $4.90 |

| Amazon | 98% | 6.5s | $2.45 |

| LinkedIn | 95% | 17.8s | $14.70 |

| Walmart | 93% | 11.4s | $2.45 |

| Indeed | 90% | 15.8s | $4.90 |

| StockX | 84% | 3.9s | $4.90 |

| Realtor.com | 12% | 11.8s | $0.49 |

| Instagram | 0% | — | — |

| Booking.com | 0% | — | — |

| Twitter/X | 0% | — | — |

Overall average success rate was around 62–63%, slightly above the industry average of 58–59%. The takeaway: ScraperAPI is genuinely strong on e-commerce (Amazon, Walmart, Etsy) and real estate (Zillow). It is dead on arrival for social media and travel aggregators. If your use case is Amazon product data or Google SERPs, it's a reasonable choice. If you need Instagram, Twitter/X, or Booking.com, you need a different tool.

There's also a 10-minute forced result cache on difficult targets, meaning time-sensitive data (live pricing, real-time stock levels) may be up to 10 minutes stale. And ScraperAPI's Terms of Service explicitly forbid scraping behind login walls — it can't handle form-filling, 2FA, or auth flows. If your target requires login, this is the wrong service regardless of plan.

## Practical Tips Before You Spend a Credit

If you've read this far and you're still trying to figure out whether ScraperAPI works for your specific case, here's the playbook:

1. **Start with the free tier and the 7-day trial (5,000 credits).** Test your actual target URLs, not just example.com. Document which need JavaScript rendering, which need premium proxies, and which trigger anti-bot bypasses.

2. **Use the Domain Multiplier tool and the `urlcost` endpoint** to calculate exact credit costs before running batch jobs. The math is non-intuitive — don't estimate.

3. **Disable premium features unless the target requires them.** ScraperAPI does NOT auto-enable `render=true` or `premium=true` — you have to set them explicitly. But domain-based multipliers (Amazon = 5, Google = 25) and anti-bot bypasses ARE automatic. Know the difference.

4. **Use the Structured Data Endpoints for Amazon and Google.** They cost more credits but save you building and maintaining a parser. For unsupported sites, weigh whether building your own parser with 1-credit standard requests is worth the dev time.

5. **Monitor the dashboard daily for the first month.** There are no proactive usage alerts — no email when credits are running low. You have to check manually. Analytics history is limited to 2 weeks on Hobby/Startup and 6 months on Business+.

6. **Set a 70-second timeout in your client.** Going shorter will hurt success rates on hard targets. Going longer rarely helps.

7. **If you're on Hobby, Startup, or Business and you exhaust credits mid-cycle, you're cut off.** Either upgrade or wait. Only Scaling ($475/mo) and above get Pay-As-You-Go.

## Who Should Actually Use ScraperAPI

After all the research, here's the honest breakdown:

**ScraperAPI is a good fit if:**

- You have a developer or engineering team that writes Python, Node, or similar.

- You need to scrape 100K+ pages per month programmatically.

- Your targets are well-supported: Amazon, Google, Walmart, Zillow, Etsy, eBay.

- You want structured JSON output for those supported sites without maintaining parsers.

- You need country-level geotargeting and can afford the Business plan.

**ScraperAPI is the wrong tool if:**

- You don't write code. The entire product is API-based; there's no point-and-click interface for non-technical users (DataPipeline is no-code but still requires understanding scraping concepts).

- You need to scrape Instagram, Twitter/X, or Booking.com. Success rates are 0%.

- You need to scrape behind login. It's against the ToS and the service can't handle it.

- You need real-time data with sub-10-minute freshness on protected targets. The forced cache makes this unreliable.

- You're price-sensitive and scraping hard targets. The credit multipliers can push effective cost to $36+ per 1,000 requests on the Hobby plan when ultra-premium proxy and JS rendering are both required.

The 7-day free trial with 5,000 credits is the right way to answer this question for your specific use case. Test before you commit — the math will tell you very quickly whether ScraperAPI works for you. 👉 [Grab the free trial here](https://www.scraperapi.com/?fp_ref=coupons).

## Frequently Asked Questions

**Is ScraperAPI free?**

Yes, partially. There's a permanent free tier of 1,000 API credits per month with 5 concurrent connections. New accounts also get a 7-day trial with 5,000 credits and no credit card required. After the trial, you drop to the 1,000/month free tier unless you upgrade. Note that ultra-premium proxies are not available on the free tier.

**How does ScraperAPI's credit system work?**

Every request consumes API credits. The base cost depends on the domain (1 for normal sites, 5 for e-commerce, 25 for SERPs, 30 for LinkedIn). Feature flags add credits: +10 for JavaScript rendering, +10 for premium proxies, +30 for ultra-premium proxies, +10 each for anti-bot bypasses (Cloudflare, DataDome, PerimeterX). Combining `ultra_premium=true` with `render=true` costs 75 credits per request — not the 40 you'd expect from adding the individual costs. Credits don't roll over month to month.

**Does ScraperAPI only charge for successful requests?**

Mostly. You're charged for HTTP 200 and 404 responses, and for any request you cancel before the 70-second processing window completes. Other failure statuses (403, 500, etc.) are not charged.

**Can ScraperAPI scrape sites that require login?**

No. ScraperAPI supports session persistence via `session_number`, but its Terms of Service explicitly forbid scraping behind login walls. It cannot handle form-filling, two-factor authentication, or complex auth flows.

**Which ScraperAPI plan should I pick?**

For testing: the free tier plus 7-day trial. For low-volume personal projects: Hobby ($49/mo, 100K credits). For small teams doing real scraping: Startup ($149/mo, 1M credits). For production workloads needing country-level geotargeting: Business ($299/mo, 3M credits). For high-volume with Pay-As-You-Go protection: Scaling ($475/mo, 5M credits). For anything above 5M credits/month: Professional, Advanced, or Enterprise — talk to sales.

**What's the refund policy?**

7-day, no-questions-asked. Cancel any time from the dashboard and contact support for the refund.

**Does ScraperAPI have an affiliate or discount program?**

Yes — promo codes circulate via affiliate partners (the link in this article routes through one). The exact discount varies by partner and isn't always publicly listed; the safest way to capture whatever current offer is attached is to 👉 [use the affiliate signup link](https://www.scraperapi.com/?fp_ref=coupons), which automatically applies any associated coupon at checkout.

**How fast is ScraperAPI?**

Independent benchmarks put average response time at around 5–7 seconds across all targets, with protected domains taking 15+ seconds. ScraperAPI recommends a 70-second timeout in your client to avoid cutting off slow-but-successful requests. For real-time applications where sub-second latency matters, scraping APIs in general (not just ScraperAPI) are usually the wrong tool.

**Does ScraperAPI support JavaScript rendering?**

Yes, via `render=true`. It costs +10 credits per request (or +25 when combined with `premium=true`, or +75 when combined with `ultra_premium=true`). The rendering uses a headless browser to execute JavaScript before capturing the HTML, which is necessary for SPAs and any site that loads content via XHR.

---

If you came here trying to understand how ScraperAPI works under the hood, that's the whole picture: one endpoint, an API key, a 20-million-IP rotating proxy pool, automatic CAPTCHA handling, optional JavaScript rendering, and a credit system that scales cost based on how hard your target is to scrape. The mechanics are simple. The math is the part that bites. Run your real targets through the free trial first, check the `urlcost` endpoint for actual credit costs, and let the numbers make the decision for you. 👉 [Start the free trial](https://www.scraperapi.com/?fp_ref=coupons) and you'll have your answer within the 5,000 credits.

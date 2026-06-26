# Puppeteer Avoid Detection: Why navigator.webdriver Isn't Enough Anymore, How Stealth Plugins Actually Work, and When to Just Use an API Instead (Full Code + Pricing Breakdown)

If you've landed on this page, you've probably already hit the wall: your Puppeteer script worked perfectly on your laptop, then got blocked the second it touched a real target site. Maybe you saw a CAPTCHA. Maybe the page just returned empty HTML. Maybe you got a flat-out 403.

Welcome to the bot detection arms race. It's been going on for years, and in 2026 it's more automated — on both sides — than ever before. This guide walks through exactly how sites catch headless Puppeteer, how to patch the obvious leaks yourself, where that approach quietly runs out of road, and what a managed scraping API actually buys you when you'd rather not maintain a stealth stack forever.

## Why "Avoid Detection" Is Even a Thing for Puppeteer

Puppeteer is fantastic at automating Chrome. The problem is that automated Chrome doesn't behave *exactly* like a human-driven Chrome, and modern anti-bot systems are built specifically to spot the difference.

The most basic tell is also the oldest one: when Chrome is launched through the DevTools Protocol (which is exactly what Puppeteer, Playwright, and Selenium all do under the hood), the browser sets `navigator.webdriver` to `true`. Every serious anti-bot system checks this first. It's a single boolean, and it's the first thing any detection script looks at.

But that's just the entry point. Once a site decides to look closer, headless Chrome gives off a whole cluster of secondary signals: an empty plugins list, incorrectly set language values, missing Chrome-specific objects like `window.chrome.runtime`, and a default color depth that real users rarely have. None of these alone is damning, but stacked together they paint a pretty obvious picture of "this is not a person."

And it doesn't stop at JavaScript-readable properties. Some detectors go a layer deeper and check for leftover artifacts from the Chrome DevTools Protocol itself — which is exactly why tools like `undetected-chromedriver` exist, patching out those CDP fingerprints specifically.

## How Puppeteer Actually Gets Caught: The Full Stack of Signals

It helps to think of detection in layers, because that's how anti-bot vendors actually built it.

**Layer 1 — The obvious flags.** `navigator.webdriver`, the `HeadlessChrome` string in the user agent, and the automation banner Chrome shows by default. These are trivial to patch and most scrapers fix them on day one.

**Layer 2 — Environment inconsistencies.** Modern anti-bot platforms — Cloudflare Turnstile, Akamai Bot Manager, DataDome, PerimeterX (now HUMAN), and Kasada — combine JavaScript environment analysis, hardware fingerprinting, network profiling, and behavioral biometrics rather than relying on any single check. A patched `navigator.webdriver` value means nothing if your WebGL renderer, your screen resolution, and your timezone don't agree with each other.

**Layer 3 — Behavior.** Even a perfectly faked fingerprint can be caught by *how* the session behaves. Detection systems track mouse movement, scroll depth, click timing, typing rhythm, and navigation flow — and if every session moves in perfectly straight lines or completes a process far faster than a human ever could, that consistency itself becomes the tell.

**Layer 4 — Network-level signals.** This is the one most tutorials skip. Even with a flawless browser fingerprint, sites can still block based on whether the session's network behavior matches its claimed identity — and a datacenter IP making thousands of requests a minute is its own giveaway, independent of anything happening in the browser.

## Patching It Yourself: puppeteer-extra-plugin-stealth

The community's answer to Layer 1 and most of Layer 2 is `puppeteer-extra-plugin-stealth` — by far the most popular stealth layer in the Node.js automation ecosystem. It's not one trick; it bundles 11 standalone evasion modules that patch browser fingerprints before any site script runs.

Installing it is simple:

bash
npm install puppeteer-extra puppeteer-extra-plugin-stealth


And using it is just a few lines on top of your existing Puppeteer setup:

javascript
const puppeteer = require('puppeteer-extra');
const StealthPlugin = require('puppeteer-extra-plugin-stealth');
puppeteer.use(StealthPlugin());

async function scrapeWithProxy() {
  const browser = await puppeteer.launch({
    headless: true,
    args: [
      '--proxy-server=http://proxy-host:proxy-port',
      '--no-sandbox',
    ]
  });
  const page = await browser.newPage();

  // For authenticated proxies
  await page.authenticate({
    username: 'proxy-username',
    password: 'proxy-password'
  });

  await page.goto('https://example.com');
  console.log(await page.title());
  await browser.close();
}

scrapeWithProxy();


A quick manual patch for the most basic flag, if you want to see what's happening under the hood before reaching for a plugin:

javascript
await page.evaluateOnNewDocument(() => {
  Object.defineProperty(navigator, 'webdriver', { get: () => undefined });
});


The honest numbers on how well this works: the project itself reports a 90 to 95 percent success rate on public bot-detection test pages. That's a solid baseline. But the same source is candid about where it falls short — stealth can still get flagged on platforms like Google Meet because of behavioral analysis, and effectiveness can drop below 70 percent on interactive web apps. There's also a forward-looking note worth flagging as a projection rather than a confirmed fact: some sources expect browser vendors' own headless-mode changes to gradually erode stealth-plugin effectiveness on JavaScript-heavy single-page apps over time.

> **The plugin fixes fingerprinting. It does not fix your IP.** IP tracking is a primary detection vector, and stealth patches JavaScript signals but doesn't rotate addresses — which means a stealth-patched browser hammering a target from one datacenter IP is still trivially rate-limited or blocked.

## Where Self-Maintained Stealth Starts to Hurt

This is the part most "just install the plugin" tutorials gloss over. Stealth isn't a one-time fix — it's a maintenance commitment. Once you rely on it in production, you inherit an ongoing job: you're no longer just taking screenshots, you're maintaining a stealth stack that has to keep pace with whatever anti-bot vendors change next.

In practice, that stack usually ends up needing four separate things working in concert:

1. **Fingerprint patching** (what the stealth plugin handles)
2. **Residential or rotating proxies**, since residential proxies carry better trust scores than datacenter proxies for avoiding detection
3. **CAPTCHA solving**, for the challenges that get through anyway
4. **Behavioral realism** — randomized delays, mouse paths, scroll patterns

Building and babysitting all four yourself is a legitimate option if scraping is core to your product. But for most teams — devs who need clean data to ship a feature, analysts pulling competitor pricing, researchers gathering public data — that's a lot of plumbing to maintain for a means, not an end.

This is the point where a managed scraping API earns its keep: it folds proxy rotation, JS rendering, and anti-bot bypassing into a single request, so you stop maintaining a stealth stack and go back to writing the script that actually does something with the data.

## What a Managed API Changes in Your Puppeteer Workflow

ScraperAPI is one of the more established names here — founded in 2018 specifically to handle proxy management, headless browser setup, and CAPTCHA solving behind a single API call. The pitch is straightforward: instead of your own Puppeteer instance fighting a detection system directly, you send the target URL to the API, and it handles the proxy rotation, the rendering, and the bypassing on its end.

In practice, that swaps your stealth-patched `page.goto()` call for something like this:

javascript
const axios = require('axios');

async function scrapeViaAPI(targetUrl) {
  const response = await axios.get('https://api.scraperapi.com', {
    params: {
      api_key: 'YOUR_API_KEY',
      url: targetUrl,
      render: true // enables JS rendering for dynamic pages
    }
  });
  return response.data;
}


No `puppeteer-extra`, no manually wiring up proxy credentials, no separate CAPTCHA-solving service to bolt on. The trade is fairly direct: you give up some fine-grained control over the browser session in exchange for not having to keep that stealth stack patched every time a vendor changes their detection logic.

What's actually included on the API side, per ScraperAPI's current feature list: JS rendering, premium residential and mobile IP pools, automatic CAPTCHA and anti-bot detection handling, custom session support, desktop and mobile user agents, automatic retries, unlimited bandwidth, and a 99.9% uptime guarantee — all bundled into every plan rather than sold as separate add-ons.

## Full Pricing Breakdown: Every ScraperAPI Plan, Side by Side

Here's where it's worth being precise, because credit costs vary a lot by target. A standard page costs 1 credit — but Amazon costs 5, Google and Bing (including subdomains) cost 25, and LinkedIn costs 30. Sites sitting behind Cloudflare, Datadome, or PerimeterX add 10 credits per request on top of the base cost for the bypass itself. That math matters more than the headline credit number when you're sizing a plan.

Every plan below includes the full feature set — JS rendering, premium proxies, JSON parsing, custom headers, anti-bot bypassing, and the DataPipeline no-code tool. The differences are credits, concurrency, geotargeting scope, and support tier.

| Plan | Monthly Price | Annual Price (10% off) | API Credits | Concurrent Threads | Geotargeting | Buy Link |
|---|---|---|---|---|---|---|
| **Hobby** | $49/mo | $44.10/mo | 100,000 | 20 | US & EU only | [ Start the Hobby plan](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Startup** | $149/mo | $134.10/mo | 1,000,000 | 50 | US & EU only | [ Start the Startup plan](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Business** | $299/mo | $269.10/mo | 3,000,000 | 100 | Global | [ Start the Business plan](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Scaling** (most popular) | $475/mo | $427.50/mo | 5,000,000 | 200 | Global | [ Start the Scaling plan](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Professional** | $975/mo | $877.50/mo | 10,500,000 | 300 | Global | [ Start the Professional plan](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Advanced** | $1,975/mo | $1,777.50/mo | 21,500,000 | 500 | Global | [ Start the Advanced plan](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Enterprise** | Custom | Custom | 22,000,000+ | 500+ | Global | [ Talk to sales about Enterprise](https://www.scraperapi.com/pricing/?fp_ref=coupons) |

A few notes the pricing page itself flags that matter before you commit:

- Unused credits **do not roll over** between billing cycles — they reset on renewal.
- Scaling, Professional, Advanced, and Enterprise plans get **Pay-As-You-Go** access once you hit your credit limit, at a fixed per-credit rate with a spending cap you set yourself. Hobby, Startup, and Business plans instead prompt an upgrade or a custom plan once credits run out.
- There's a **7-day, no-questions-asked refund policy** if a plan turns out not to fit.
- Annual billing knocks a flat 10% off every tier — the only sitewide discount currently posted on the official pricing page.

If you want to test the waters first: new signups get a 7-day trial with 5,000 free API credits, no credit card required, plus a separate free tier offering 1,000 credits a month and up to 5 concurrent connections for ongoing light testing. That's enough room to point a few real Puppeteer-style scraping jobs at it before deciding whether to upgrade.

> A word on coupon codes: a lot of "50% off ScraperAPI" claims circulating on coupon-aggregator sites don't actually activate at checkout. The only sitewide discount confirmed directly on the official pricing page right now is the 10% reduction for annual billing — worth knowing before you go hunting for a bigger code that may not exist.

[👉 Compare all ScraperAPI plans and start your free trial](https://www.scraperapi.com/?fp_ref=coupons)

## Self-Built Stealth vs. Managed API: A Practical Comparison

| | Puppeteer + Stealth Plugin (DIY) | ScraperAPI (Managed) |
|---|---|---|
| Setup time | Minutes to install, longer to tune | Minutes — one API call |
| Fingerprint patching | Manual, via evasion modules | Handled server-side |
| Proxy rotation | You source and rotate proxies yourself | Built-in residential/mobile IP pool |
| CAPTCHA handling | Needs a separate solving service | Included automatically |
| Ongoing maintenance | You patch as detection methods evolve | Vendor maintains it |
| Cost model | Free (plus proxy/CAPTCHA service costs) | Credit-based subscription |
| Control over browser session | Full control | Less granular, but less to manage |
| Best for | Teams where scraping infra *is* the product | Teams that need the data, not the infra |

Neither column is universally "better" — it depends on whether maintaining a detection-evasion stack is something your team wants to own long-term, or something you'd rather pay someone else to keep current.

## A Realistic Combined Approach

For a lot of real projects, the answer isn't strictly one or the other. A common pattern:

1. Use Puppeteer with the stealth plugin for **simple, low-stakes targets** — internal tools, sites without aggressive bot protection, or anything where occasional blocks aren't costly.
2. Route requests to **a target with serious anti-bot tech** — Cloudflare, DataDome, Akamai-protected pages — through a managed API call instead of fighting it with your own stack.
3. Reserve **fully custom infrastructure** (residential proxy contracts, dedicated CAPTCHA-solving, behavioral simulation) for the handful of targets where neither of the above is enough and the data is valuable enough to justify the engineering cost.

Testing which bucket a target falls into is straightforward — running your script against public fingerprint-test pages before and after enabling stealth will show you immediately whether the basic patches are holding, and whether the target needs more than that to begin with.

## FAQ

**Does the stealth plugin guarantee I won't get blocked?**
No. It addresses fingerprinting-level detection well — strong results on public test pages — but behavioral analysis and network-level signals (IP reputation, request rate) sit outside what the plugin alone can fix.

**Do I still need proxies if I'm using the stealth plugin?**
Yes, for anything beyond light, occasional use. Fingerprint patching and IP rotation solve different problems — one prevents the browser from looking automated, the other prevents the *traffic pattern* from looking automated.

**Is `puppeteer-extra-plugin-stealth` actively maintained?**
It remains one of the standard tools in the Node.js scraping ecosystem and continues to be updated, though like any cat-and-mouse tool it can lag behind the newest detection methods on the toughest targets.

**Will a managed API like ScraperAPI bypass every anti-bot system?**
No tool — DIY or managed — guarantees 100% success against every target, especially ones layering in heavy behavioral biometrics. What a managed API changes is who's responsible for keeping the bypass techniques current.

**What's the cheapest way to test ScraperAPI before committing to a paid plan?**
[👉 Claim the 7-day free trial with 5,000 credits](https://www.scraperapi.com/?fp_ref=coupons) — no card required — or use the standing 1,000-credit free tier for ongoing light testing.

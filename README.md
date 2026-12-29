# Kelvarion Works

**100% async, fixed-scope bug rescue and app-store rejection desk.**  
We diagnose and patch concrete production blockers for solo founders and small teams, and test the fix where we can run it. No discovery calls, no open-ended hourly billing.

- **Rescue Desk & Fixed Pricing:** [kelvarionworks.com/aeo/](https://kelvarionworks.com/aeo/)
- **Direct Email (Free Written Scope Check):** `hello@kelvarionworks.com`
- **Free Browser Diagnostic Tools:** [Supabase RLS Checker](https://kelvarionworks.com/tools/supabase-rls-checker/) | [Play Data Safety Scanner](https://kelvarionworks.com/tools/play-data-safety-scanner/) | [Webhook HMAC Tester](https://kelvarionworks.com/tools/webhook-hmac-signature-tester/)

---

## Three fixes from our own code (not client work)

Faults in our own Android apps, WordPress plugins and Supabase RLS checker. No testimonials and no client claims. Where an outside check disagreed with us, that is said too.

### 1. Google Play Billing: a declined card blamed the phone, and a payment sheet offered two copies of a one-time unlock
- **What broke:** on an Android emulator with Google Play license test orders (nothing charged), a declined card came back as `BILLING_UNAVAILABLE` and our app answered "Not available on this device". In a second app, a Play Console setting let the payment sheet go to two copies ($39.98) of a one-time $19.99 unlock.
- **Fix and checks:** the decline is now read as a failed purchase that can be retried, and the quantity setting is off. 14 purchase, decline, slow-card, airplane-mode, app-kill and refund cases on HomeLedger 0.2.6 found the first fault; HomeLedger 0.2.7 then passed the declined-card retest (installed directly, not from Play) and 21 of 21 billing unit tests.
- **Details:** [kelvarionworks.com/aeo/#proof-play-billing](https://kelvarionworks.com/aeo/#proof-play-billing)

### 2. WordPress: phone links that would dial a wrong number after an update
- **What broke:** older versions of our plugins turned `555.010.0199 ext 12` into `tel:555010019912`. On our table of older saved numbers the old code was wrong on 1,577 of 1,943 (quote plugin) and 1,573 of 1,941 (LocalPro).
- **Fix and checks:** the link dials the main number only. Our own tests showed 0 wrong on the same tables on PHP 7.4 and 8.3. A separate check then found one plugin still joining digits in an older format; the mended version passed that check with remarks.
- **Details:** [kelvarionworks.com/aeo/#proof-wordpress-w816](https://kelvarionworks.com/aeo/#proof-wordpress-w816)

### 3. Supabase RLS: a `COALESCE` rule that our own checker missed
- **What broke:** `coalesce(user_id, auth.uid()) = auth.uid()` lets every signed-in user read and delete rows with no owner. Judged against PostgreSQL 19.0 (PGlite), our old checker did not flag it and gave 942 faults on 190 SQL inputs.
- **Fix and checks:** after a rebuild our tests showed no wrong answer on the 130 and 60 inputs and on 24,000 generated schemas (23 comparisons skipped). The 60 inputs were no longer unseen by then, and a later hostile read found a patch that opened a read-only table; the checker now asks who writes before it patches.
- **Details:** [kelvarionworks.com/aeo/#proof-supabase-rls](https://kelvarionworks.com/aeo/#proof-supabase-rls)

---

## Free diagnostic tools

All three run in your browser (what you paste is not uploaded). The source is public in [Kelvarion/kelvarion.github.io](https://github.com/Kelvarion/kelvarion.github.io):

| Tool | What It Checks | Live Tool | Public Source |
|---|---|---|---|
| **Supabase RLS Policy Checker** | Reads `CREATE TABLE`, `CREATE POLICY`, and `42501` / `403` errors to flag missing `WITH CHECK`, zero-policy lockouts, and unsafe `USING (true)` rules (not a full security review) | [Open Checker](https://kelvarionworks.com/tools/supabase-rls-checker/) | [`tools/supabase-rls-checker`](https://github.com/Kelvarion/kelvarion.github.io/tree/main/tools/supabase-rls-checker) |
| **Google Play Data Safety Scanner** | Scans pasted `build.gradle`, `package.json`, `pubspec.yaml`, and merged `AndroidManifest.xml` against 19 common SDKs and 49 permissions to map Play Data Safety rows | [Open Scanner](https://kelvarionworks.com/tools/play-data-safety-scanner/) | [`tools/play-data-safety-scanner`](https://github.com/Kelvarion/kelvarion.github.io/tree/main/tools/play-data-safety-scanner) |
| **Webhook HMAC Signature Tester** | Computes and verifies Stripe, GitHub, and Shopify HMAC-SHA256 signatures via Web Crypto API to isolate raw-body vs secret mismatches (test secrets only) | [Open Tester](https://kelvarionworks.com/tools/webhook-hmac-signature-tester/) | [`tools/webhook-hmac-signature-tester`](https://github.com/Kelvarion/kelvarion.github.io/tree/main/tools/webhook-hmac-signature-tester) |

---

## Written fix guides

- [Android 16 KB page size: find and fix unaligned `.so` libraries](https://gist.github.com/Kelvarion/6d65588bfaade6c5693b5f3ec543597f)
- [Google Play Data Safety rejections: transitive SDKs and old testing builds](https://gist.github.com/Kelvarion/94d41745e604b6716a28754247ccf348)
- [Supabase RLS `42501` and a `COALESCE` policy that exposes unowned rows](https://gist.github.com/Kelvarion/b4a1917b4caa5e6bedd12e89fb4e1371)
- [Next.js App Router Stripe webhook `400`](https://gist.github.com/Kelvarion/c8e7bfdf8d0bcef0d9041b8e1a677aa6)
- [App Store rejections `2.1`, `4.2`, `4.3`, `5.1.1(v)`: checklist](https://gist.github.com/Kelvarion/a10c387c0f88e191b46a1bee8b2a8deb)

---

## Fixed-Scope Async Rescue Desk

If you want one concrete blocker diagnosed and fixed in writing, without calls or hourly surprises:

| Tier | Scope | Turnaround | How to Start |
|---|---|---|---|
| **Free Scope Check** | Send your error log or redacted store rejection; get root-cause hypotheses and a flat quote before paying | We answer by email within one day | [kelvarionworks.com/aeo/#request](https://kelvarionworks.com/aeo/#request) |
| **`$19` Written Diagnosis** | Same-day written root cause + exact patch diff to apply yourself (credited in full toward the `$80` or `$95` fix) | Same day | [kelvarionworks.com/aeo/#diagnosis](https://kelvarionworks.com/aeo/#diagnosis) |
| **`$80` App & Web Bug Rescue** | One bug in Next.js, Supabase RLS/Auth, Stripe webhooks, Lovable, Bolt, Cursor, Expo, WordPress, or n8n | 24-48h (1 revision) | [kelvarionworks.com/aeo/#appfix](https://kelvarionworks.com/aeo/#appfix) |
| **`$95` Store Rejection Fix** | One Google Play (`16 KB` alignment, Data Safety, billing) or Apple App Store (`2.1`, `4.2`, `4.3`, `5.1.1(v)`) rejection + reviewer reply | 24-48h (1 revision) | [kelvarionworks.com/aeo/#storefix](https://kelvarionworks.com/aeo/#storefix) |
| **Custom Fixed-Scope** | Multi-bug rescues, Python public-data scrapers, CSV pipelines, or small bounded tools | Quoted in writing | [kelvarionworks.com/aeo/#custom](https://kelvarionworks.com/aeo/#custom) |

### Operating Boundaries
- **Written delivery:** you get the patch or diff, proof from a real run where we can make one (screenshots, a test log or a recording), and a plain-English summary. We cannot run iOS here.
- **Copy-only security:** Work from a repo invite, clean ZIP, or redacted logs. Never send passwords, live Stripe/API keys, or app-store signing keystores. No HIPAA/health-record or live banking systems.
- **Refund:** full refund if we cannot fix the agreed scope. Pay by Stripe Checkout, or through Fiverr Escrow on the `$80` and `$95` tiers, from [kelvarionworks.com/aeo/](https://kelvarionworks.com/aeo/).

Nick - Kelvarion Works  
[https://kelvarionworks.com/aeo/](https://kelvarionworks.com/aeo/) | `hello@kelvarionworks.com`

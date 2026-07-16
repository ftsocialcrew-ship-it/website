# Professional Website Audit — divyavguptaa.com

**Client:** Divya V Guptaa — Consultant Clinical Psychologist, Continental Hospitals, Gachibowli, Hyderabad
**Site:** https://www.divyavguptaa.com/ (WordPress on Hostinger, per this repo's sync setup)
**Audit date:** 16 July 2026
**Prepared as:** Agency-style audit — UX/UI · IA · CRO · Technical SEO · Performance · Accessibility · Content

---

## ⚠️ Audit Scope & Data-Access Notice (read first)

This audit environment's network policy **blocks all direct access to the live site** (the gateway
rejects connections to `divyavguptaa.com`, and general web fetching — including archive.org and
proxy readers — is also blocked). The repository's `Pull site files from Hostinger` GitHub Action
could substitute for live access, but **GitHub Actions is currently not enabled on this repository**
(the workflow file exists on the default branch, yet GitHub reports zero registered workflows and
returns 404 on dispatch).

Therefore this document is split honestly into:

- **Part A — Verified findings** from public data (search indexes, LinkedIn, Practo, Continental
  Hospitals, Justdial, Meddco, MediBuddy listings). These are real, actionable today.
- **Part B — Full recommended blueprints** (site structure, header, footer, CRO funnel, schema,
  content plan, action plan). These are complete deliverables tailored to a clinical-psychologist
  personal brand and can be implemented regardless of the site's current state.
- **Part C — On-site verification checklist** to complete once access is restored. No scores or
  "findings" are invented for things that could not be observed.

### How to unblock full access (do either one)

1. **Enable the Hostinger sync (recommended — gives full source-code audit):**
   - GitHub → repo **Settings → Actions → General** → allow actions to run.
   - **Settings → Secrets and variables → Actions** → add secret `SSH_PASSWORD` (the Hostinger
     SSH password for `u851088512`).
   - **Actions tab → "Pull site files from Hostinger" → Run workflow** (default `public_html`).
   - The full site lands in `site/` in this repo; a follow-up session can then audit the actual
     theme, plugins, HTML output, image weights, and generate fixes as code.
2. **Or relax the Claude Code environment network policy** (claude.ai/code → environment settings)
   to allow `divyavguptaa.com` / general web access, then re-run the audit for live-render checks
   (Core Web Vitals, mobile nav, forms, etc.).

---

# PART A — Verified Findings (from public data)

## A1. Search visibility is critically weak 🔴

A `site:divyavguptaa.com` search surfaces **no indexed pages** — the domain does not appear in
results even for its own brand queries; searches for "Divya Gupta psychologist" return Practo,
Continental Hospitals, Justdial, Lybrate, and LinkedIn instead of the website.

**Implications:** the site is currently contributing near-zero organic traffic. Either it is not
indexed (no/blocked sitemap, `noindex`, new domain never submitted) or it is so thin that it ranks
below every third-party directory carrying the same name.

**Actions (verify + fix):**
- Register the domain in **Google Search Console** (and Bing Webmaster Tools); check the Pages
  report for "Discovered / Crawled – currently not indexed" and any `noindex` flags.
- Confirm `https://www.divyavguptaa.com/robots.txt` is not blocking crawlers and that an XML
  sitemap exists and is submitted.
- In WordPress: **Settings → Reading → "Discourage search engines" must be unchecked** (a very
  common cause of exactly this symptom on new Hostinger WP installs).

## A2. Brand/NAP inconsistency across the web 🔴

Public listings use at least four name variants: **"Divya V Guptaa"** (LinkedIn, domain),
**"Ms. Divya Gupta"** (Continental Hospitals, Practo), **"Dr. Divya Gupta"** (HexaHealth, Justdial,
MediBuddy, Meddco — note: "Dr." may be inaccurate for a psychologist with a Professional Diploma /
M.A. credential and can create compliance risk), and clinic listing **"Divya V Guptaa Clinic,
Gachibowli"** (Practo).

**Implications:** Google's entity graph is fragmented — reviews, citations, and authority are
split across variants, and the unusual domain spelling (`divyavguptaa`) means misspelled brand
searches leak to the many other "Divya Gupta" sites (divyagupta.co.in, divyagupta.com,
divyakgupta.com, etc.).

**Actions:**
- Pick ONE canonical brand string (recommend **"Divya V Guptaa — Clinical Psychologist,
  Hyderabad"**) and align every profile (Practo, Justdial, LinkedIn, Google Business Profile,
  Continental page where possible).
- Correct third-party "Dr." titles where the credential doesn't support it.
- Create/claim a **Google Business Profile** for "Divya V Guptaa Clinic" with the website URL,
  phone `072071 00340`, and Gachibowli address.
- Add `sameAs` schema on the site linking every legitimate profile (see Part B6) so Google merges
  the entity.

## A3. Strong off-site assets are not being funneled to the site 🟡

Verified public assets: 15+ years' experience; credentials (Professional Diploma in Clinical
Psychology, M.A. Psychology, MBA-HR, Certified Career Counsellor – UCLA); evidence-based methods
(CBT, DBT, MET, EFT, couples counseling, PMT); Continental Hospitals affiliation; Practo profile
with booking + video consults; press/video snippets on Continental's Facebook; corporate-workshop
offering; phone 7207100340.

This is excellent raw E-E-A-T material — but it lives on third-party pages. The website should be
the hub that consolidates it (bio with credentials, "As featured at Continental Hospitals",
embedded Practo reviews/booking, workshop page), with each directory profile linking back.

---

# PART B — Recommended Blueprints (full deliverables)

## B1. Website Structure — Recommended IA & Sitemap

A solo-practitioner therapy site converts best with a **flat, 2-click architecture**: every
money page reachable from the header, every condition page one level under Services.

### Recommended structure diagram

```
Home
├── About
│   ├── Credentials & Approach (can be sections, not pages)
│   └── Media / Press
├── Services  (hub page)
│   ├── Individual Therapy
│   │   ├── Anxiety & Stress
│   │   ├── Depression
│   │   ├── Trauma & PTSD
│   │   ├── OCD
│   │   └── ADHD & Autism (child/teen)
│   ├── Couples & Relationship Counseling
│   ├── Child, Teen & Parenting Support
│   ├── Psychological Assessments (IQ, personality, aptitude)
│   └── Corporate Workshops & EAP
├── How It Works  (first session, fees, confidentiality, online vs in-person)
├── Testimonials / Success Stories
├── Resources
│   ├── Blog (2 posts/month minimum)
│   ├── FAQs
│   └── Free downloads (self-help guides — lead magnets)
├── Contact / Book Appointment   ← primary conversion page
└── Legal: Privacy Policy · Terms · Disclaimer · Sitemap (footer only)
```

### Improved XML/HTML sitemap rules
- URL pattern: `/services/anxiety-therapy-hyderabad/` — keyword + city in slug, all lowercase,
  hyphenated, no dates, no `/index.php/` prefix (a common un-fixed WP permalink issue — verify).
- Max depth 2 (`/services/child/` deepest). No orphan pages: every page linked from either the
  header, the Services hub, or the footer.
- One XML sitemap (Rank Math / Yoast) submitted in GSC; exclude tag/author/attachment archives
  (classic WP duplicate-thin-content generators).

## B2. Header — Recommended Structure

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ [Logo: Divya V Guptaa │ Clinical Psychologist]   About  Services ▾  How It  │
│                                                  Works  Resources ▾ Contact │
│                                        [☎ 72071 00340]  [BOOK A SESSION ▸]  │
└─────────────────────────────────────────────────────────────────────────────┘
```

Spec:
- **Logo left**, links to Home; include the descriptor "Clinical Psychologist" — the name alone
  doesn't communicate the category.
- **≤ 6 top-level items.** Services is a dropdown listing the 5 service groups (never more than
  7 dropdown items). Resources dropdown: Blog, FAQs, Downloads.
- **One high-contrast CTA button** ("Book a Session"), visually distinct, far right — never a
  plain menu link. Phone number click-to-call (`tel:+917207100340`) beside it.
- **Sticky on scroll** (shrunk height), on mobile too — the CTA must remain visible.
- Mobile: hamburger with full-screen drawer; CTA and phone as fixed buttons inside the drawer
  AND a persistent bottom bar (`Call | WhatsApp | Book`) on mobile.
- Accessibility: real `<nav aria-label="Main">`, keyboard-operable dropdowns, visible focus
  states, 44×44 px touch targets.
- Common mistakes to remove if present (verify): social icons in the header (leaks visitors),
  "Home" as a menu item (logo covers it), duplicate CTAs with different labels, menu items that
  scroll-anchor on the homepage but 404 on inner pages.

## B3. Footer — Complete Professional Structure (priority deliverable)

### Visual wireframe

```
┌───────────────────────────────────────────────────────────────────────────────────────┐
│  ABOUT DIVYA V GUPTAA      QUICK LINKS      SERVICES              RESOURCES     CONTACT│
│  ─────────────────────     ───────────      ────────              ─────────     ───────│
│  Consultant Clinical       Home             Anxiety & Stress      Blog          Continental Hospitals,│
│  Psychologist with 15+     About            Depression Therapy    FAQs          Gachibowli, Hyderabad │
│  years' experience.        How It Works     Couples Counseling    Self-help     ☎ +91 72071 00340     │
│  Evidence-based therapy    Testimonials     Child & Teen Support  guides        ✉ hello@divyavguptaa.com│
│  (CBT · DBT · EFT) for     Contact          Psych. Assessments    Media/Press   Mon–Sat 10am–7pm      │
│  individuals, couples,     Book a Session   Corporate Workshops   Sitemap       [in][ig][fb][yt]      │
│  children & workplaces.                                                                               │
│                                                                                                       │
│  ┌─────────────────────────────────────────────────────────────────────────┐   [ BOOK A SESSION ▸ ]  │
│  │ 📩 Get monthly mental-wellness tips   [ email address…  ] [ Subscribe ] │                          │
│  └─────────────────────────────────────────────────────────────────────────┘                          │
├───────────────────────────────────────────────────────────────────────────────────────┤
│ © 2026 Divya V Guptaa. All rights reserved.   Privacy Policy · Terms & Conditions ·    │
│ Disclaimer · Sitemap        RCI Reg. No. XXXX (if applicable)                          │
└───────────────────────────────────────────────────────────────────────────────────────┘
   Floating, all pages:  [WhatsApp bubble ↗ wa.me/917207100340]      [↑ Back to top]
```

### Required elements checklist
| Element | Notes |
|---|---|
| ✔ Copyright | Auto-year via PHP/shortcode |
| ✔ Privacy Policy | Mandatory — the site collects contact-form data; DPDP Act 2023 (India) applies |
| ✔ Terms & Conditions | Include scope-of-service language |
| ✔ Disclaimer | **Critical for a mental-health site:** "not a substitute for emergency care" + crisis helpline numbers (Tele-MANAS 14416 / KIRAN 1800-599-0019) |
| ✔ Sitemap | HTML sitemap page linked in bottom bar |
| ✔ Contact page link | Plus full NAP in column 5 (must match GBP exactly) |
| ✔ Social links | LinkedIn, Instagram, Facebook, YouTube — `rel="noopener"`, open new tab |
| ✔ Newsletter | Single-field form; double opt-in; feeds the lead-nurture list |
| ✔ CTA button | "Book a Session" repeated in footer — last-chance conversion |
| ✔ WhatsApp button | Floating `wa.me/917207100340` with pre-filled text "Hi, I'd like to book a consultation" |
| ✔ Back-to-top | Floating, keyboard-focusable |
| + Trust strip | Credentials line: "M.A. Psychology · Prof. Diploma Clinical Psychology · Certified Career Counsellor (UCLA) · Consultant, Continental Hospitals" |

## B4. UX/UI — Standards & Severity Rubric

Apply this rubric during on-site verification (Part C); fixes below are the standards to hit:

| Area | Standard for this niche | Typical severity if missed |
|---|---|---|
| First-viewport clarity | Who / for whom / next step visible without scrolling: "Clinical Psychologist in Hyderabad — In-person & Online Therapy" + Book CTA | 🔴 |
| Typography | Max 2 families; body ≥ 16px/1.6; line length 60–75ch | 🟡 |
| Color | Calm palette (teal/sage/warm neutral), one accent reserved for CTAs only; 4.5:1 contrast | 🟡 |
| Imagery | Real photos of Divya (consulting room, headshot) over stock; faces build therapy trust | 🔴 |
| Whitespace | 80–120px section padding desktop / 48–64 mobile; one idea per section | 🟢 |
| Trust elements | Credentials strip under hero; hospital affiliation logo; review count | 🔴 |
| Mobile | Thumb-reachable CTAs, sticky bottom action bar, no horizontal scroll | 🔴 |
| Consistency | One button style, one card style, consistent icon set (Elementor sites drift here) | 🟡 |

## B5. CRO — Conversion Blueprint

**Primary conversion:** booked session (call, WhatsApp, or form). **Secondary:** newsletter/lead
magnet.

Funnel to implement:
1. **Hero CTA** "Book a Session" → Contact page with 3 equal options: Call · WhatsApp · Form
   (name, phone, preferred mode in-person/online, concern dropdown, consent checkbox — 5 fields
   max; every extra field costs ~5–10% completion).
2. **Service pages** end with a condition-specific CTA ("Struggling with anxiety? First session
   options →") + 2–3 relevant testimonials + FAQ block.
3. **Sticky mobile bar:** Call | WhatsApp | Book on every page.
4. **Trust stack near every CTA:** years of experience, hospital affiliation, "100% confidential",
   Practo rating.
5. **Lead magnet:** free PDF ("A 7-day stress-reset toolkit") gated by email → nurture sequence →
   consult offer. Captures the ~97% not ready to book today.
6. **Testimonials:** anonymized/initialed with consent (mandatory for therapy), mixed formats
   (text + Practo embed). Never fabricate.
7. **Corporate page** gets its own funnel: downloadable workshop brochure + "Request a proposal"
   form (B2B leads are high-value).
8. Measure: GA4 events for call clicks, WhatsApp clicks, form submits; monthly CRO review.

## B6. Technical SEO — Priority Fix List & Schema

Priority order (verify each, then fix):
1. 🔴 **Indexation** (see A1): GSC registration, remove `noindex`, submit sitemap, fix robots.txt.
2. 🔴 **One canonical host:** 301 `http`→`https` and non-www→`www` (or reverse); self-referencing
   canonicals on every page.
3. 🔴 **Titles/metas per page:** `Anxiety Therapy in Hyderabad | Divya V Guptaa` pattern —
   55–60 chars, unique, city included; meta descriptions 150–160 chars with a CTA.
4. 🔴 **Exactly one H1 per page** matching intent; logical H2/H3 under it (page-builder sites
   routinely ship 0 or 3 H1s — verify).
5. 🔴 **Schema (JSON-LD)** — sitewide `Psychologist` + `Person`, per-page `FAQPage`,
   `BreadcrumbList`, `Review` where compliant:

```json
{
  "@context": "https://schema.org",
  "@type": "Psychologist",
  "name": "Divya V Guptaa",
  "url": "https://www.divyavguptaa.com/",
  "telephone": "+917207100340",
  "image": "https://www.divyavguptaa.com/images/divya-v-guptaa.jpg",
  "address": {
    "@type": "PostalAddress",
    "addressLocality": "Gachibowli, Hyderabad",
    "addressRegion": "Telangana",
    "addressCountry": "IN"
  },
  "medicalSpecialty": "Psychiatric",
  "founder": {
    "@type": "Person",
    "name": "Divya V Guptaa",
    "jobTitle": "Consultant Clinical Psychologist",
    "worksFor": { "@type": "Hospital", "name": "Continental Hospitals" },
    "sameAs": [
      "https://www.linkedin.com/in/divya-gupta-4108b378/",
      "https://www.practo.com/hyderabad/therapist/divya-v-guptaa-psychologist",
      "https://continentalhospitals.com/doctors/ms-divya-gupta"
    ]
  }
}
```

6. 🟡 Open Graph + Twitter cards sitewide (title, description, 1200×630 image).
7. 🟡 Breadcrumbs (visible + schema) on service/blog pages.
8. 🟡 Internal linking: Services hub ↔ condition pages ↔ related blog posts (3+ contextual links
   per post); descriptive anchors, never "click here".
9. 🟢 Disable/`noindex` WP tag, author, attachment archives; clean permalinks.

## B7. Performance — Optimization Playbook (Hostinger WP)

Measure first (PageSpeed Insights / CrUX for mobile + desktop, LCP·CLS·INP), then apply:
- Convert hero/section images to **WebP/AVIF**, max 1600px wide, `fetchpriority="high"` on the
  LCP image only, lazy-load everything below the fold, explicit `width/height` (kills CLS).
- **LiteSpeed Cache** plugin (Hostinger runs LiteSpeed): page cache + critical CSS + defer JS.
- Self-host fonts (2 weights max, `font-display: swap`); remove unused Google Fonts weights.
- Remove unused page-builder modules/plugins; each Elementor addon pack adds render-blocking
  CSS/JS sitewide.
- Target: LCP < 2.5s, CLS < 0.1, INP < 200ms on mobile 4G.

## B8. Accessibility — WCAG 2.2 AA Checklist

- Contrast ≥ 4.5:1 body / 3:1 large text & UI; never color-only meaning.
- Full keyboard path: skip-link, visible focus, dropdowns and mobile drawer operable, floating
  buttons (WhatsApp/back-to-top) focusable with labels.
- Semantic landmarks (`header/nav/main/footer`), one H1, no skipped heading levels.
- `alt` on all informative images (empty `alt=""` for decorative).
- Forms: `<label>` per field, error messages linked via `aria-describedby`, no placeholder-only
  labels.
- Respect `prefers-reduced-motion`; no autoplaying media. (Sensitive audience — anxiety-affected
  visitors are disproportionately harmed by motion/flash.)

## B9. Content — E-E-A-T Plan for a Health (YMYL) Site

Mental-health is YMYL: Google demands demonstrated expertise. Plan:
- **Author-forward everything:** every page/post bylined "By Divya V Guptaa, M.A. (Psych),
  Consultant Clinical Psychologist" with linked bio; credentials page listing degrees,
  certifications, hospital role, years, languages spoken.
- **Condition pages** (800–1,200 words each): symptoms → how therapy helps → her specific approach
  (CBT/DBT/EFT) → what a first session looks like → FAQs → CTA. One page per A1-list condition.
- **Blog cadence** 2/month targeting local + informational queries: "psychologist vs psychiatrist
  India", "how to help a teen with screen addiction", "workplace burnout signs", "couples therapy
  — what to expect".
- **Crisis-safe content:** every mental-health page footer carries helplines (Tele-MANAS 14416);
  disclaimer that content isn't medical advice.
- Gaps to fill (vs. current public footprint): fees/how-it-works transparency, online-therapy
  page (large market), corporate workshop case studies, Telugu/Hindi language note.

## B10. Competitor-Level Feature Gap List

Benchmarked against top personal-brand therapist sites (e.g., leading Indian practitioners on
Practo + international personal brands):

| Feature | Status to verify | Priority |
|---|---|---|
| Online booking/calendar (Practo widget or Calendly) | likely missing | 🔴 |
| WhatsApp click-to-chat | likely missing | 🔴 |
| Google Business Profile + review pipeline | not found in search | 🔴 |
| Condition-specific landing pages | not indexed → likely missing | 🔴 |
| Lead magnet + email list | likely missing | 🟡 |
| Video intro ("Meet Divya", 60–90s) | missing | 🟡 |
| Corporate/EAP page with brochure | missing | 🟡 |
| Press/media page (Continental videos exist — embed them) | missing | 🟡 |
| Blog with clinical bylines | not indexed | 🟡 |
| Multilingual note (English/Hindi/Telugu) | missing | 🟢 |

---

# PART C — Verification Checklist & Scorecard

## C1. On-site checks to run once access is restored
1. Crawl (Screaming Frog or the synced `site/` folder): status codes, redirect chains, orphan
   pages, duplicate titles/H1s, thin pages, broken links.
2. Render mobile + desktop: header/sticky/menu behavior, footer completeness vs. B3 spec, form
   function, CLS on load.
3. PageSpeed Insights for `/`, one service page, one post — record LCP/CLS/INP.
4. GSC: coverage, sitemap status, manual actions, mobile usability.
5. Axe/WAVE accessibility scan against B8.
6. Confirm WordPress: theme, plugin list (bloat check), WP core version, `readme.html`/user
   enumeration exposure (basic security).

## C2. Scorecard

Scores are withheld where the site could not be observed — publishing invented numbers would
be malpractice. Two categories have evidence today:

| Category | Score /10 | Basis |
|---|---|---|
| Technical SEO (indexation & entity) | **2/10 (provisional)** | Domain absent from search index; fragmented brand entity (A1, A2) |
| Off-site authority feeding the site | **4/10 (provisional)** | Strong profiles exist but don't funnel to the domain (A3) |
| UX/UI · Structure · Footer · Header · Content · CRO · Accessibility · Performance · Mobile | *Pending C1* | Requires live render or `site/` sync |

## C3. Action Plan

### Critical (Days 0–7)
- 🔴 Enable GitHub Actions + `SSH_PASSWORD` secret, run the Hostinger sync (unblocks code-level audit) — or open network policy.
- 🔴 Google Search Console + sitemap submission; uncheck "Discourage search engines" if set.
- 🔴 Create/claim Google Business Profile; standardize NAP everywhere (A2).
- 🔴 Add floating WhatsApp button + click-to-call header phone.
- 🔴 Publish Privacy Policy, Terms, Disclaimer with crisis helplines (legal exposure until done).

### Important (Days 7–30)
- 🔴 Implement header (B2) and footer (B3) specs.
- 🔴 Contact/Booking page rebuild with 3-way conversion (B5); GA4 event tracking.
- 🟡 Psychologist/Person schema + OG tags sitewide (B6).
- 🟡 Homepage hero rewrite: "Clinical Psychologist in Hyderabad — In-person & Online Therapy" + trust strip.
- 🟡 Performance pass per B7 after baseline measurement.

### Growth (Days 30–90)
- 🟡 Build the 8–10 condition/service pages (B1/B9); internal-link mesh.
- 🟡 Testimonial collection workflow (consented, anonymized) + Practo embed.
- 🟡 Lead magnet + newsletter automation.
- 🟢 Corporate workshops page + brochure funnel.

### Future (90+ Days)
- 🟢 Blog engine at 2 posts/month; quarterly content refresh.
- 🟢 "Meet Divya" video; media/press page embedding Continental features.
- 🟢 Online-course/webinar experiments; Hindi/Telugu landing variants.
- 🟢 Quarterly re-audit against this document.

---

*Sources for Part A: LinkedIn (linkedin.com/in/divya-gupta-4108b378), Continental Hospitals
(continentalhospitals.com/doctors/ms-divya-gupta), Practo (practo.com/hyderabad/therapist/
divya-v-guptaa-psychologist and the Gachibowli clinic listing), Justdial, Meddco, MediBuddy,
HexaHealth listings, and web-search index checks performed 16 Jul 2026.*

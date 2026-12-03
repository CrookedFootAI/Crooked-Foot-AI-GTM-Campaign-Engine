# Crooked Foot AI — GTM Campaign Engine
## Project Overview
Single-file static SPA. No build step, no package manager, no backend.
Entire app lives in `index.html`. Deployed to Netlify via GitHub Desktop push.
`logo.png` must ship alongside `index.html` — it is the favicon, nav logo, and hero image (192px, ~14KB; keep it small).
`og-alex-maring.png` (1200×628) is the LinkedIn/X share preview. If you change it, give it a NEW filename and update both og:image and twitter:image — LinkedIn caches preview images by URL.

## Tech Stack
- **React 18.2.0** — loaded from CDN (cdnjs), not npm
- **Babel Standalone 7.23.5** — transpiles JSX in the browser at runtime
- **Inter** — Google Fonts, 400–900 weights
- **No bundler, no npm, no node_modules**

## File Structure
```
index.html   → entire app (HTML + CSS + JSX + all data)
logo.png            → brand asset (favicon + nav + hero). Never rename or move.
og-alex-maring.png  → social share preview image
CLAUDE.md    → this file
```

## Code Style
- **Components:** PascalCase (`KPICard`, `SubTab`, `CampaignStudioSection`)
- **Static data:** SCREAMING_SNAKE_CASE (`COPY`, `CUSTOMERS`, `PAINS`, `PROOF_MAP`)
- **Functions/state:** camelCase (`getCopy`, `handleGenerate`, `setVertical`)
- **Colors:** always reference `S.cyan`, `S.text`, etc. — never hardcode hex in components
- **Styles:** inline React style objects only. CSS classes reserved for animations only.
- **Section markers:** use `/* ── SECTION NAME ── */` before each major block
- **Accessibility:** toggle buttons set `aria-pressed`; focus outline comes from the `:focus-visible` CSS rule — don't remove it

## Brand Tokens
All colors live in `const S` (line 43). Edit there and nowhere else.
```
S.cyan       #0099CC   — primary accent
S.text       #0A0A1A   — body text
S.muted      #4B5563   — secondary text (darkened Dec 2026 for WCAG AA contrast)
S.light      #6B7280   — tertiary text (was #9CA3AF — failed contrast)
S.surface    #F7F7F8   — card / panel backgrounds
S.border     #E5E7EB   — dividers and card borders
S.green      #047857   — positive / success states (AA-safe)
S.amber      #B45309   — warning / medium priority (AA-safe)
S.red        #DC2626   — negative / high priority
```

## Campaign Data
- `COPY` object holds explicit copy for 10 pre-written ICP × persona × trigger combos (5 verticals × 4 personas × 5 triggers = 100 total)
- Triggers: AI Trust Gap, Forecast Accuracy, Pipeline Visibility, Sales Velocity, Competitive Loss Rate
- Vertical names must match the Content Engine: "Healthcare & Life Sciences", "Manufacturing & Industrial"
- Key format: `"Vertical|Persona|Trigger"` (pipe-delimited string)
- `fallback(v, p, t)` synthesizes copy for all other combinations
- `getCopy(v, p, t)` is the single entry point — checks `COPY` first, falls back automatically

**To add a new campaign brief:**
```js
"SaaS / Technology|RevOps Director|Forecast Accuracy": {
  linkedInHeadline: "...",
  linkedInBody: "...",
  proof: "Illustrative proof: ...",
  cta: "...",
  emailSubject: "...",
  emailOpener: "...",
  landingHeadline: "...",
  landingSub: "...",
  landingCta: "...",
},
```

## Content Rules (credibility — do not break)
- Crooked Foot AI is fictional. NEVER name real companies as its customers or put real brands in case studies. Use descriptors ("a Series C SaaS company", "regional banks") and label proof as "Illustrative proof".
- Claims about real competitors (Gong, Clari + Salesloft, Agentforce, ZoomInfo, Outreach, HubSpot) must be either publicly verifiable or framed as "Hypothesis to test".
- Avoid dated quarter references (Q2, Q3, "H2 2026") in evergreen copy — use "this quarter" / "next quarter".
- Do not add ARR or revenue figures about Alex to the site.
- Competitor grid (Market Intel → COMPETITOR GRID) was refreshed Dec 2026. Columns: Forecast Accuracy, Agentic Execution, Explainability, Context / Data Layer, Open Ecosystem (MCP/API), Time to Value. Keep the footnote saying scores are illustrative and dated. Crooked Foot intentionally scores 6 on two columns — keep an honest weakness.

## Adding New Sections
1. Write `function [Name]Section()` with `id="[kebab-name]"` on the outer div
2. Add `<[Name]Section />` + `<div className="section-divider" />` in `App()`
3. Add `{ id:"[kebab-name]", label:"Label Text" }` to the `links` array in `Nav()`
4. Use the same words for the nav label and the SectionHeader `accent` (e.g. "Market Intel" / "MARKET INTEL")
5. Add `#[kebab-name] { padding: 40px 16px !important; }` to the 768px media query if the section has side padding
6. Flex children that contain `<pre>` or wide content need `minWidth:0`, or mobile will scroll sideways

## Adding New Sub-tabs to a Section
1. Add label string to the `tabs={[...]}` prop on `<SubTab />`
2. Add `{subTab==="LABEL" && (<div>...</div>)}` render block beneath existing ones

## Shared Components
| Component | Purpose |
|---|---|
| `KPICard` | Animated count-up metric card |
| `SelectorGroup` | Vertical list of toggle buttons (left panel selectors) |
| `CopyField` | Labeled text field with copy-to-clipboard button |
| `OutputCard` | Badged output container for campaign brief outputs |
| `SubTab` | Horizontal tab switcher within a section |
| `SectionHeader` | Numbered section title with accent label |

## Custom Hooks
- `useCountUp(end, duration, start)` — animates a number from 0 to `end`
- `useInView(ref, threshold)` — fires once when element enters viewport (IntersectionObserver)

## Conventions
- State is always local (`useState`). No Context, no global store.
- Copy-to-clipboard uses `navigator.clipboard.writeText()` with `textarea` fallback.
- Scroll navigation uses `element.scrollIntoView({ behavior: "smooth" })`.
- Loading states use `setTimeout` with a delay (simulated async, no real API calls).
- Git: commit `index.html`, `logo.png`, and `og-alex-maring.png` together.

## Deployment
```
1. Ensure index.html, logo.png, and og-alex-maring.png are in the same repo folder
2. Push to GitHub via GitHub Desktop
3. Netlify auto-deploys from the connected branch
4. No build command needed — publish directory is the repo root (or subfolder)
```

## Content Engine (Section 04) — Added April 2026, updated Dec 2026
Platform-native content generator: X threads, LinkedIn posts, TikTok scripts, YouTube outlines, newsletters.

**Data objects:**
- `CE_TOPICS` — 5 topic anchors: 94% Forecast Accuracy, Explainable Revenue AI (replaced "Gong vs. Revenue Intelligence"), Pipeline Review in 8 Minutes, 28% Deal Velocity Gain, CRM-Agnostic Architecture
- `CE_GOALS` — 5 goals: Authority, Awareness, Conversion, Engagement, Launch
- `CE_PLATFORMS` — 5 platforms: X Thread, LinkedIn, TikTok Script, YouTube Outline, Newsletter
- `CE_CONTENT` — 17 fully written variants, keyed as `"Topic|Platform|Goal"`
- `getContentEngine` returns `writtenFor` (the goal a hand-written post was actually written for). `personalizeCopy(content, vertical, persona, platform, goal)` sets the CTA from `GOAL_CTA[platform][goal]` and adds a Format Notes line when the post was written for a different goal — never silently show another goal's post as if it matched.
- `personalizeCopy` keeps ONE hook; the persona opener is returned as `altHook` and shown under the hook card. The vertical proof line is only appended on LinkedIn and Newsletter.
- `PLATFORM_META` — per-platform color, icon, label, and format hint shown in the UI
- `getContentEngine(topic, platform, goal)` — lookup with 2-level fallback (platform match → topic match → generic)

**To add a new content variant:**
```js
"28% Deal Velocity Gain|YouTube Outline|Awareness": {
  hook: "How One Enterprise Sales Team Cut Their Deal Cycle by 28%",
  body: `[0:00 – 0:30] HOOK\n...`,
  cta: "Subscribe + link in description",
  meta: "~8 min · show before/after data · chapter markers",
},
```

**Platform rules baked into PLATFORM_META:**
```
X Thread       → no hashtag spam · one idea per tweet
LinkedIn       → strong first line · short paragraphs · lesson/result framing
TikTok Script  → first 3s interrupt · script around visuals · one CTA
YouTube Outline→ show result early · chapter structure · refresh visual every 20-30s
Newsletter     → one lens · skimmable headers · opening does real work
```

**Content Engine UI structure:**
- Platform pill strip (top) — color-coded per platform, sets active platform
- Left panel — Topic Anchor + Goal selectors + Generate button
- Right panel — Hook card / Full Content card / CTA card / Format Notes card
- Bottom reminder — platform-specific rule for the active platform

## Responsive Design Rules (Dec 2026 audit)
- Desktop ≥1100px: `.studio-layout` and `.platform-strip` render as centered 1200px cards to match every other section.
- ≤768px: SubTab rows and the platform strip WRAP (never horizontal-scroll), `.selector-list` becomes wrapping chips, `.ce-meta-grid` stacks, the identity bar is hidden (hero has the LinkedIn button), buttons get min-height 40px (`.copy-btn` 34px), and any inline 10px text is bumped to 11px via an attribute selector.
- No font smaller than 10px anywhere. Results panel is always 3 cards in one row.
- After layout changes, check 1440 / 1024 / 768 / 390 / 360 widths for horizontal overflow (`document.documentElement.scrollWidth` must equal viewport width).

## Known Constraints
- Babel standalone transpiles JSX at runtime — ~300ms cold parse on first load (acceptable for portfolio use)
- No hot reload — edit `index.html`, save, refresh browser to see changes
- All data is dummy/simulated — no real API integrations
- Nav has 5 items (Campaign Studio, GTM Strategy, Market Intel, Content Engine, How It's Built). The hamburger menu takes over below 1100px because 5 links + logo collide at ~1024px. Adding a 6th item may need a higher breakpoint.
- Market Intel → Thought Leaders: 6 newsletter voices (Emily Kramer/MKT1, Kyle Poyar/Growth Unhinged, Jason Lemkin/SaaStr, Ethan Mollick/One Useful Thing, Elena Verna/Elena's Growth Scoop, Dave Gerhardt/Exit Five). Cards only show feed items whose `author` contains the person's surname AND that have a link — guest posts and podcast episodes are skipped (that's why Kipp Bodnar's podcast feed, credited to "Hubspot Media" with no episode links, was dropped). Before adding someone, confirm their feed items carry their name in `author`. Every leader MUST have a working public `rssUrl` — check it through `https://api.rss2json.com/v1/api.json?rss_url=<encoded>` before adding (beehiiv newsletters often have no public RSS; `www.growthunhinged.com/feed` returns 422 but `growthunhinged.com/feed` works). rss2json free tier: no `count` param, caches feeds ~1 hour. `fallbackPost.isoDate` = latest issue when added; newer feed items replace it. Follower counts were removed (can't be kept current). Titles cap at 110 chars.
- Content Engine has no Source Content box (removed Dec 2026 — it only flipped selectors and never used the pasted text). Real repurposing would need an LLM API call.
- Live Signals merges 4 sources, newest first, max 4 per source, last 48h: TechCrunch AI, MarTech, The Verge AI (RSS via rss2json, `NEWS_FEEDS`) + Hacker News top 100 (real-time; titles must match a business/GTM term in `B2B_KW` — bare "AI" is not enough). Items not in the previous fetch get a NEW badge. VentureBeat's AI feed was stale and Google News RSS is blocked by rss2json — don't use them.
- Live Signals and Thought Leaders fetch on load, then refresh silently every 15 min (`REFRESH_MS`). A 30s due-check (`nextRefreshAt` ref) drives it, not one long setInterval, so it survives background-tab throttling; returning to the tab refreshes if due. `<NextRefresh>` shows the countdown. Fetch functions take `silent=true` for background refreshes — button onClicks must call `() => fetchX()` so the click event isn't passed as `silent`.
- Section 05 "How It's Built" describes the workflow honestly: the generators are template-driven (drafted with Claude, edited by hand), not live LLM calls. Update it if live generation is added.

# Personal Brand Single-Source-of-Truth & Auto-Sync SOP

> **Owner:** Pankaj Jaswani (`Lead – Commercial Analytics & AI Operations`)  
> **Source of Truth:** `profile.json` in `pankaj-jaswani/pankaj-jaswani.github.io`  
> **Canonical Web Hub:** `https://pankaj-jaswani.github.io/`

---

## 1. Golden Rule: Edit Once, Sync Everywhere

Whenever your **title, company, dates, team size, flagship project, or key metrics** change, ALWAYS update in this exact order so Google, LinkedIn, GitHub, and job portals never drift out of sync:

1. **Update `profile.json`** in `pankaj-jaswani.github.io` (update `lastUpdated` date too).
2. **Update `index.html` + `sitemap.xml` (`<lastmod>`)** and commit to `main`.
   - Automated CI workflow (`.github/workflows/brand-seo-gate.yml`) runs automatically on every push and blocks forbidden regressions (MIS wording, em dashes, Open to Work, phone leaks, missing SEO files/tags).
3. **Sync GitHub Profile (`github.com/pankaj-jaswani`):**
   - Update Bio, Company, Location, Website (`https://pankaj-jaswani.github.io/`), and `pankaj-jaswani/README.md`.
4. **Sync LinkedIn (`linkedin.com/in/pankaj-jaswani/`):**
   - Update Headline, About, Experience (always keep **Notify network = OFF** for refinements), Top 12 Skills, and Contact Info website (`https://pankaj-jaswani.github.io/`).
   - Verify **Public Profile Visibility = ON**, **Public visibility limits = OFF**, **Articles & activity = Allow**, **Off-LinkedIn visibility = ON**.
5. **Sync Job Portals (within 24 hours of LinkedIn update):**
   - **Naukri** (Resdex Headline, Current Designation, Key Skills, Sanitized CV PDF)
   - **IIMJobs** (Headline, Experience, Sanitized CV PDF)
   - **Wellfound** (Role preferences, Bio, Portfolio URL)
   - **Indeed** (Resume PDF + Headline)
6. **Trigger Fast Google & Bing Re-Indexing:**
   - Open **Google Search Console** -> URL Inspection -> `https://pankaj-jaswani.github.io/` -> **Request Indexing**.
   - Open **Bing Webmaster Tools** -> Submit `https://pankaj-jaswani.github.io/sitemap.xml`.

---

## 2. Non-Negotiable Quality & BGV Guardrails

- **No Forbidden Legacy Titles:** Never publish `MIS`, `Zone MIS Incharge`, `Reporting Manager`, `Open to Work`, or `Available Immediately` on public profiles.
- **No AI Writing Clichés:** Never use em dashes (`—`), `"Most companies don't have a X problem..."`, `"at the intersection of"`, or `"board-ready"` (use `"CXO- and P&L-ready"` or `"leadership-ready"`).
- **No Public PII Leaks:** Never expose personal phone numbers (`7976455221` / `8233902590`) or home street addresses inside public HTML, JSON-LD, GitHub READMEs, or public downloadable PDFs.
- **BGV Safety Rule:** Public profiles reflect functional scope; formal Tier-1 GCC/Big 4 BGV forms MUST match exact HR offer/relieving letters and legal payroll entities (documented in `profile.json -> bgvNote`).

---

## 3. Quarterly 15-Minute Hygiene Audit (Every 90 Days)

1. **Incognito Google X-Ray Checks:**
   - `"Pankaj Jaswani"`
   - `"Pankaj Jaswani" Vivo OR icconX OR Analytics`
   - `site:linkedin.com/in "Pankaj Jaswani"`
   - `site:pankaj-jaswani.github.io`
2. **Data-Broker Scrub:** If any stale listing reappears on AeroLeads, ZoomInfo, RocketReach, SignalHire, Lusha, or Freelancer, submit opt-out + flush dead URL via `search.google.com/search-console/remove-outdated-content`.
3. **Account Security Check (LinkedIn, GitHub, Gmail):**
   - Active sessions (only recognized India devices)
   - Passkeys (only verified personal devices)
   - 2FA active via TOTP Authenticator App
   - Zero unauthorized third-party OAuth apps or Chrome extensions

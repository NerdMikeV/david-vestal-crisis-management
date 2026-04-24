# DV Crisis Management

## Instructions for AI Agents
<!-- DO NOT DELETE THIS SECTION — it tells AI agents how to maintain this document -->
When you finish a coding session, update this document before your final commit:
- Move any tasks you completed from "In-Progress Work" to "Recent Changes" with today's date, your branch name, and a brief summary of what you did
- If you discovered a bug or issue during your session, add it to "Active Issues" with the appropriate severity
- If you made an architectural decision (chose a library, established a pattern, changed a convention), add it to "Recent Decisions"
- If you encountered something that would trip up the next person working on this project, add it to "Known Gotchas"
- Always include the branch name in your Recent Changes entries, e.g. "Apr 20 (staging): Fixed SFTP retry logic"
- Do NOT modify Quick Reference or Architecture sections unless you made structural changes to the project
- Do NOT remove entries from Recent Changes — it is append-only (newest at top)
- Keep this document under 500 lines. If Recent Changes grows beyond 30 entries, remove the oldest ones.

## Quick Reference
<!-- Maintained by: Claris OS (auto-generated) and humans (manual edits) -->
- **What**: Crisis management & leadership consulting website for David Vestal. Single-page marketing site with bio, six-stage crisis framework, dual-audience services (Churches/Nonprofits + Business/Family Enterprise), core competencies, and confidential consultation CTA.
- **Stack**: Single self-contained HTML file. Cormorant Garamond + Raleway (Google Fonts). Pure CSS animations and interactions (no JS framework). All images (headshot, DV logo) base64-embedded. No build step or dependencies.
- **Repo**: NerdMikeV/david-vestal-crisis-management
- **Deploy**: Vercel (static). Deploy via `cd ~/david-vestal-site && vercel --prod`. No build command, output directory is project root.
- **URLs**:
  - Production: https://david-vestal-crisis-management.vercel.app
  - Custom domain: https://davidvestal.org / https://www.davidvestal.org (DNS via Bluehost → Vercel)
  - Vercel project: https://vercel.com/nerdmikevs-projects/david-vestal-crisis-management
- **Key People**: David Vestal (client — crisis management coach, 214-842-9488, david@dvestal.com), Michael Vestal (developer)
- **Last context sync**: 2026-04-23

## Current State
<!-- Maintained by: Claris OS auto-updater ONLY — do not edit manually -->
<!-- This section is regenerated from the Claris OS database whenever tasks, issues, or builds change -->

### Active Issues
- [HIGH] Business & Family Enterprise tab button not working — CSS-only radio tab approach deployed but not yet verified live. JS is fully blocked by Netlify/Vercel CSP so tabs must remain pure CSS. Root cause: inline `<script>` tags are blocked, killing all JS on the page including tab switching and scroll animations.
- [MEDIUM] Target text "38+ years of leadership experience" not found in codebase (reported Apr 16) — note: this text IS in the current HTML file as a stat card, may have been a stale report
- [LOW] Update header text from "Dallas PD (10 years)" to "10+ years" (reported Apr 05)

### In-Progress Work
- Nothing currently in progress

### Pending To-Dos
- Verify CSS-only radio tabs work in production after latest deploy
- Fix Business & Family Enterprise tab if CSS-only approach still fails (fallback: show both sections stacked instead of tabbed)
- Come back to tab switching issue per Michael's note

### Pending Tests
- No tasks awaiting testing

## Recent Changes
<!-- Maintained by: Claude Code sessions (append new entries at top) -->
<!-- Format: "- {date} ({branch}): {who} — {what was done}" -->
<!-- Newest entries at top. Keep max 30 entries. -->

- Apr 23 (main): claude.ai session — Added "Executive Crisis Management (30 years)" as new highlight item in About section. Removed all card-icon letter abbreviations (CI, IP, OA, etc.) from service cards. Re-numbered highlight items I–V.
- Apr 23 (main): claude.ai session — Replaced JS tab switching with pure CSS radio input tabs to bypass CSP blocking. Removed all inline `onclick` handlers. Added event delegation approach (also blocked). Final approach: hidden radio inputs + CSS `~` sibling selectors.
- Apr 23 (main): claude.ai session — Fixed blank page issue — replaced JS IntersectionObserver scroll-reveal (opacity:0 default) with CSS-only `@keyframes revealUp` animation. Removed Cloudflare email-obfuscation injected script. Fixed mangled mailto links using HTML entities.
- Apr 23 (main): claude.ai session — Darkened body text color (#5a6d82 → #374b5e). Reordered all chronological references to put law enforcement last (bio, stats, highlights, competencies description). Updated Impact Analysis text to end with "full impact permanent or temporary." Updated Interim Pulpit copy. Moved Core Competencies section above Services. Removed all emojis/symbols, replaced with text abbreviations. Reordered nav to match new section order.
- Apr 23 (main): claude.ai session — Initial site build and deploy. Single-page HTML with embedded base64 images (headshot extracted from resume PDF, blue DV logo, black DV logo). Navy/blue/gold color palette. Sections: Hero, About/Bio, Six-Stage Framework, Services (tabbed), Core Competencies, CTA/Contact, Footer. Deployed to Vercel, custom domain davidvestal.org configured via Bluehost DNS (A record → 216.198.79.1, CNAME www → vercel-dns).

## Recent Decisions
<!-- Maintained by: Both Claris OS (from decisions table) and Claude Code (from session discoveries) -->

- Apr 23: **No JavaScript allowed** — Netlify/Vercel CSP blocks inline scripts. All interactivity must be pure CSS (radio inputs, `:checked` selectors, CSS animations). Do not add `<script>` tags.
- Apr 23: **Single self-contained HTML file** — All assets (images, CSS) embedded inline. No external files, no build step, no node_modules. Deploy is literally one file.
- Apr 23: **Base64-embedded images** — Headshot extracted from resume PDF via PyMuPDF. Both DV logos (blue and black) converted to base64. No external image hosting needed.
- Apr 23: **CSS-only animations** — Using `@keyframes` for fade-in effects instead of JS IntersectionObserver due to script blocking.
- Apr 23: **Color palette** — Navy (#0d2137), Blue (#2a6aad), Gold (#c9a84c) derived from DV blue logo. Body text on white sections: #374b5e.
- Apr 23: **Typography** — Cormorant Garamond (display/headings) + Raleway (body) via Google Fonts CDN.
- Apr 23: **Chronological ordering convention** — Per David's preference, law enforcement experience is always listed last in any chronological sequence. Ministry and organizational leadership come first.
- Apr 23: **No emojis anywhere** — Per David's preference, no emoji or symbol characters on the site.

## Architecture & Patterns
<!-- Maintained by: Humans and Claude Code (only on structural changes) -->

### Project Structure
- **NerdMikeV/david-vestal-crisis-management** — https://github.com/NerdMikeV/david-vestal-crisis-management (default branch: `main`)
- Local working directory: `~/david-vestal-site/`
- Single file: `index.html` (entire site)

### Site Sections (in page order)
1. **Nav** — Fixed, navy background, blur effect. Links: About, Framework, Expertise, Services, Request Consultation (gold CTA).
2. **Hero** — Full-viewport, gradient navy background. Headshot, tagline "Bringing Clarity to Chaos", dual CTAs.
3. **About** — Bio text (ministry first, law enforcement last), 4 stat cards, 5 highlight items (I–V).
4. **Framework** — Dark navy section. Six-stage crisis recovery framework in 3x2 grid.
5. **Competencies** — 12 items in 3-column grid with gold dots.
6. **Services** — Tabbed (CSS radio) between Churches & Nonprofits / Business & Family Enterprise. 6 cards per tab, 2-column grid.
7. **CTA/Contact** — Dark navy, email (david@dvestal.com) + phone (214-842-9488) + web.
8. **Footer** — Blue DV logo, copyright.

### Coding Conventions
- All CSS in a single `<style>` block in `<head>`
- CSS custom properties in `:root` for all colors and fonts
- BEM-ish class naming (`.service-card`, `.stat-card`, `.highlight-item`)
- HTML entities for special characters (`&mdash;`, `&rarr;`, `&#64;` for @ to avoid Cloudflare email obfuscation)
- No `<script>` tags that do anything critical — CSP will block them

### Known Gotchas
<!-- Maintained by: Claude Code (adds gotchas discovered during sessions) -->
- **Netlify/Vercel CSP blocks all inline JavaScript.** Do not rely on `<script>` tags for any user-facing functionality. The nav scroll effect, smooth scrolling, and hamburger menu are all broken in production — only CSS-based interactions work.
- **Cloudflare email obfuscation** — If deployed behind Cloudflare (Netlify uses it), any `mailto:` links or email text get mangled by an injected script. Use HTML entity `&#64;` instead of `@` in email addresses. Can also be disabled in Netlify under Site configuration → Post processing.
- **Scroll-reveal breaks on blocked JS** — Never use `opacity: 0` as a default state for content that depends on JS to become visible. If JS is blocked, content disappears entirely. Use CSS-only animations instead.
- **Deploy process** — Copy updated `index.html` to `~/david-vestal-site/index.html`, then run `vercel --prod` from that directory. The Vercel project is already linked via `.vercel/` config.
- **DNS** — Domain `davidvestal.org` DNS is managed in Bluehost. A record `@` → `216.198.79.1`, CNAME `www` → `2d3db681cb3f9d46.vercel-dns-017.com.` Points to Vercel.

### Environment Variables
- None required — fully static site with no API calls or backend.

## History
<!-- Maintained by: Claris OS (major milestones from builds/deploys) -->
<!-- Append-only, newest at top -->

- Apr 23 (main): michael — Initial site build in claude.ai. Full single-page crisis management site created from David's uploaded documents (resumes, bios, services doc, competencies doc, website copy) and logos. Deployed to Vercel, custom domain davidvestal.org connected via Bluehost DNS.
- Apr 16 (main): chat — Searched for the text "38+ years of leadership experience" to update it to "40+ years of leadership experience" but could not find any instances of this text in the project files. The text may be stored in a database or external content that is not part of this codebase.
- Apr 05 (main): michael — I looked through the backend code but couldn't find the "Dallas PD (10 years)" header text you want to change. This text is likely in the frontend part of the application, which isn't included in this codebase. I've created an issue to track this change request so it can be addressed in the correct location.
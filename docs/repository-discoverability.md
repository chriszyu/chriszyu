# Repository Discoverability Standard (v1.0)

Owner: Chris Yu / chriszyu
Date: 2026-12-26
Status: Approved standard for intentionally public projects, subject to repository governance and review.

## Purpose

Make intentionally public projects easy to find, understand, cite and use by humans, search engines and AI agents. Optimize for useful information and successful adoption, not keyword density or speculative LLM ranking tactics.

## 0. Classify publication intent first

Before proposing any discovery change, classify the project:

- **Public / discoverable:** Approved public project or tool; use this standard.
- **Public / limited-purpose:** Profile, demo, experimental archive or public source with private runtime data; optimize only explicitly approved surfaces.
- **Restricted / non-indexed:** Private, confidential, portfolio interview material, authenticated previews, personal records or anything with uncertain publication rights; do not optimize, cross-link, submit, expose or change visibility. Public source does not imply every associated asset or dataset is approved.
- **Unknown:** Stop and ask before expanding discoverability.

Never publish secrets, private user data, employer/customer materials, personal workspaces, signed media URLs, private preview locations or unapproved third-party works. Review public fixtures, source assets, generated output, deployment artifacts and applicable rights before increasing exposure. Robots/noindex are not access controls. Do not change privacy settings or publish to directories without explicit approval.

## 1. Required baseline for public reusable projects

- [ ] Repository name is understandable; do not rename an established URL without a migration plan.
- [ ] GitHub About description: one natural sentence identifying what it is, who it helps and the concrete outcome. Use truthful terms users would search for.
- [ ] Select approximately 5–10 relevant lowercase, hyphenated GitHub topics; avoid vague, unsupported or redundant tagging.
- [ ] Set the GitHub homepage URL to approved canonical docs, landing page or demo, if one exists.
- [ ] README opens with a plain-text project name and one-sentence definition, followed by a clear use case and quickest successful action.
- [ ] README includes audience, problem, capabilities, limitations, examples, requirements, installation/use, documentation links, maintenance status and license/attribution as applicable.
- [ ] Examples are reproducible, sanitized and accessible. Screenshots and animations have descriptive alt text and useful text equivalents.
- [ ] License scope is explicit; never select a license for the owner without permission. Third-party assets retain their original rights.
- [ ] Links resolve; avoid unsupported claims, stale versions, duplicate docs and invented compatibility.
- [ ] Add or preserve AGENTS.md where agent collaboration benefits; it is implementation guidance, not a search ranking mechanism. Keep current attribution and collaboration policies intact.

## 2. Conditional discovery surfaces

### Public web app / documentation

- Provide crawlable static HTML with descriptive title, meta description, useful headings and links. Do not hide all substantive content inside a canvas, image or JS-only interface.
- Use a stable public canonical URL and suitable social preview metadata. An Open Graph image improves link presentation, not guaranteed ranking.
- For multiple useful content pages, supply a sitemap listing approved canonical public URLs; use robots rules only on a hostname the owner controls. GitHub Pages project paths do not control the host-level robots.txt.
- Use appropriate structured data only when it truthfully reflects visible content. Do not create pages solely to rank or fill them with keyword permutations.
- Link to and from relevant owned portfolio articles and approved repositories; never link a private or authenticated preview into public discovery surfaces.

### Agent Skill

- One canonical SKILL.md with frontmatter name and a precise description including task, intended users and when to invoke.
- Use compatible manifests only where supported, derive them from the canonical source when practical and validate against each target format.
- Include a tested installation path, a minimal prompt/input example, expected output, dependencies, privacy/network behavior, and release/version guidance.
- Verify compatible public registry listings before linking or claiming distribution. Seek approval before submission.
- Avoid duplicating implementations across agent ecosystems.

### Structured dataset / taxonomy

- Publish stable IDs, schema version, machine-readable data paths, JSON Schema or equivalent, field meanings, one valid example and validation command.
- Describe which files are source-of-truth vs generated, and how to update and cite them.
- Document data provenance, license scope, exclusions, coverage and known limitations. Do not imply third-party media or data can be reused under the repository's code license.
- Provide a small representative sample or a static human-readable taxonomy/index when it aids discovery. Generate derived pages from canonical approved data rather than maintaining duplicate copies.
- For public versioned datasets, make release notes and schema compatibility explicit.

### llms.txt (optional)

Add a human-maintainable Markdown index only when agents benefit from choosing among multiple documentation/data files, or a visually rendered UI obscures useful content. Link canonical public docs and data, not private environments. Deploy at the documented public app/docs location (for project-hosted Pages, within the project path; do not claim that this controls the hostname's root). Treat it as retrieval guidance, not a proven Google or LLM ranking factor. Skip for a small self-contained README or when the same information already exists in SKILL.md.

Template:
 
```markdown
# Project name
> One-sentence definition, intended audience and outcome.

Brief usage boundary, version, license and limitations.

## Start here
- [README](https://github.com/OWNER/REPO#readme): Purpose and quickstart.

## Reference
- [Documentation](PUBLIC_URL): How to use the project.
- [Schema or skill](PUBLIC_URL): Canonical machine-readable contract or instructions.

## Optional
- [Examples](PUBLIC_URL): Sanitized worked examples.
```

## 3. Release and acceptance

1. Baseline the current description, topics, homepage, default-branch README, relevant manifest/schema, public site metadata and approved content.
2. Propose changes in priority order: safety/rights, metadata, README/quickstart, relevant distribution, structured docs, optional llms.txt.
3. Ask for owner approval before repository mutations, metadata changes, public release or external submission.
4. Apply only approved changes using the repository's existing branch, review and attribution conventions. Do not self-merge where prohibited.
5. Validate license/provenance, links, all install/usage commands where possible, schema/manifest checks, build/test and public artifacts.
6. For app sites, inspect served HTML, response status, index directives and public sitemap; do not claim indexing unless verified. Confirm protected routes remain protected.
7. Show exact changes and any unsatisfied criteria. Avoid inventing scores, downloads, compatibility, GitHub stars or search rankings.

## 4. Measure outcomes

Capture a dated baseline and repeat after a reasonable indexing interval (approximately 30–60 days, not a guaranteed indexing timeline).

- GitHub: count matches for intended search queries; note topics, search positions when reproducible, traffic/referrers where available, stars/forks and relevant issues. Do not treat stars as the sole success metric.
- Public web: use Search Console if connected, track indexing and relevant impressions/clicks; use privacy-respecting analytics only where authorized.
- AI discovery: sample the same unbranded, task-oriented queries across AI search/retrieval tools in fresh sessions; record date, engine, query, result URL, whether it was cited and whether it accurately describes the project.
- Utilization: verify fresh install, sample output and agent use of the canonical schema or skill. Use privacy-respecting aggregate adoption data if available.
- Changes in results are not proof of causation; indexing coverage, competitors, model updates and personalization vary.

## References

- GitHub repository search: https://docs.github.com/en/search-github/searching-on-github/searching-for-repositories
- Google AI search guidance: https://developers.google.com/search/docs/fundamentals/ai-optimization-guide
- JavaScript SEO: https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics
- Agent Skills: https://agentskills.io/
- llms.txt proposal: https://llmstxt.org/

# LinkedIn Optimizer

Analyze and optimize your LinkedIn profile for better visibility and search ranking.

Get a detailed score breakdown, identify weak sections, and receive actionable recommendations to improve your profile.

## Features

- **Profile completeness score** — Section-by-section analysis with percentage breakdown
- **Headline optimizer** — Keyword-rich headline suggestions tailored to your target role
- **About section analysis** — Structure, keyword density, storytelling, CTA check
- **Experience bullets rewriter** — Action verbs, quantified achievements, keyword alignment
- **Skills & endorsements strategy** — Optimal skill ordering based on target roles
- **Keyword optimization** — Extract keywords from target JDs, map to your profile
- **Profile vs JD comparison** — See exactly how your LinkedIn matches a specific job

## Tech Stack

- **Runtime**: TypeScript
- **LLM**: Cloudflare Workers AI (free) / Gemini
- **Hosting**: Cloudflare Workers + Pages + D1
- **Interfaces**: Web UI, CLI

## Quick Start

```bash
npm install
npm run dev        # Web UI
npx linkedin-opt analyze --profile "linkedin-export.json"
```

## Part of [Job Search Toolkit](https://github.com/job-search-toolkit)

| Tool | Description |
|------|-------------|
| [resume-matcher](https://github.com/job-search-toolkit/resume-matcher) | Resume ↔ JD matching & optimization |
| **[linkedin-optimizer](https://github.com/job-search-toolkit/linkedin-optimizer)** | LinkedIn profile analysis & improvement |
| [linkedin-auto-apply](https://github.com/job-search-toolkit/linkedin-auto-apply) | Chrome extension for automated LinkedIn applications |
| [cover-letter-gen](https://github.com/job-search-toolkit/cover-letter-gen) | Tailored cover letter generation |
| [interview-prep](https://github.com/job-search-toolkit/interview-prep) | AI-powered interview preparation |

## License

MIT

# Skill2Path

**Discover Your Potential. Design Your Future.**

Skill2Path is a career guidance and skill development platform for students and early-career learners. It helps users turn an initial interest into a set of career options and a practical learning plan.

[Visit the live website](https://skill2path.embarko.app/)

## The problem

Career information is often spread across job descriptions, course listings and general advice. Learners may find several appealing roles without knowing how to compare their fit or what to learn first.

## The solution

Skill2Path brings career discovery, role comparison and learning plans into one workflow. Users can start with a quick profile or take a detailed assessment, explore their results, and turn those results into actions they can track.

## Platform features

- **Career discovery and assessments** help learners explore interests, skills and potential career paths.
- **Career DNA and reports** summarize assessment results and explain the available evidence.
- **Career Explorer and Comparison** let learners browse, save and compare roles.
- **Skill Gap Analysis and Learning Roadmaps** connect role requirements to learning priorities and trackable milestones.
- **Student dashboard and curated Mentor guidance** bring results, saved careers and next steps together.

## Technology and architecture

The responsive web app uses HTML, CSS, JavaScript ES modules and Vite. Chart.js supports results visualization. Supabase Auth manages sign-in, PostgreSQL stores catalogue and account data, and Supabase Edge Functions handle server-side workflows. The web frontend is hosted on Embarko.

The frontend presents the career tools and assessment experience. Server-side services handle trusted operations and authorization. Database access controls separate account records, and the optional AI integration sits behind server-side access and consent checks.

## AI integration and release status

**V2.2.1 completed restricted production testing.** All five AI features passed with synthetic inputs using Groq-hosted GPT-OSS 120B: Career Mentor, Career Insights, Career Comparison, Skill Gap Insights and Learning Roadmaps.

The pilot tested structured guidance, account eligibility, per-feature consent, and controlled shutdown. **External AI generation remains disabled for public users.** The live platform continues to offer curated guidance and assessment-based career matching.

## Security and privacy

- Account data is protected by session validation and owner-scoped database access.
- Restricted AI testing required an approved adult account and separate opt-in for each feature.
- Provider credentials stay server-side. The restricted pilot used synthetic data, request limits and an emergency shutdown control.

## Developer and copyright

Designed and developed by **Idris Bohra**.

**Copyright © 2026 Idris Bohra. All Rights Reserved.**

Skill2Path is proprietary, closed-source software. This repository is a portfolio overview. Publication of this overview grants no license to reproduce or distribute the software, its designs, or its assets. Third-party technologies remain subject to their respective terms.

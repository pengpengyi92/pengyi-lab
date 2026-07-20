# Roadmap

This roadmap is intentionally lightweight.

## V0: Public Conversation Hub

- Create a clean public README.
- Enable Issues and Discussions.
- Add public-scope rules.
- Add project feedback templates.
- Keep the repository free of private data.

## V1: Project Landing Pages

Create public-safe static pages for:

- AI Paper Agent;
- Future OS;
- Microstructure OS;
- Full Stack OS.

Each page should include:

- one-line positioning;
- system diagram;
- module map;
- public-safe limitations;
- selected questions for mock review.

## V2: Interactive Artifact Demos

Build small frontend demos using sample/mock data:

- Future OS factor-to-signal demo;
- Microstructure order-book feature demo;
- AI Paper Agent workflow preview.

No private data should be required for these demos.

## V3: Feedback Backend

Prototype a moderated feedback system:

```text
submit comment
-> pending queue
-> admin review
-> publish / reject / reply
-> convert accepted feedback into issue or roadmap item
```

Possible stack:

- React / Next.js or Vite;
- FastAPI or Next.js API routes;
- SQLite for local prototype;
- Postgres / Supabase for hosted version;
- GitHub OAuth for identity.

## V4: Portfolio Integration

Connect:

```text
GitHub profile
-> Pengyi Lab
-> project pages
-> interactive demos
-> selected public repositories
```

The public profile stays minimal. The lab carries deeper discussion.

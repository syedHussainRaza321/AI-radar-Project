AI Creator Radar
A free-tools-only pipeline that tracks what's moving across the public AI creator space — and proves it.
AI Creator Radar collects, stores, and analyzes activity from 40+ AI-focused sources (X accounts, YouTube channels, newsletters, and blogs) to answer one question every week: what actually moved? Every signal in the final report is backed by a specific, queryable row in a SQLite database — no unverified claims, no fabricated data.
The pipeline runs in five stages: collect raw content from public sources, store it in a provenance-tracked, idempotent database, resolve duplicate creator identities across platforms, classify every item into one of five topic layers (infra, models, agents-tools, applications, culture), and report the week's top signals with full evidence trails.
Built entirely with free tools — no paid APIs, no scraping services, no subscriptions — and designed so every gap in coverage is documented rather than hidden. Where a source couldn't be reached (e.g. X's post-history access), that's logged transparently instead of papered over.

Quick facts:

Multiple sources documented, 135 real content items collected
Idempotent by design — re-running the pipeline never duplicates data
Automatic cross-platform creator deduplication with full audit trail
Classifier accuracy independently measured against a hand-labeled sample
Zero paid tools or APIs used anywhere in the pipeline
